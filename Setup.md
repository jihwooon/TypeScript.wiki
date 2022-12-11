## package.json

```sh
yarn init or npm init
```

## `TypeScript init`
타입 스크립트 컴파일러의 설정 파일인 `tsconfig.json` 파일을 생성하려면 `tsc --init`명령어를 입력합니다.

```sh
npx tsc --init
```

## `TypeScript watch`
`tsc -w` ts 코드가 변경될때마다 자동으로 컴파일 한 뒤 js로 실행합니다.

``` sh
tsc {실행 파일} --watch or tsc -w {실행 파일}
```

## `TypeScript node`

``` sh
npm i -D @types/node
```

## `TypeScript @types/node`
Promise 같은 타입을 사용하려면 `@types/node` 패키지를 설치해야 합니다.

``` sh
npm i -D typescript ts-node
```

## `tsc-watch`
`tsc-watch` 컴파일 상태에 반응하는 기능과 매개변수로 TypeScript컴파일을 시작합니다.
```sh
npm i -D tsc-watch
'tsc-watch --onSuccess \'node src/app.js\' '
```