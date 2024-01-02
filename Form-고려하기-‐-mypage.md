## form 제작 고려

### 1. 닉네임을 입력하면 확인 버튼 활성화 - 입력에 대한 추적 필요 (해결)
- 원 입력과 무조건 달라야 함

### 2. 취소를 누르면 원래의 props 닉네임으로 변동해야함 (해결)

- react hook form reset 활용

### 3. 규정을 위반하면 확인 버튼 클릭 X (해결)
- zod 유효성 검사로 확인

```javascript
console.log(nameSchema.safeParse(watch('nickname')).success);
```

zod 유효성 검사가 다 false로 나옴

😊 해결
zod는 객체를 비교. 따라서

```javascript
 const availableNickname = nameSchema.safeParse({
    nickname: inputText,
  }).success;
```

이렇게 해주어야 함.

### 4. 너무 많은 함수 실행 => debounce 필요
lodahs-es 사용

```javascript

  const inputText = watch('nickname');

  const notSameNickname = inputText !== name;

  const availableNickname = nameSchema.safeParse({
    nickname: inputText,
  }).success;

  const isNickname = notSameNickname && availableNickname;

  console.log(isNickname);
```

이 기능들을 최적화 해야함

inputText가 변경될 때마다 함수가 실행, 나머지 함수들을 묶어야 함.

```javascript
  const checkNickname = (nickname: string) => {
    const notSameNickname = inputText !== name;

    const availableNickname = nameSchema.safeParse({
      nickname: inputText,
    }).success;

    return notSameNickname && availableNickname;
  };
``` 

처음 함수만 실행.
따라서 useEffect 사용 필요

```javascript
  useEffect(() => {
    const checkNickname = () => {
      const notSameNickname = inputText !== name;

      const availableNickname = nameSchema.safeParse({
        nickname: inputText,
      }).success;

      return notSameNickname && availableNickname;
    };

    if (checkNickname()) {
      console.log('available');
    } else {
      console.log('not available');
    }
  }, [inputText, name]);
```

해당 상태를 저장할 useState가 필요.

```javascript
  const inputText = watch('nickname');

  useEffect(() => {
    const checkNickname = () => {
      const notSameNickname = inputText !== name;

      const availableNickname = nameSchema.safeParse({
        nickname: inputText,
      }).success;

      return notSameNickname && availableNickname;
    };

    if (checkNickname()) {
      console.log('available');
      setCheckNickname(true);
    } else {
      console.log('not available');
    }
  }, [inputText, name]);
```

useEffect와 useState를 사용
