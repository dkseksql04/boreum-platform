# 보름 플랫폼

YoungCoreCrew 독서 모임 플랫폼 — 프론트엔드 + 백엔드 모노레포

## 구조

```
boreum-platform/
├── frontend/   # Next.js (TypeScript) — Vercel 배포
└── backend/    # FastAPI (Python) — Render 배포
```

## 로컬 실행

### 최초 설정

```bash
# 의존성 설치
npm install           # root devDependencies (concurrently)
npm run setup         # frontend npm + backend pip 한번에 설치

# 환경변수 설정
cp frontend/.env.example frontend/.env.local   # Supabase 키 등 입력
cp backend/.env.example backend/.env           # DB URL 등 입력 (있는 경우)
```

### 개발 서버 실행

```bash
npm run dev
```

- 프론트엔드: http://localhost:3000
- 백엔드 API: http://localhost:8000
- Swagger 문서: http://localhost:8000/docs
