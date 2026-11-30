---
title: Tor 어니언 서비스
description: 운영 중인 마스토돈 서버에 Tor로 접속할 수 있는 주소를 추가합니다.
menu:
  docs:
    weight: 20
    parent: admin-optional
---

운영 중인 마스토돈 서버에 `.onion` 주소를 추가하면 이용자가 Tor 브라우저로 접속할 수 있습니다. 계정 주소와 연합에는 기존 도메인을 계속 사용합니다. 아래 예시는 공개 HTTPS 사이트가 이미 작동하고 Tor와 Nginx가 같은 호스트에서 실행되는 환경을 기준으로 합니다.

## Tor 설치 {#install}

서버 운영체제에 맞는 [Tor 프로젝트 설치 안내](https://support.torproject.org/little-t-tor/getting-started/installing/)에 따라 Tor 데몬을 설치합니다. 아래 경로와 systemd 유닛 이름은 Debian의 기본 Tor 인스턴스를 기준으로 합니다.

## 어니언 주소 생성 {#configure}

`/etc/tor/torrc`에 다음 두 줄을 추가합니다. Tor는 어니언 서비스의 가상 포트 80으로 들어온 연결을 같은 호스트의 루프백 인터페이스에서 수신하는 Nginx에 전달합니다. 사용하지 않는 로컬 포트를 골라 Tor와 Nginx 양쪽에 같은 번호를 지정합니다.

```text
HiddenServiceDir /var/lib/tor/mastodon/
HiddenServicePort 80 127.0.0.1:8080
```

데몬을 재시작한 뒤 Tor가 생성한 호스트 이름을 확인합니다. 서비스 디렉터리의 나머지 파일은 비공개로 보관합니다. 비밀 키를 가진 사람은 같은 주소로 서비스를 운영할 수 있습니다.

```bash
sudo systemctl restart tor@default.service
sudo cat /var/lib/tor/mastodon/hostname
```

v3 호스트 이름은 Base32 문자 56자(소문자 a–z와 숫자 2–7) 뒤에 `.onion`이 붙는 형식입니다. 56자에는 서비스 공개 키, 체크섬, 버전이 인코딩되어 있습니다. 아래 예시의 `ONION_HOSTNAME`을 모두 파일에서 읽은 **접미사까지 포함한 호스트 이름 전체**로 바꿉니다. [Tor 주소 규격](https://spec.torproject.org/rend-spec/encoding-onion-addresses.html) · [어니언 서비스 설정 안내](https://community.torproject.org/onion-services/setup/)

## 마스토돈과 Nginx 설정 {#nginx}

Rails가 이 호스트 이름으로 들어오는 요청을 받도록 `.env.production`의 `ALTERNATE_DOMAINS`에 주소를 추가합니다. 스킴이나 경로 없이 호스트 이름만 씁니다. 기존 값이 있으면 쉼표로 구분해 뒤에 추가합니다. `LOCAL_DOMAIN`과 `WEB_DOMAIN`은 원래 값으로 두고 이 환경 설정을 사용하는 마스토돈 프로세스를 재시작합니다.

```ini
ALTERNATE_DOMAINS=ONION_HOSTNAME
```

운영 중인 HTTPS 서버 블록에서 마스토돈 애플리케이션에 해당하는 지시문을 `/etc/nginx/snippets/mastodon-app.conf`로 옮기고 두 서버 블록에서 이 파일을 불러옵니다. 문서 루트, 업로드 용량 제한, 정적 파일 경로, 스트리밍 및 Rails 프록시 경로, 오류 처리를 공유합니다. 수신 주소, 호스트 이름, TLS 설정은 각 서버 블록에 두고, 공개 사이트의 HTTP→HTTPS 리디렉션은 공개 HTTP 블록에 둡니다. 배포 환경에서 어떤 지시문을 옮길지는 [마스토돈 Nginx 설정 예제](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/dist/nginx.conf)를 참고하세요.

```nginx
server {
    listen 127.0.0.1:8080;
    server_name ONION_HOSTNAME;
    include /etc/nginx/snippets/mastodon-app.conf;
}
```

프록시 경로에서는 `proxy_set_header Host $host`와 `proxy_set_header X-Forwarded-Proto $scheme`으로 요청의 호스트 이름과 실제 스킴을 전달합니다. 현재 마스토돈은 어니언 호스트에 대해 자동 HTTPS 리디렉션을 건너뜁니다. [마스토돈 프로덕션 설정](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/config/environments/production.rb)

Tor는 루프백 주소에서 Nginx에 연결하며 방문자의 IP 주소를 전달하지 않습니다. Nginx가 공개 요청도 직접 받는 환경이라면 Rails와 스트리밍 프록시 경로 양쪽에서 기존 클라이언트 IP 전달 지시문을 아래 설정으로 교체합니다. 공개 사이트 앞에 신뢰하는 프록시가 따로 있다면 공개 경로에는 검증된 클라이언트 IP 전달 설정을 유지하고, 어니언 경로에 아래 설정을 적용합니다. 여러 어니언 이용자가 같은 IP 주소로 보이기 때문에 IP별 요청 한도를 공유할 수 있습니다.

```nginx
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header Forwarded "";
proxy_set_header Client-IP "";
```

## 어니언 주소 안내 및 접속 확인 {#http}

Tor 브라우저는 공개 HTTPS 사이트를 방문한 이용자에게 같은 페이지의 어니언 주소를 안내할 수 있습니다. Nginx의 `http` 블록에 아래 설정을 추가하고 `mastodon.example`을 공개 웹 호스트 이름으로 바꿉니다. 생성되는 절대 URL에는 원래 요청의 경로와 쿼리 문자열이 유지됩니다. [Tor 프로젝트의 Onion-Location 안내](https://community.torproject.org/onion-services/advanced/onion-location/)

```nginx
map "$scheme:$host" $mastodon_onion_location {
    default "";
    "https:mastodon.example" http://ONION_HOSTNAME$request_uri;
}
```

HTML을 반환하는 경로의 기존 헤더 옆에 아래 지시문을 추가합니다. 마스토돈 예제에서는 `location /`와 `location @mastodon`이 해당합니다. Nginx의 기본 상속 규칙에서는 자체 헤더를 지정한 경로가 서버 블록의 헤더를 물려받지 않습니다. 위 설정에서 어니언 사이트의 값은 빈 문자열이므로 해당 응답에는 이 헤더가 붙지 않습니다.

```nginx
add_header Onion-Location $mastodon_onion_location always;
```

설정을 검사한 뒤 Nginx를 다시 불러옵니다. 첫 번째 요청으로 응답 상태와 리디렉션 목적지를 살펴보고 루프백 주소에서 마스토돈 페이지가 열리는지 확인합니다. 어니언 호스트의 HTTPS 주소로 리디렉션되면 이 예시의 HTTP 전용 리스너로는 접속할 수 없습니다. 두 번째 요청에서는 응답 헤더의 어니언 주소에 원래 쿼리 문자열까지 들어 있는지 확인합니다.

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -sS -D - -o /dev/null -H 'Host: ONION_HOSTNAME' http://127.0.0.1:8080/
curl -sS -D - -o /dev/null 'https://mastodon.example/about?from=tor'
```

설정 검사에서 긴 호스트 이름 때문에 서버 이름 해시를 구성할 수 없다는 오류가 나오면 `http` 블록의 `server_names_hash_bucket_size` 값을 늘리고(예: 128) 다시 검사합니다.

마지막으로 Tor 브라우저에서 `http://ONION_HOSTNAME/`을 열고 프로필, 미디어, 로그인, 실시간 업데이트를 확인합니다. 마스토돈이 생성하는 절대 링크, 미디어 URL, 스트리밍 연결에는 설정에 따라 공개 도메인이나 별도 호스트가 쓰일 수 있습니다.

### Alt-Svc를 사용하는 경우 {#alt-svc}

`Alt-Svc`를 지원하는 클라이언트는 공개 HTTPS 사이트의 출처(origin)를 유지하면서 다른 엔드포인트로 연결할 수 있습니다. 대체 엔드포인트는 광고한 포트에서 해당 프로토콜을 제공해야 하며, 원래 공개 호스트 이름에 유효한 TLS 인증서가 필요합니다. Onion-Location으로 어니언 주소를 안내할 때는 위의 HTTP 리스너만으로 충분합니다. [RFC 7838](https://www.rfc-editor.org/rfc/rfc7838.html#section-2.1)

## 암호화와 HTTPS {#gotchas}

Tor는 브라우저와 어니언 서비스 사이의 연결을 암호화하고 어니언 주소를 이용해 서비스의 신원을 확인합니다. 이 예시에서 Tor는 같은 호스트의 Nginx에 로컬 HTTP로 요청을 전달합니다. 어니언 주소 자체에 HTTPS로 접속하려면 Tor의 가상 포트 443, TLS를 수신하는 웹 서버, 해당 어니언 호스트 이름에 유효한 인증서를 추가로 설정해야 합니다. [Tor 프로젝트의 HTTPS 안내](https://community.torproject.org/onion-services/advanced/https/)
