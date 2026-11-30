# 한국어판 번역 및 검수 기록

## 범위와 기준

현재 한국어판은 2026년 11월 24일의 [원문 커밋 `17a9c686`](https://github.com/mastodon/documentation/commit/17a9c686632716106009b5b1e3e369d1055aaa03)을 기준으로 합니다. 아래에는 첫 번역과 후속 검수를 구분해 기록합니다.

### 첫 번역 (기준 커밋 `f9e4c011`)

`content/en`의 Markdown 193개를 같은 경로의 `content/ko`로 번역했습니다. 사용자 안내 13개, 운영 21개, 클라이언트 개발 7개, 개발 기여 11개, API 안내 5개, API 메서드 56개, 엔터티 73개, 표준·프로토콜 6개와 첫 화면 1개입니다.

번역에는 GPT-6.1 Sol을 사용하고, GPT-6 Astra 에이전트 3개가 영역을 나눠 검수했습니다. 모든 파일에 구조·코드·숫자·버전·유형·영어 잔존 검사를 적용했으며, 수동 의미 검토는 인증, 권한, 공개 범위, 서명 검증, 계정 이전, 파괴적 CLI, 설치·백업·업그레이드 등 중요 구간에 집중했습니다. 모든 문장을 하나씩 대조한 전수 의미 검수는 아닙니다.

주요 검수 수정: API 메서드의 인증 헤더 설명 240곳, 인용 허용의 주체와 대상, 중재 신고의 수신자, `AUTHORIZED_FETCH` 설명, 누락된 캡션 및 용어 표현을 다듬었습니다.

## 원문 링크 보완

원문 빌드에서 확인한 잘못된 내부 링크 18건을 보완했습니다.

- Markdown 목적지 16건은 [link_corrections.json](scripts/link_corrections.json)에 원래 값과 수정값을 기록했습니다. 구조 검사에서도 이 명시적인 예외만 허용합니다.
- 경고 상자 안의 같은 문서 앵커 2건은 Hugo 렌더링에서 페이지 맥락이 사라지는 문제였습니다. `markdownify`를 페이지의 `RenderString`으로 바꾸어 해결했습니다.
- 번역된 제목에는 영문 원문의 제목 ID를 명시하여 기존 앵커가 유지되도록 했습니다.
- 한국어판을 기본 언어로 설정하면서 영어의 절대 경로 별칭이 한국어 페이지를 덮어쓰는 충돌을 발견했습니다. 영어의 이전 경로 별칭 생성을 비활성화했습니다. 영어 본문은 `/en/` 아래의 정식 경로에서 계속 제공됩니다.

## 2026년 11월 30일 원문 동기화 및 재검수

기준 커밋 이후의 원문 변경 5건을 병합했습니다. 개발 환경 설정은 마스토돈 저장소의 개발 안내로 연결하고, 계정 확인 API 응답 예제에 `uri`를 추가했습니다. 서버의 컬렉션 제한과 5.0.0의 `Application.vapid_key` 제거를 한국어판에 반영했습니다. 안내 상자 안의 링크도 원문에서 채택한 방식으로 렌더링합니다. [원문 변경 내역](https://github.com/mastodon/documentation/compare/f9e4c011...17a9c686)

### Tor 운영 안내

어니언 주소와 서버 설정 예제의 오류가 영문 원문과 기존 중국어판에도 있어 이 저장소의 세 언어판을 함께 교정했습니다. v3 주소 생성, Tor 가상 포트와 Nginx의 루프백 수신 포트, 마스토돈의 호스트 허용 설정, 공개 HTTPS 페이지의 `Onion-Location` 응답을 한 구성으로 설명합니다. 한국어·영어 설정 참조에는 외부 어니언 서비스로 요청을 보낼 때 사용하는 프록시 설정도 추가했습니다. [Tor 주소 규격](https://spec.torproject.org/rend-spec/encoding-onion-addresses.html) · [Tor 헤더 규칙](https://community.torproject.org/onion-services/advanced/onion-location/) · [마스토돈 호스트 설정](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/config/initializers/1_hosts.rb) · [마스토돈 요청 클라이언트](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/app/lib/request.rb)

Tor 0.4.9.11을 네트워크 연결 없이 실행해 임시 서비스의 v3 호스트 이름과 체크섬을 확인했습니다. 별도 Nginx에서 임시 백엔드를 사용해 공개 HTTPS와 어니언용 로컬 HTTP로 각각 정적 페이지와 프록시 페이지를 요청했습니다. 네 경우 모두 예상한 헤더가 반환됐고 공개 사이트가 안내하는 어니언 URL에 요청 경로와 쿼리가 보존됐습니다. 운영 중인 마스토돈 서버의 로그인·스트리밍이나 실제 Tor 네트워크를 통한 접속은 이 시험의 범위 밖입니다.

### 사용자·운영·개발·API 문서

- 개인 멘션에 인용을 넣을 때 멘션해야 하는 사람과 개인 멘션 자체의 인용 제한을 바로잡았습니다. 북마크 CSV 가져오기와 내보내기도 구현을 확인해 개요에 명시했습니다. [게시물 작성](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/app/services/post_status_service.rb) · [인용 권한](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/app/models/concerns/status/interaction_policy_concern.rb) · [CSV 가져오기](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/app/services/bulk_import_row_service.rb)
- 설치 예제의 인증서 지시문, `tootctl domains purge`, 이모지 가져오기와 피드 재생성 명령을 교정했습니다. Sidekiq의 동시 처리 스레드 수, Redis 분리 후 재시작할 서비스, S3 단일 요청이 적용되는 다운로드 동작, 원격 계정 정지 시 팔로우 해제 방향도 수정했습니다. [명령줄 구현](https://github.com/mastodon/mastodon/tree/b883ea22f980049fbcde03bd4e4e82a7bc22470f/lib/mastodon/cli) · [Sidekiq 설정](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/config/sidekiq.yml) · [S3 다운로드](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/config/initializers/paperclip.rb)
- 객체 무결성 증명 용어, 알림의 대상과 원인이 되는 활동, 페이지네이션의 경계와 방향, 연간 보고서의 대상, 관리자 통계 매개변수와 IP 차단 규칙의 적용 범위, 빈 배열을 허용하는 필터·인용 정책 필드의 설명을 교정했습니다. [객체 무결성 증명 구현](https://github.com/mastodon/mastodon/blob/b883ea22f980049fbcde03bd4e4e82a7bc22470f/app/lib/activitypub/object_integrity_proof.rb)
- 한국어 문서 193개 전체에 구조 검사를 적용했습니다. 운영·사용자·개발 문서는 해당 영역별로 읽고, API 메서드와 엔터티는 전체 파일을 대상으로 조건·방향·형식 등 의미가 달라지기 쉬운 표현을 골라 대조했습니다. 엔터티 73개에서는 필드 설명 728쌍과 열거형 값 설명 175쌍을 대조했습니다. 유형과 null 허용 여부 729건은 별도 검사했습니다. 개별 Mastodon 버전에서 모든 기능을 실행하거나 모든 문장을 대조한 결과는 아닙니다.

## 재현 가능한 검증

저장소에서 Hugo Extended 0.152.2와 Python 3으로 실행합니다.

```sh
python3 scripts/check_translation.py --report-english
hugo --minify --printPathWarnings
python3 scripts/check_site.py public --base-url https://yjsoft.github.io/mastodon-documentation-kr/
```

번역 검사는 193/193 파일 대응, 코드 블록·인라인 코드·명시적 앵커·링크·shortcode 보존을 확인합니다. 사이트 검사는 각 한국어 원문 페이지에서 내부 링크, 앵커, 이미지, 영상 및 스타일·스크립트 리소스 경로를 확인합니다. 외부 서비스 링크의 생존 여부나 실제 Mastodon 서버 동작은 검사하지 않습니다.
