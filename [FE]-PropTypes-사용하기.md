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

### isRequired

`.isRequired`를 types뒤에 붙여주면 필수 prop으로 인식하고, 값이 없거나 잘못되었을 경우 콘솔 창에서 오류를 확인할 수 있다.

```js
Greeting.propTypes = {
  name: PropTypes.string.isRequired
};
```

## 복잡한 배열이나 객체

`string`이나 `number`같은 원시자료형의 경우 PropTypes를 위 기본 사용법처럼 그대로 써도 문제가 없다. 하지만 `array`나 `object`의 경우, 같은 방식으로 사용한다면 [eslint에서 경고가 나타난다.](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/forbid-prop-types.md) prop을 좀 더 명시적으로 나타내라는 의미같다. 

`array`는 `arrayOf`로, `object`는 `shape`나 `objectOf`로 대체할 수 있다.

```js
import PropTypes from 'prop-types';

const Greeting = ({ data }) => {
  return (
    {data.map(({ name, age }) => {
      <span key={name}>Hello, My name is {name}, I'm {age} years old.<span/>
    }};
  );
}

Greeting.propTypes = {
   data: PropTypes.arrayOf(
    PropTypes.shape({
      name: PropTypes.string.isRequired,
      age: PropTypes.number.isRequired
    }),
  ).isRequired
};
```

## defaultProps

ES6에 기본 매개변수가 이미 있지만, PropTypes에서도 이를 사용할 수 있다. 후자가 **React에서 기본 매개변수에 대해 타입 체킹을 해주므로** 더 바람직한 방법이라고 한다([링크](https://stackoverflow.com/questions/41488537/react-defaultprops-vs-es6-default-params-when-destructuring-performances-issu)). 그리고 `isRequired`를 사용하지 않았을 때, `defaultProps`가 설정돼있지 않다면 eslint에서 경고가 나타난다.


```js
import PropTypes from 'prop-types';

const Greeting = ({ name }) => {
  return (
    <h1>Hello, {name}</h1>
  );
}

// 여기까지의 코드에서는 기본값이 설정돼있지 않다고 eslint가 경고를 나타낸다. 
Greeting.propTypes = {
  name: PropTypes.string
};

// defaultProps로 기본값을 설정해줄 수 있다.
Greeting.defaultProps = {
  name: "Octocat"
};
```
