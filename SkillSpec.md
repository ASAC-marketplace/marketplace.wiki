# FRONT

- Nextjs
- UI 라이브러리 shadcn/ui
    - https://ui.shadcn.com/
    - 웹 접근성 자체 제공
    - 기본 스타일 제공 및 스타일 커스텀 가능
- react-hook-form + zod
- 전역상태관리 zustand
    - https://github.com/pmndrs/zustand
    - 작은 번들 사이즈 더 적은 보일러 플레이드 코드
- 데이터페칭
    - fetch
    - (서버상태관리 react query
    https://tanstack.com/query/v3/ → 보류)
- 컴포넌트관리 툴 storybook
    - https://storybook.js.org/
    - 각각의 컴포넌트 렌더링 가능  → 만든 컴포넌트만!
- 배포 vercel
    - 원버튼 배포
- 목데이터 msw
    - https://mswjs.io/
    - next 14버전 app router 지원 확인 필요
    - 실제 네트워크 환경과 비슷한 환경에서 api mock test 가능 → 보류

# SERVER

- 기술
    - 프레임워크 : springboot
    - DB : PostgreSQL
    - security : oauth, jwt
    - sql : queryDSL
    - JPA : spring data jpa, hibernate, lombok...