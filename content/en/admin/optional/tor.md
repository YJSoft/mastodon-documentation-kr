---
title: Tor onion services
description: Offer an onion address for an existing Mastodon server.
menu:
  docs:
    weight: 20
    parent: admin-optional
---

People using Tor Browser can visit your existing Mastodon server at an additional address ending in `.onion`. Account handles and federation continue to use your existing domain. This example assumes that Tor and Nginx run on the same host and that the public HTTPS site already works.

## Install Tor {#install}

Install the Tor daemon using the [Tor Project instructions for your operating system](https://support.torproject.org/little-t-tor/getting-started/installing/). The paths and systemd unit below are for the default Tor instance on Debian.

## Create the onion address {#configure}

Add these lines to `/etc/tor/torrc`. Tor will forward connections to virtual port 80 of the onion service to Nginx on the loopback interface. Choose an unused local port and use the same port in both configurations.

```text
HiddenServiceDir /var/lib/tor/mastodon/
HiddenServicePort 80 127.0.0.1:8080
```

Restart the daemon and read the hostname it generated. Keep the other files in the service directory private. The secret key lets its holder operate the same onion address.

```bash
sudo systemctl restart tor@default.service
sudo cat /var/lib/tor/mastodon/hostname
```

A v3 hostname consists of 56 Base32 characters (lowercase a–z and digits 2–7) followed by `.onion`. Those characters encode the service's public key, a checksum and the version. Replace every `ONION_HOSTNAME` below with the **entire hostname** from the file, including its suffix. [Tor address specification](https://spec.torproject.org/rend-spec/encoding-onion-addresses.html) · [Onion service setup](https://community.torproject.org/onion-services/setup/)

## Configure Mastodon and Nginx {#nginx}

In `.env.production`, add the hostname to `ALTERNATE_DOMAINS` so Rails accepts the incoming Host header. This is a comma-separated list of bare hostnames. Append to any existing entries. Keep `LOCAL_DOMAIN` and `WEB_DOMAIN` as configured and restart the Mastodon processes that use this environment.

```ini
ALTERNATE_DOMAINS=ONION_HOSTNAME
```

Move the application directives from your working HTTPS server block into `/etc/nginx/snippets/mastodon-app.conf` and include that file in both server blocks. Share the document root, upload limits, static file locations, streaming and Rails proxy locations, and error handling. Keep listeners, hostnames and TLS settings in their respective server blocks and keep the public HTTP-to-HTTPS redirect on the public listener. Use the [Mastodon Nginx template](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/dist/nginx.conf) to identify the relevant directives for your deployment.

```nginx
server {
    listen 127.0.0.1:8080;
    server_name ONION_HOSTNAME;
    include /etc/nginx/snippets/mastodon-app.conf;
}
```

In the proxy locations, forward the original host and the actual scheme with `proxy_set_header Host $host` and `proxy_set_header X-Forwarded-Proto $scheme`. Current Mastodon exempts onion hostnames from its automatic HTTPS redirect. [Mastodon production configuration](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/config/environments/production.rb)

Tor connects to Nginx from loopback and does not supply the visitor’s IP address. For a deployment where Nginx also receives public requests directly, use the following headers in both the Rails and streaming proxy locations. Replace their existing forwarding directives there. If another trusted proxy handles public traffic, preserve its validated client-IP handling on the public listener and use the following settings for onion traffic. Onion visitors may share IP-based rate limits.

```nginx
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header Forwarded "";
proxy_set_header Client-IP "";
```

## Advertise the onion site and verify access {#http}

Tor Browser can offer visitors to the public HTTPS site the matching onion URL. At Nginx's `http` level add this map, replacing `mastodon.example` with the public web hostname. The absolute URL keeps the original path and query string. [Tor Project guidance on Onion-Location](https://community.torproject.org/onion-services/advanced/onion-location/)

```nginx
map "$scheme:$host" $mastodon_onion_location {
    default "";
    "https:mastodon.example" http://ONION_HOSTNAME$request_uri;
}
```

Add the following directive alongside the existing headers in the locations that return HTML, including `location /` and `location @mastodon` in the Mastodon template. With the usual Nginx inheritance rules, a location that sets its own headers will skip headers defined only at server level. The empty value in the map omits the header on the onion site.

```nginx
add_header Onion-Location $mastodon_onion_location always;
```

Check the configuration, reload Nginx and inspect both responses. In the first request, check the status and any redirect target. Follow the path to a working Mastodon page over loopback. A redirect to HTTPS on the onion hostname will fail with the HTTP-only listener in this example. In the second, check that the response contains the expected onion URL and preserves the query string.

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -sS -D - -o /dev/null -H 'Host: ONION_HOSTNAME' http://127.0.0.1:8080/
curl -sS -D - -o /dev/null 'https://mastodon.example/about?from=tor'
```

If the configuration test reports that the hostname does not fit in the server names hash, increase `server_names_hash_bucket_size` in the `http` context (for example, to 128) and test again.

Finally, open `http://ONION_HOSTNAME/` in Tor Browser. Check a profile, media, sign-in and live updates on your deployment. Mastodon may generate absolute links, media URLs or streaming connections that use your public domain or another host.

### Using Alt-Svc {#alt-svc}

With `Alt-Svc`, a compatible client may connect to an alternative endpoint while keeping the public HTTPS origin. That endpoint needs a reachable service on the advertised port, support for the advertised protocol and a TLS certificate valid for the original public hostname. The HTTP listener above is sufficient for Onion-Location. [RFC 7838](https://www.rfc-editor.org/rfc/rfc7838.html#section-2.1)

## Encryption and HTTPS {#gotchas}

Tor encrypts connections between Tor Browser and the onion service and authenticates the service using its address. In this setup Tor hands the request to Nginx over local HTTP. To visit the onion URL directly with HTTPS, also configure a virtual port 443 in Tor, a TLS listener and a certificate valid for the onion hostname. [Tor Project guidance on HTTPS](https://community.torproject.org/onion-services/advanced/https/)
