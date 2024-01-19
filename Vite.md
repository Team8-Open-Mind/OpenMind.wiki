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

# prettier eslint 포메팅 린팅
npm run prettier-lint
```

# 2. vite 사용하는 이유

1. 공식 문서(한글화 100%) - https://ko.vitejs.dev/guide/why.html
2. 관련 영상
    1.  https://youtu.be/j541SGnGcew?si=PkdvGM3VcQt6WlfB(배포와 번들러의 기초 + vite에 대해서 - 시나브로 자바스크립트)
    2. https://www.youtube.com/watch?v=UdTD_NAWxyE&list=PLqbk_vAq_YQZO6Pqf39dnd-AwC2dcFH3q&index=5(위 영상 이어지는 내용 : vite 조금 더 뜯어보기 - 시나브로 자바스크립트)
    3. https://youtu.be/iX3Nu1FcZKA?si=rKg0rX03LDyr_HFG - vite를 간단하게 설명(5분) - 코딩애플