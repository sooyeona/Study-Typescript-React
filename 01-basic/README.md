# 01-basic 실습 기록

## 리액트 실행 흐름 정리

1. **`npm run dev`**: Vite 개발 서버가 가동
2. **`index.html` 로드**: 브라우저가 가장 먼저 읽는 파일. `#root`라는 빈 통이 있음.
3. **`main.tsx` 연결**: HTML에서 호출하는 파일.
- `ReactDOM.createRoot`가 `#root`를 찾아가 렌더링 준비를 함.

4. **`App.tsx` 렌더링**: 실제 화면에 그려질 최상위 컴포넌트. 
- `main.tsx`가 `App` 컴포넌트를 가져와서 `index.html`의 `#root` 요소에 주입

> **결론:** HTML의 `#root` 안에 리액트가 만든 `App` 컴포넌트가 갈아 끼워지면서 화면이 나타남
