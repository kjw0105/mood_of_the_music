# Mood of Music

**음악 취향을 하나의 카드로 표현하고 공유하는 웹 애플리케이션**

음악 검색과 미리듣기부터 개인 취향 카드 제작, 공유, 곡별 반응까지 연결한 개인 프로젝트입니다.

[Portfolio case study](https://kjw0105.github.io/projects/mood-of-music.html)

## Features

- iTunes Search API를 활용한 곡명·아티스트 검색 및 앨범 커버 표시
- 오디오 미리듣기, 재생 상태 및 큐 관리
- 3–5곡과 분위기, 최대 3개 장르를 조합한 취향 카드 생성
- localStorage 기반 개인 카드 저장 및 삭제
- URL fragment를 활용한 카드 공유
- Firebase 익명 인증 및 Firestore 기반 곡별 별점·댓글
- 반응형 웹 레이아웃

## Architecture

```mermaid
flowchart LR
    U[User] --> W[Web application]
    W --> A[iTunes Search API]
    W --> L[localStorage]
    W --> S[Share URL]
    W --> F[Firebase Auth]
    F --> D[Cloud Firestore]
    W --> D
```

카드 데이터는 브라우저에 저장하고 공유 링크에 인코딩합니다. Firestore는 곡별 별점과 댓글을 관리합니다.

## Tech stack

| Area | Technology |
| --- | --- |
| Frontend | HTML, CSS, Vanilla JavaScript |
| Music | iTunes Search API, HTML Audio |
| Data | localStorage, Cloud Firestore |
| Authentication | Firebase Anonymous Authentication |

## Run locally

Python 3가 설치되어 있다면 저장소를 내려받은 후 로컬 HTTP 서버를 실행합니다.

```bash
git clone https://github.com/kjw0105/mood_of_the_music.git
cd mood_of_the_music
python -m http.server 8000
```

브라우저에서 http://localhost:8000 을 엽니다.

별점·댓글 기능을 사용하려면 자신의 Firebase 웹 앱 설정, 익명 인증 및 Firestore를 구성하고 `firestore.rules`를 검토·적용해야 합니다. 외부 API 사용에는 인터넷 연결이 필요합니다.

## Repository structure

| File | Purpose |
| --- | --- |
| `index.html` | UI, 음악 검색, 재생, 카드 및 Firebase 연동 |
| `firestore.rules` | 별점과 댓글에 대한 접근 제어 규칙 |

## Scope & next steps

개인 개발 프로토타입입니다. 실제 사용자 규모나 서비스 성능은 측정하지 않았습니다. 향후 HTML/CSS/JS 모듈 분리, 공유 데이터 입력 검증, API 오류 처리, 보안 규칙 테스트를 개선할 수 있습니다.
