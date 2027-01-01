# card-invitation

모바일에서 초대장을 만들어 링크로 보내는 웹앱입니다. 받는 사람이 수락하면 초대장 카드를 볼 수 있고, 약속 1시간 전부터는 서로의 위치를 지도에서 확인합니다.

<p align="center">
  <img src="docs/images/hero.png" alt="초대장 만들기, 수락하기, 카드 확인하기, 실시간 위치 보기로 이어지는 네 개의 모바일 화면" width="100%">
</p>

**기술 스택:** Next.js 14 (App Router) · React 18 · TypeScript · sharp · Leaflet · Docker · Caddy

> 이미지 속 약속과 참석자 위치는 모두 예시 데이터입니다.

## 주요 기능

<p align="center">
  <img src="docs/images/demo.gif" alt="장소를 입력하고 테마를 바꿔 초대장을 보낸 뒤, 도망가는 아니요 버튼 대신 네를 눌러 완성된 카드를 확인하는 과정" width="640">
</p>

| 테마 선택 | 초대장 카드 | 실시간 위치 |
| :---: | :---: | :---: |
| <a href="docs/images/step-02-theme.png"><img src="docs/images/step-02-theme.png" alt="주말 데이트 테마를 고른 초대장 작성 화면" width="260"></a> | <a href="docs/images/step-05-result.png"><img src="docs/images/step-05-result.png" alt="날짜, 시간, 장소, 사진이 담긴 완성된 초대장 카드" width="260"></a> | <a href="docs/images/map.png"><img src="docs/images/map.png" alt="참석자들의 위치가 번호로 표시된 지도 화면" width="260"></a> |
| 생일, 크리스마스 등 11가지 | 수락하면 볼 수 있습니다 | 카드를 누르면 지도로 뒤집힙니다 |

화면에 잘 드러나지 않는 기능도 있습니다.

- **사진 최적화:** HEIC 사진을 변환하고, 긴 변을 1280px 이하로 줄여 WebP로 저장합니다.
- **다국어:** 브라우저 언어에 맞춰 11개 언어로 표시합니다.
- **자동 정리:** 약속 날짜가 지났거나 만든 지 30일이 된 초대장과 사진을 지웁니다.

## 전체 아키텍처

<p align="center">
  <a href="docs/images/architecture.png"><img src="docs/images/architecture.png" alt="사용자, 화면, 서버, 저장소와 외부 서비스로 이어지는 구조와 초대장 한 건이 작성부터 정리까지 처리되는 여섯 단계" width="720"></a>
</p>

## 처리 흐름

초대장을 만들고 수락하는 과정입니다.

```mermaid
sequenceDiagram
    actor A as 만드는 사람
    actor B as 받는 사람
    participant W as 화면
    participant S as 서버
    participant F as 파일 저장소

    A->>W: 내용과 사진 입력
    W->>W: 사진 축소
    W->>S: 초대장 생성 요청
    alt 지원하지 않거나 손상된 사진
        S-->>W: 400 오류
        W-->>A: 사진을 바꾸라고 안내
    else 정상
        S->>F: 사진과 초대장 저장
        S-->>W: 초대장 ID
        W-->>A: 공유 링크 표시
    end

    A->>B: 링크 전달
    B->>W: 링크 열기
    W->>S: 초대장 조회
    alt 날짜가 지났거나 없는 초대장
        S-->>W: 404 오류
        W-->>B: 만료 안내
    else 정상
        S-->>W: 초대장 내용
        B->>W: "네" 선택
        W->>S: 수락 기록 요청
        S->>F: 수락 횟수 저장
        W-->>B: 초대장 카드 표시
    end
```

수락 기록에 실패해도 받는 사람은 카드 화면으로 넘어갑니다.

## 설계 이유

- **데이터베이스 대신 JSON 파일을 씁니다.** 초대장은 약속이 끝나면 지워지는 짧은 데이터입니다. 서버 한 대로 운영하는 규모라 설치와 관리가 간단한 쪽을 골랐습니다.
- **지난 초대장은 요청이 올 때 정리합니다.** 초대장을 만들거나 조회할 때 만료된 항목을 함께 지웁니다. 별도의 예약 작업이 필요 없습니다.
- **사진은 브라우저와 서버에서 두 번 처리합니다.** 브라우저에서 먼저 줄여 전송량을 낮춥니다. 서버는 형식을 다시 검사하고 같은 기준으로 저장합니다.
- **위치는 파일에 남기지 않습니다.** 서버 메모리에만 두므로 서버를 다시 시작하면 사라집니다.
- **위치 수신에는 Server-Sent Events를 씁니다.** 서버가 4초마다 전체 위치를 보내는 한 방향 흐름입니다. 내 위치는 일반 HTTP 요청으로 보내므로 WebSocket 서버가 필요 없습니다.
- **브라우저 저장소에는 사진 원본을 넣지 않습니다.** 모바일 브라우저의 저장 용량을 넘길 수 있어서, 올린 사진 대신 테마 기본 이미지의 주소를 저장합니다.

### 알아 둘 한계

- 서버 한 대에서 쓰는 구조입니다. 여러 대로 늘리면 파일과 위치 정보가 서로 맞지 않습니다.
- 로그인이 없어서 링크를 아는 사람은 누구나 초대장과 위치를 볼 수 있습니다.
- 수락 수는 사람 수가 아니라 "네"를 누른 횟수입니다.

## 실행과 사용

Node.js 20 이상과 npm이 필요합니다.

```bash
git clone https://github.com/kkami121/card-invitation.git
cd card-invitation
npm install
npm run dev
```

1. `http://localhost:3000`을 열면 작성 화면으로 이동합니다.
2. 장소를 입력하고 좌우 화살표로 테마를 고릅니다.
3. **초대장 보내기**를 누른 뒤 링크를 복사합니다.
4. 시크릿 창에서 링크를 열고 "아니요"와 "네"를 차례로 눌러 봅니다.
5. 완성된 카드를 누르면 지도로 뒤집힙니다. 약속 시간이 1시간 넘게 남았다면 남은 시간이 표시됩니다.

초대장은 `data/`에, 올린 사진은 `public/uploads/`에 저장됩니다.

## 지도 설정

지도 배경은 [CARTO](https://carto.com/basemaps/apikey) API 키가 있어야 제대로 보입니다. 키가 없어도 앱은 동작하지만 지도에 워터마크가 표시됩니다.

`.env.local` 파일을 만들고 키를 넣은 뒤 서버를 다시 시작합니다.

```bash
NEXT_PUBLIC_CARTO_API_KEY=발급받은_키
```

위치 공유는 브라우저의 위치 권한이 필요하며, `localhost`나 HTTPS 주소에서만 동작합니다.

## 폴더 구조

```text
app/create, accept, result   작성, 수락, 결과 화면
app/api/                     초대장, 사진, 위치, 통계 API
components/                  초대장 카드, 지도, 입력 부품
lib/server/invitations.ts    저장, 사진 처리, 자동 정리
lib/locationStore.ts         참석자 위치 (메모리)
lib/themes.ts                11가지 테마
lib/translations/            11개 언어 문구
middleware.ts                언어 감지
public/theme-images/         테마 기본 이미지
```

## 확인 방법

자동화된 테스트는 아직 없습니다. 아래 명령으로 타입 오류와 빌드 가능 여부를 확인합니다.

```bash
npm run build
```
