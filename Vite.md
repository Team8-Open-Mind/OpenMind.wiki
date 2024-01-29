# Vite 사용 이유
# 1. vite 실행방법

```json
// package.json
"scripts": {
    "dev": "vite",
    "dev:host": "vite --host",
    "build": "vite build",
    "lint": "eslint . --ext js,jsx --report-unused-disable-directives --max-warnings 0",
    "preview": "vite preview",
    "prepare": "husky install",
    "prettier-lint": "prettier \"./src/**/*.{js,jsx}\" --write && eslint --fix \"./src/**/*.{js,jsx}\" "
  },
```

```bash
# vite development 개발 환경은 이거 사용하면 됨.
npm run dev

# vite dev host
npm run dev:host

# vite build
npm run build

# prettier eslint 포메팅 린팅(커스텀 쉘 스크립트임)
npm run prettier-lint
```

# 2. vite 사용하는 이유
## 빠른 개발 환경과 유연한 프로덕션 환경의 조합
Vite는 개발 환경과 프로덕션 환경에서 다른 방식으로 번들링을 처리한다.

개발 환경에서는 Vite가 ES Modules(ESM)를 이용하여 번들링 없이 빠른 모듈 재로딩(HMR, hot module replacement)을 제공한다. 서버가 클라이언트에게 필요한 모듈만 전송하고, 브라우저가 이 모듈들을 병렬로 로딩하게 함으로써 가능하다.

프로덕션 환경에서는 ESBuild를 빠른 변환과 미니파이케이션(Minification)을 위해 사용되고, 최종적으로 Rollup을 사용하여 번들링을 수행한다. Rollup은 트리 쉐이킹(tree shaking을 지원하며, 작은 번들(codesplitting)을 생성하고, 효율적인 코드 분할을 가능하게 한다. 이는 최종적으로 더 빠른 로딩 시간과 더 나은 성능을 제공한다.

## 레퍼런스
1. [(번역) ‘Create React App 권장을 Vite로 대체’ PR 대한 Dan Abramov의 답변](https://junghan92.medium.com/%EB%B2%88%EC%97%AD-create-react-app-%EA%B6%8C%EC%9E%A5%EC%9D%84-vite%EB%A1%9C-%EB%8C%80%EC%B2%B4-pr-%EB%8C%80%ED%95%9C-dan-abramov%EC%9D%98-%EB%8B%B5%EB%B3%80-3050b5678ac8)
2. 공식 문서(한글화 100%) - [https://ko.vitejs.dev/guide/why.html](https://ko.vitejs.dev/guide/why.html)
3. https://github.com/vitejs/vite/discussions/7622
4. https://velog.io/@minboykim/Vite-%EC%99%9C-%EC%93%B0%EB%8A%94%EA%B1%B0%EC%A7%80
5. https://esbuild.github.io/
6. https://rollupjs.org/
7. https://bepyan.github.io/blog/2023/bundlers
8. 관련 영상
    1. [https://youtu.be/j541SGnGcew?si=PkdvGM3VcQt6WlfB](https://youtu.be/j541SGnGcew?si=PkdvGM3VcQt6WlfB)(배포와 번들러의 기초 + vite에 대해서 - 시나브로 자바스크립트)
    2. [https://www.youtube.com/watch?v=UdTD_NAWxyE&list=PLqbk_vAq_YQZO6Pqf39dnd-AwC2dcFH3q&index=5](https://www.youtube.com/watch?v=UdTD_NAWxyE&list=PLqbk_vAq_YQZO6Pqf39dnd-AwC2dcFH3q&index=5)(위 영상 이어지는 내용 : vite 조금 더 뜯어보기 - 시나브로 자바스크립트)
    3. [https://youtu.be/iX3Nu1FcZKA?si=rKg0rX03LDyr_HFG](https://youtu.be/iX3Nu1FcZKA?si=rKg0rX03LDyr_HFG) - vite를 간단하게 설명(5분) - 코딩애플
