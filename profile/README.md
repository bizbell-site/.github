<div align="center">

<img src="https://avatars.githubusercontent.com/u/250478246?s=200&v=4" width="80" alt="BizBell" />

# BizBell

**조달 공고 통합 검색 · RFP AI 분석 · HWP 자동화**

공공 조달 시장의 정보 비대칭을 해소합니다.

<a href="https://bizbell.site">서비스 바로가기</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="mailto:contact@bizbell.site">문의하기</a>

</div>

---

### 제품

| | 제품 | 설명 | 플랫폼 |
|---|---|---|---|
| :mag: | **BizBell** | 나라장터 · 국방조달 · 학교장터 등 조달 공고 통합 검색 | Web |
| :robot: | **BizBell Desktop** | AI 기반 HWP 문서 자동 편집 + 조달 공고 탐색 통합 앱 | Windows |
| :gear: | **BizBell Worker** | RFP 문서 자동 분석 엔진 | Server |

### 아키텍처

```
@bizbell/ui ─────────┐
  공유 React 컴포넌트   ├──→ BizBell Web (Next.js 15 · Vercel)
@bizbell/api ────────┤
  공유 API · 타입      ├──→ BizBell Desktop (Tauri v2 · Windows)
                     │
                     └──→ BizBell Worker (FastAPI · Railway)
```

### 기술 스택

<p>
  <img src="https://img.shields.io/badge/Next.js_15-000?style=flat-square&logo=next.js" />
  <img src="https://img.shields.io/badge/Tauri_v2-FFC131?style=flat-square&logo=tauri&logoColor=black" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Rust-000?style=flat-square&logo=rust" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-000?style=flat-square&logo=vercel" />
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway" />
</p>
