```javascript

// react-hook-form

register : useRegisterForm<TfieldValues>

```

다음과 같이 register에는 useRegisterForm<T> 형식으로 타입이 들어간다.
그러나 컴포넌트 분리를 하려고 하면

useRegisterForm<T>에 T에 받아오는 데이터 Type을 넣어야 하지만
Type이 동적으로 배정될 수 없기 때문에 타입 에러가 발생한다.

Object Type을 동적으로 받아올 수 있는 방법이 있는가?