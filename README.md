# 테스트 대시보드

간단한 리액트 기반 테스트 화면입니다. 테스터 이름과 시나리오를 입력하고 버튼을 클릭하면 가상의 로그가 생성되어 최근 결과와 체크리스트를 한 눈에 확인할 수 있습니다.

## 주요 기능

- 테스트 실행 카드: 테스터 이름과 메모 입력, 프리셋으로 빠르게 시나리오 전환
- 실시간 결과 카드: 성공률, 최근 상태, 통계 위젯
- 최근 로그: 가장 최근 실행 내역을 목록으로 정리
- 체크리스트: 배포 전에 확인해야 하는 항목 요약

## 로컬 실행

```bash
npm install
npm run dev
```

`npm run dev` 실행 후 표시되는 로컬 주소로 접속하여 UI를 확인합니다.

## 프로덕션 빌드

```bash
npm run build
npm run preview
```

`build` 명령으로 정적 산출물이 `dist/`에 생성되고, `preview`로 배포 전에 빌드 결과를 확인할 수 있습니다.

## Vercel 배포 가이드

1. Git 리포지토리를 생성하고 이 프로젝트를 푸시합니다.
2. [vercel.com](https://vercel.com)에 접속해 새 프로젝트를 만들고 해당 리포지토리를 연결합니다.
3. Framework는 `Vite`를 선택하고 다음 값을 확인합니다.
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install` (기본값)
4. 첫 배포 후 생성되는 Preview URL로 결과를 확인합니다. 필요하다면 Custom Domain을 연결합니다.

> 배포 후에도 언제든지 `npm run dev`로 로컬에서 화면을 수정/확인한 뒤 푸시하면 Vercel이 자동으로 새 빌드를 생성합니다.

