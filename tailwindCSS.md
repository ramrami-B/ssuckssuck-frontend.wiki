# ⚒️ 설치
### 1. 터미널에 명령어 입력 (설치)

`npm install -D tailwindcss`

`npx tailwindcss init`

### 2. config.js 작성
우리 프로젝트에는 다음과 같이 작성했다.

```
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src/**/*.{html,js,jsx}"],
  theme: {
    extend: {},
    colors: {
       // colors
    },
    fontFamily: {
       // font family
    },
  },
  plugins: [],
};
```

### 3. css 파일에 tailwind directives 추가
```
@tailwind base;
@tailwind components;
@tailwind utilities;
```
+tailwind 지시문이 있는 css 파일을 index.js(프로젝트 시작 javascript 파일)에 import 하기

---
원래 tailwindcss는 여기까지만 해도 설정이 완료 되지만, 웹팩에서 사용할 경우 추가적인 세팅이 필요하다.

### 4. webpack & loader 설치 
(이미 있는 것은 설치 및 config 할 필요 없음, 우리 프로젝트의 경우 프로젝트 세팅을 할 때 css loader, style loader는 했는데 postcss가 없어서 tailwind가 먹히지 않았다.
`npm i -D webpack webpack-cli webpack-dev-server style-loader css-loader postcss postcss-loader postcss-preset-env`

### 5. root/webpack.config.js의 module > rules css 부분에 use 추가하기

```
{
   test: /\.css$/,
   use: ["style-loader", "css-loader", "postcss-loader"],
},
```

###  6. root/postcss.config.js 생성 후 아래 구문 추가
```
const tailwindcss = require("tailwindcss");
module.exports = {
  plugins: ["postcss-preset-env", tailwindcss],
};
```

설치 및 세팅 끝!

# tailwind directives의 의미
https://tailwindcss.com/docs/functions-and-directives#tailwind

## 🎨 References

[🔗tailwind 공식 문서](https://tailwindcss.com/docs/installation)

[🔗webpack 환경에서 tailwind 설정하기](https://gist.github.com/bradtraversy/1c93938c1fe4f10d1e5b0532ae22e16a)

# 특징 및 장단점
