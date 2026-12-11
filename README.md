# Frontend Lab

프론트엔드 개발 기술의 동작 원리, 실제 문제, 구현 방법의 장단점, 성능 및 코드 설계를 직접 실험하고 검증하는 학습 저장소다.

## 1. 목적

- React와 Next.js의 렌더링 및 내부 동작을 이해한다.
- 중복 요청, 응답 순서 역전, 오래된 캐시, 메모리 누수 등 실제 개발 문제를 재현하고 해결한다.
- 같은 요구사항을 여러 방식으로 구현하고 성능, 안정성, 유지보수성을 비교한다.
- 측정 결과와 코드 리뷰를 근거로 기술 선택 이유와 한계를 설명할 수 있도록 한다.

완성된 쇼핑몰이나 실험실 자체의 화려한 UI를 만드는 것이 목적은 아니다. 실험 시나리오는 상품, 검색, 주문, 인증 등 실제 서비스에서 흔히 볼 수 있는 상황을 활용하되 특정 도메인에 제한하지 않는다.

## 2. 개발 환경

| 구분          | 초기 기준                             |
| ------------- | ------------------------------------- |
| 런타임        | Node.js 24 LTS                        |
| 패키지 매니저 | npm                                   |
| 언어          | TypeScript (strict)                   |
| 프레임워크    | Next.js 16.x (App Router), React 19.x |
| 스타일        | Tailwind CSS                          |
| HTTP          | Fetch API                             |
| 코드 품질     | ESLint, Prettier                      |
| 아이콘        | Lucide React (필요 시)                |
| 실험용 API    | Next.js Route Handler                 |
| 버전 관리     | Git, GitHub                           |

React Compiler는 초기에는 끄고, 별도 실험에서 활성화 전후를 비교한다. 정확한 패치 버전은 설치 후 lockfile과 실행 환경에 기록한다.

TanStack Query, Zustand, Redux Toolkit, Jotai, Axios, React Hook Form, Zod, MSW, Vitest, React Testing Library, Playwright 등은 관련 실험 시점에 도입한다. 실제 백엔드가 필요한 경우 별도 `backend-lab` 또는 독립적인 테스트 서버와 연동한다.

## 3. 저장소 구성

하나의 Next.js 앱을 기본 실험 환경으로 사용하고, 실험마다 URL을 부여한다. 공통 환경으로 비교하기 어려운 실험(독립 번들, 별도 서버, 프레임워크 설정, 아키텍처 등)은 필요할 때 별도 앱으로 격리한다.

```text
frontend-lab/
├── README.md
├── docs/
│   ├── learning-roadmap.md
│   └── experiment-guide.md
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── globals.css
│   │   ├── event-handling/
│   │   │   └── double-click/
│   │   │       ├── page.tsx
│   │   │       ├── _components/
│   │   │       └── README.md
│   │   └── api/
│   │       └── experiments/
│   │           └── double-click/route.ts
│   └── components/          # 실제로 공유되는 UI만
├── public/
├── package.json
├── package-lock.json
└── tsconfig.json
```

위 트리는 확장 예시다. 초기에는 Next.js 기본 구조를 만들고, 주제별 폴더는 첫 실험을 시작할 때 추가한다. 실험 고유의 UI, Hook, 타입 및 테스트는 해당 실험 가까이에 배치하고, 실제 재사용이 필요한 코드만 공통 영역으로 옮긴다. `_components` 등은 라우팅에서 제외되는 내부 폴더로 활용할 수 있다.

메인 페이지는 실험 목록과 링크만 제공한다. 초기에는 로그인, DB, 관리자 화면, 디자인 시스템을 만들지 않는다. 인증이나 DB가 필요한 경우 해당 실험 범위에서만 도입한다.

## 4. 초기 환경 구성

GitHub 저장소 `frontend-lab`은 이미 존재한다. 아래는 해당 저장소를 로컬에 clone한 뒤 초기화하는 절차다. 기존 파일을 확인하고 변경사항을 백업 또는 커밋한 상태에서 진행한다.

```bash
cd frontend-lab
node -v
npm -v
git status --short
ls -la
```

Node.js 24 계열을 사용한다. 이미 `package.json`에 Next.js가 설정되어 있다면 다시 초기화하지 않고 기존 환경을 확인한다.

### Next.js가 아직 없는 경우

현재 디렉터리가 초기화 가능한 상태라면 저장소 루트에서 실행한다. 저장소 안에 `frontend-lab` 폴더를 또 생성하지 않는다.

```bash
npx create-next-app@16 . --use-npm
```

설치 질문이 나오면 직접 설정을 선택하고 아래 기준을 적용한다.

| 항목           | 선택         |
| -------------- | ------------ |
| TypeScript     | Yes          |
| Linter         | ESLint       |
| React Compiler | No           |
| Tailwind CSS   | Yes          |
| src/ directory | Yes          |
| App Router     | Yes          |
| Import alias   | 기본값 `@/*` |

기존 README나 docs 등의 파일 때문에 CLI가 초기화를 거부하면 삭제하거나 강제로 덮어쓰지 않는다. 저장소 밖의 임시 디렉터리에서 동일한 설정으로 앱을 생성한 뒤 기존 파일과 충돌 여부를 확인하여 필요한 소스 및 설정만 옮긴다. 기존 `.git` 및 작성한 문서는 보존한다. 의존성은 저장소 루트에서 `npm ci`(생성된 lockfile이 일치할 때)로 설치한다.

공식 설치 문서: <https://nextjs.org/docs/app/getting-started/installation>

### 실행 및 검증

```bash
npm run dev
```

<http://localhost:3000>에서 초기 화면을 확인한다. 사용 중인 포트가 다르면 터미널 출력에 표시된 주소로 접근한다.

개발 환경 확인 후 Prettier를 설정한다. TypeScript strict, ESLint 스크립트, npm lockfile을 확인하고 필요하면 `.gitignore`를 보완한다. 비밀정보, `node_modules`, `.next`, 실험용 대용량 결과물은 커밋하지 않는다.

린트, 타입 검사, 프로덕션 빌드와 테스트 현황은 [실행 및 검증 명령](docs/project-commands.md)을 참고한다.

## 5. 학습 문서

- [학습 로드맵](docs/learning-roadmap.md): 실험 영역, 주제, 추천 순서 및 진행 상태
- [실험 가이드](docs/experiment-guide.md): 실험 설계, 측정, 테스트, 기록 및 개발 규칙

개별 실험의 결과는 해당 실험 폴더의 README에 기록한다. 공통 문서에 실험 결과를 반복해서 작성하지 않는다. 변경 이력은 Git을 사용한다.

## 6. 현재 단계

- [x] 저장소 이름 결정 및 GitHub 저장소 생성 (사용자 확인)
- [ ] 초기 기술 환경 확인 및 Next.js 구성
- [ ] 기본 실행, 린트, 타입 검사 및 빌드 검증
- [ ] 실험 목록 메인 화면 구현
- [ ] 첫 번째 실험: 중복 클릭 및 중복 요청 방지

이 문서는 초기 학습 기준이다. 기존 저장소 내용, 설치 여부 및 실제 실행 결과는 아직 확인하지 않았다.
