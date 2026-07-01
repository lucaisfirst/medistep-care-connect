# 변경 이력 (CHANGELOG)

이 문서는 메디스텝(MediStep) 프로젝트의 주요 개발 이력을 정리합니다.

---

## [1.0.0] — 고객사 전달용 정리 버전

### 문서화
- 한국어 종합 `README.md` 작성(프로젝트 소개·기능·기술 스택·실행·배포·교체 항목·로드맵)
- `docs/개발_가이드.md`, `docs/커스터마이징_가이드.md`, `docs/배포_가이드.md` 추가
- 본 `CHANGELOG.md` 추가

### 정리 (고객사 전달 준비)
- 개발용 외부 도구 참조 제거 및 설정 정리
  - `vite.config.ts`에서 개발 전용 태거 플러그인 제거
  - `package.json` 프로젝트명 `medistep-care-connect`(v1.0.0)로 정리 및 불필요한 개발 의존성 제거
  - `index.html` 메타 태그를 한국어 SEO(제목·설명·OG) 기준으로 교체
- 중복 락파일(`bun.lockb`) 제거, `package-lock.json`(npm) 기준으로 통일
- 민감 정보 점검 완료: **API 키·비밀번호·`.env` 등 민감 정보 없음**(순수 프론트엔드)

---

## 개발 히스토리 (초기 구축)

프로젝트는 다음 순서로 구축되었습니다.

### 3단계 — 서비스 디자인 및 기능 고도화
> "Refactor: Improve service design and features"
- 초기 개발 단계 표시용 컴포넌트를 제거하고 **실제 마케팅 랜딩 페이지로 전환**
- 병원 검색(`HospitalSearch`), 서비스 특징(`ServiceFeatures`), 상담 프로세스(`ConsultationProcess`), 이용 후기(`Testimonials`), 푸터(`Footer`) 신규 구현
- 헤더/히어로 섹션 디자인 개선

### 2단계 — 기획(PRD) 및 초기 화면 구현
> "Refactor: Implement PRD and Dashboard Design"
- 기획서(PRD) 기반 초기 헤더·히어로 섹션 구현
- 개발 단계 안내 컴포넌트(`DevelopmentPhases`) 임시 추가(이후 3단계에서 제거)

### 1단계 — 프로젝트 스캐폴딩
> "Use tech stack vite_react_shadcn_ts"
- Vite + React + TypeScript + Tailwind CSS + shadcn/ui 기반 프로젝트 초기 설정
- shadcn/ui 공통 컴포넌트(48종) 및 빌드/린트 설정 구성

---

## 버전 표기 규칙

- `MAJOR.MINOR.PATCH` (예: 1.0.0)
- MAJOR: 큰 구조 변경 / MINOR: 기능 추가 / PATCH: 버그 수정·문구 변경
