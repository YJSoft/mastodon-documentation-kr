---
title: 개발 환경 설정하기
description: 마스토돈 개발을 시작하는 방법을 안내합니다.
menu:
  docs:
    weight: 20
    parent: dev
---

## 개발 환경 설정 {#development-environment-setup}

마스토돈 개발 환경을 설정하려면 저장소의 [DEVELOPMENT.md](https://github.com/mastodon/mastodon/blob/main/docs/DEVELOPMENT.md) 파일을 참고하세요.

## 개발 중 이메일 다루기 {#working-with-emails-in-development}

개발 모드에서 마스토돈은 [Letter Opener](https://github.com/ryanb/letter_opener)라는 gem으로 이메일을 “전송”합니다. 이를 통해 실제로 SMTP 서버에서 이메일을 보내지 않고도 브라우저에서 이메일을 디버깅할 수 있습니다.

이메일을 다루려면 Sidekiq, Redis, PostgreSQL을 실행해야 합니다. 그런 다음 `http://localhost:3000/letter_opener/`에서 이메일을 확인할 수 있습니다.

Docker에서 개발한다면 `REMOTE_DEV=true` 환경 변수를 설정해야 합니다.

## 테스트 실행 준비 {#preparing-to-run-tests}

테스트 데이터베이스를 설정합니다.

```sh
RAILS_ENV=test bin/rails db:setup
```

테스트 모드에서 사용할 사전 컴파일 에셋을 생성합니다.

```sh
RAILS_ENV=test bin/rails assets:precompile
```

## 테스트에 유용한 명령 {#testing}

`RAILS_ENV=test bin/rspec`
: Ruby 테스트 모음을 실행합니다.

`yarn run test`
: JavaScript 테스트 모음을 실행합니다.

`bin/rubocop`
: Ruby 코드가 프로젝트 코드 스타일을 따르는지 검사합니다.

## 개발 서버 업데이트하기 {#update}

`bundle install`
: Ruby gem을 업데이트하고 새 의존성을 설치합니다.

`yarn install`
: JavaScript 패키지를 업데이트하고 새 의존성을 설치합니다.

`RAILS_ENV=development bin/rails db:migrate`
: 개발 서버의 데이터베이스에 새 데이터베이스 마이그레이션을 실행합니다.
