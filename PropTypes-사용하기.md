# PropTypes 사용하기

- [React 공식 문서](https://ko.reactjs.org/docs/typechecking-with-proptypes.html)

## 기본 사용법

```js
import PropTypes from 'prop-types';

const Greeting = ({ name }) => {
  return (
    <h1>Hello, {name}</h1>
  );
}

Greeting.propTypes = {
  name: PropTypes.string
};
```

## 복잡한 배열이나 객체

`string`이나 `number`같은 원시자료형의 경우 PropTypes를 위 기본 사용법처럼 그대로 써도 문제가 없다. 하지만 `array`나 `object`의 경우, 같은 방식으로 사용한다면 [eslint에서 경고가 나타난다.](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/forbid-prop-types.md) prop을 좀 더 명시적으로 나타내라는 의미같다. `array`는 `arrayOf`로, `object`는 `shape`나 `objectOf`로 대체할 수 있다.

```js
import PropTypes from 'prop-types';

const Greeting = ({  }) => {
  return (
    <h1>Hello, {name}</h1>
  );
}

Greeting.propTypes = {
  name: PropTypes.string
};
```
