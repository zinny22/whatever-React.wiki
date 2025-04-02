# 🪝 useState 구현 개요

## 1. 왜 직접 구현했는가
- React의 상태 관리 원리를 학습하기 위해
- createElement 기반 VDOM 시스템에 맞춰 제작

## 2. 기본 구조
- 전역 상태 저장소: `states[]`
- 훅 호출 인덱스: `currentIndex`

## 3. 동작 원리
- 렌더링마다 `useState()`는 순서대로 호출
- 인덱스를 기준으로 상태를 저장/불러오기
- `setState()` → 값 변경 후 `rerender()` 트리거

## 4. 상태 초기화 및 유지
- 컴포넌트가 다시 실행돼도 이전 상태 유지
- `resetIndex()`로 훅 인덱스를 렌더링 전에 초기화

## 5. 코드 예시
```js
const state = { states: [], currentIndex: 0 };

function useState(initialValue) {
  const index = currentIndex++;
  if (states[index] === undefined) {
    states[index] = initialValue;
  }

  const setState = (newValue) => {
    states[index] = newValue;
    rerender(); // 전체 앱 리렌더링
  };

  return [states[index], setState];
}