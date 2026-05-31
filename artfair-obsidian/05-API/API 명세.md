---
tags: [API, FastAPI, 백엔드]
created: 2026-05-31
status: 설계중
MOC: "[[🗺️ 전체 MOC]]"
---

# API 명세

## Base URL

```
개발: http://localhost:8000/api/v1
운영: https://api.artfair-platform.com/api/v1
```

---

## 채팅 / Q&A

### `POST /chat`

사용자 자연어 질문 → LLM 응답

```http
POST /api/v1/chat
Content-Type: application/json

{
  "message": "이번 키아프에 추상화 작가 누가 나와?",
  "session_id": "abc123",
  "stream": true
}
```

**응답 (스트리밍)**

```http
data: {"type": "text", "content": "이번 키아프 서울(2026)에"}
data: {"type": "text", "content": " 참가하는 추상화 작가로는..."}
data: {"type": "sources", "data": [{"id": "...", "name": "키아프 2026", "url": "..."}]}
data: {"type": "done"}
```

---

## 페어 (행사)

### `GET /fairs`

페어 목록 조회

```http
GET /api/v1/fairs?status=upcoming&limit=20&offset=0
```

```json
{
  "total": 8,
  "items": [
    {
      "id": "uuid",
      "name": "2026 키아프 서울",
      "venue": "코엑스",
      "start_date": "2026-09-02",
      "end_date": "2026-09-06",
      "status": "upcoming",
      "artist_count": 0,
      "gallery_count": 0
    }
  ]
}
```

### `GET /fairs/{id}`

페어 상세 조회 (참가 갤러리·작가 포함)

```http
GET /api/v1/fairs/{fair_id}
```

### `GET /fairs/{id}/artists`

페어 참가 작가 목록

```http
GET /api/v1/fairs/{fair_id}/artists?genre=추상&confirmed=true
```

---

## 작가

### `GET /artists`

작가 목록 / 검색

```http
GET /api/v1/artists?q=홍길동&genre=회화&limit=20
```

### `GET /artists/{id}`

작가 상세 (참가 페어 이력 포함)

```http
GET /api/v1/artists/{artist_id}
```

```json
{
  "id": "uuid",
  "name": "홍길동",
  "genre": "회화",
  "instagram": "@honggildong_art",
  "upcoming_fairs": [
    {
      "fair_name": "2026 키아프 서울",
      "start_date": "2026-09-02",
      "gallery": "갤러리현대"
    }
  ],
  "past_fairs": [...]
}
```

### `POST /artists/{id}/subscribe`

작가 출품 알림 구독

```http
POST /api/v1/artists/{artist_id}/subscribe
Authorization: Bearer {token}

{
  "notify_email": true,
  "notify_push": false
}
```

---

## 크롤링 (내부 / 관리자)

### `POST /admin/crawl/trigger`

수동 크롤링 트리거

```http
POST /api/v1/admin/crawl/trigger
X-Admin-Key: {admin_key}

{
  "target": "kiaf",   // kiaf | hwami | coex | all
  "force": false
}
```

### `GET /admin/crawl/logs`

크롤링 이력 조회

```http
GET /api/v1/admin/crawl/logs?limit=50
```

---

## FastAPI 라우터 구조

```python
# main.py
from fastapi import FastAPI
from app.api import chat, fairs, artists, admin

app = FastAPI(title="Art Fair Platform API")

app.include_router(chat.router,    prefix="/api/v1/chat")
app.include_router(fairs.router,   prefix="/api/v1/fairs")
app.include_router(artists.router, prefix="/api/v1/artists")
app.include_router(admin.router,   prefix="/api/v1/admin")
```

---

## 에러 응답 형식

```json
{
  "error": {
    "code": "ARTIST_NOT_FOUND",
    "message": "해당 작가를 찾을 수 없습니다",
    "detail": null
  }
}
```

| HTTP 코드 | 상황 |
|-----------|------|
| 200 | 성공 |
| 400 | 잘못된 요청 |
| 401 | 인증 필요 |
| 404 | 리소스 없음 |
| 429 | 요청 초과 (Rate limit) |
| 500 | 서버 오류 |

---

## 관련 문서

- [[전체 아키텍처]]
- [[데이터 모델]]
- [[프론트엔드 설계]]
