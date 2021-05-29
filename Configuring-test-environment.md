# Setting up your Test Environment with [Jest](https://jestjs.io/) and [React Testing Library](https://testing-library.com/docs/react-testing-library/intro)

1. ### Things to install:
   ```bash
   npm i -D jest @testing-library/react @types/jest babel-jest react-test-renderer ts-jest jest-transform-stub
   ```
2. ### Configure jest
   ```js
   // jest.config.js

   module.exports = {
     clearMocks: true,
     coverageDirectory: 'coverage',
     preset: 'ts-jest',
     testEnvironment: 'jsdom',
     globals: {
       window: {},
     },
     moduleDirectories: [
       'node_modules',
       '<rootDir>/src',
     ],
     testPathIgnorePatterns: [
       '<rootDir>/public',
     ],
     moduleNameMapper: {
       '\\.(jpg|jpeg|png|gif|eot|otf|webp|svg|ttf|woff|woff2|mp4|webm|wav|mp3|m4a|aac|oga)$': 'jest-transform-stub',
     },
   };
   ```
3. ### Enable jest in your **.eslintrc.js**
   ```diff
   env: {
     browser: true,
     es2021: true,
   + jest: true,
   },
   ```
4. ### Finally Add your test command in **package.json**
   ```diff
   "scripts": {
     "build": "cross-env TS_NODE_PROJECT=\"webpack-tsconfig.json\" webpack --mode production",
     "start:dev": "cross-env TS_NODE_PROJECT=\"webpack-tsconfig.json\" webpack serve --hot --progress --mode development",
   + "test": "jest --verbose --colors"
   },
   ```