


## [벨로퍼트 1장. 리액트 입문] 01. 리액트는 어쩌다 만들어졌을까? ~  06. 조건부 렌더링 



          
### **리액트** 
- 사용자 인터페이스를 만들기 위한 Javascript 라이브러리

- [Documentation](https://ko.reactjs.org/docs/hello-world.html) 이 가장 중요
- [react 동향](https://d2.naver.com/helloworld/7226235)
- ESLint Prettier 설정 - [https://velog.io/@recordboy/ESLint-Prettier-적용하기](https://velog.io/@recordboy/ESLint-Prettier-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)

---
0️⃣  **리액트의 탄생 배경**

- 이벤트, 상태값의 변화 등 DOM 조작이 많아지는 경우가 빈번해짐

    ![스크린샷 2021-09-14 오전 2 56 00](https://user-images.githubusercontent.com/52408635/133479863-2b1ae954-32b5-4822-8d06-efac7f576f59.png)

- **리액트** 등장

    ![스크린샷 2021-09-14 오전 3 43 41](https://user-images.githubusercontent.com/52408635/133479938-b666f711-f34e-458f-9ff2-135320e7f369.png)

    **Virtual Dom** 사용 - 메모리에 가상으로 존재하는 Dom

    실제 Browser Dom 에서 업데이트가 필요한 부분만 업데이트를 하기 때문에 성능상의 이점이 존재한다. 업데이트가 필요한 부분이 변형되는 것이 아니라 새로운 요소로 갈아 끼워진다.

    ![스크린샷 2021-09-14 오전 2 58 49](https://user-images.githubusercontent.com/52408635/133480041-96718727-a25d-4aba-b3ea-bd5d541ddc01.png)

    - 더욱 자세한 설명?
        - 빈번한 DOM 조작은 비싸고 성능이 무겁다.
        - Virtual DOM은 실제 DOM의 가상 표현이다.
        - React는 Virtual DOM을 사용하여 성능을 향상시킨다.
        - 상태 변경이 발생하면 Virtual DOM이 업데이트되고, 이전 Virtual DOM과 새로운 Virtal DOM이 비교된다.이것을 “diffing”이라고 한다.
        - 그런 다음 Virtual DOM은 배치 업데이트를 실제 DOM으로 보내 UI를 업데이트한다.
        - React는 효율적인 diff 알고리즘을 사용하여 가상 DOM 버전을 비교한다.
        - 그런 다음 배치된 업데이트가 UI를 다시 그리거나 다시 렌더링 하기 위해 실제 DOM으로 전송한다.

    **Component based** 

    - 코드(로직) 재사용성의 이점. ← 아래 component 설명 참조.

    리액트는 한마디로, **f(data) = View**

---
1️⃣  **JSX**

 자바스크립트를 확장한 문법([JSX로 작성 가능한 코드는 모두 순수 Javascript로도 쓸 수 있다](https://ko.reactjs.org/docs/react-without-jsx.html)) 

```jsx
const element = <h1>Hello, world!</h1>; // JSX
React.createElement('div', null, 'Hello, world'); // Javascript
```

- React 의 Element를 생성한다.
- JSX 중괄호 내부 유효한 모든 Javascript 표현식 삽입 가능
- JSX는 HTML보다는 JavaScript에 가깝기 때문에, React DOM은 HTML 어트리뷰트 이름 대신 camelCase 프로퍼티 명명 규칙을 사용 (ex. class는 className, tabindex는 tabIndex)
- 태그는 꼭 닫아주어야 한다.
    - [Fragment](https://ko.reactjs.org/docs/fragments.html) : 단순히 하나로 감싸야 할 때, <> </> 로 사용한다.
- Babel - 자바스크립트 문법을 확장해주는 도구로 최신 문법을 자바스크립트로 변환해준다.
- [JSX 깊게 이해하기](https://ko.reactjs.org/docs/jsx-in-depth.html)

---
2️⃣  **Element**

React 앱의 가장 작은 단위이자 화면에 표시되는 내용 (type과 props를 가지는 객체)

```jsx
const element = <div className="greeting">Hello, world</div>;

const element2 = React.createElement(
	'div',
	{ className: 'greeting' },
	'Hello World!'
)
```

```jsx
{
	type: 'div'
	props: {
		className: 'greeting',
		children: 'Helo World!'
	}
}
```

- 브라우저 DOM 엘리먼트와 달리 React 엘리먼트는 일반 객체(plain object)
- 엘리먼트는 컴포넌트의 “구성 요소”
- 엘리먼트를 생성한 이후에는 해당 엘리먼트의 자식이나 속성을 변경할 수 없음 (immutable)
- 엘리먼트는 영화에서 하나의 프레임과 같이 특정 시점의 UI를 보여줌
- React DOM은 해당 엘리먼트와 그 자식 엘리먼트를 이전의 엘리먼트와 비교하고 DOM을 원하는 상태로 만드는데 필요한 경우에만 DOM을 업데이트
- ![화면-기록-2021-09-14-오전-3 32 30](https://user-images.githubusercontent.com/52408635/133480364-7fe05468-4830-45c2-a1cd-4dde8c10a847.gif)

---
3️⃣  **Component**

- `Props` 를 전달 받아 `React Element`를 반환하는 function 혹은 class

    f(props) ⇒ reactElement

- 재사용성을 높여주고, 기능별 단위를 만들 수 있게 해준다.
- 리액트는 컴포넌트를 통해 UI를 재사용 가능한 개별적인 여러 조각으로 나눈다.
- 컴포넌트의 이름은 항상 대문자로 시작해야 한다.
- 자바스크립트의 함수와 그 개념이 비슷

**함수 컴포넌트**

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

const Welcome = ({name = 'eunjoo'}) => {
	const element = <h1>Hello, {name}</h1>
	return element;
}
```

**클래스 컴포넌트** 

```jsx
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

```jsx
<Welcome name='eunjoo'>

// <h1>Hello, eunjoo</h1>
```

![스크린샷 2021-09-14 오전 3 43 10](https://user-images.githubusercontent.com/52408635/133482264-c156006c-635c-4f4b-b63b-cd4f69573234.png)
![스크린샷 2021-09-14 오전 3 44 10](https://user-images.githubusercontent.com/52408635/133482294-351b3ff4-474b-44ab-b4f0-a04cbadba96d.png)

- **Element와 Component 차이 ?**
    - [https://sambalim.tistory.com/117](https://sambalim.tistory.com/117)
    - ![스크린샷 2021-09-14 오전 3 45 33](https://user-images.githubusercontent.com/52408635/133482344-81cd5419-b5db-42af-bcc8-863295e8251e.png)      
    - Element는 컴포넌트로부터 반환된 React 애플리케이션을 구성하는 블록이다. 
    - Component는 이러한 Element를 반환할 수 있는 재사용 가능한 코드 조각이다. 
---
4️⃣  **Props**

- Properties - user defined Component에 전달되는 jsx attribute
- 객체 형태로 컴포넌트에 전달된다. - single object, read-only
    - 태그 내부의 값은 props.children
- props 내부 값 조회 시, 비구조화 할당 (구조 분해)
    - 컴포넌트의 파라미터에서 {}안에 받는 내용을 미리 표기한다.

    ```jsx
    function Hello({name, age}) { 
      return <div>{name}</div>
    }
    ```

    ```jsx
    import React from 'react';

    function Hello(props) {
      return <div>안녕하세요 {props.name}</div>
    }

    export default Hello;
    ```
---
5️⃣  **조건부 렌더링**

- 렌더란? render
    - containerDOM(실제 그려질 DOM) 에 reactElement를 그린다.
    - html 요소(element) 또는 react 요소등이 눈에 보이도록 그려지는 것

- 조건부 렌더링 : 특정 조건에 따라 다른 결과물을 렌더링 하는 것을 의미
    - if 나 조건부 연산자 와 같은 JavaScript 연산자를 사용해 현재 상태에 맞게 UI를 업데이트
    - if 문 사용

        ```jsx
        function Greeting(props) {
          const isLoggedIn = props.isLoggedIn;
          if (isLoggedIn) {
            return <UserGreeting />;
          }
          return <GuestGreeting />;
        }

        ReactDOM.render(
          // Try changing to isLoggedIn={true}:
          <Greeting isLoggedIn={false} />,
          document.getElementById('root')
        );
        ```

    - 삼항연산자 사용

        ```jsx
         <div style={{ color }}>
              { isSpecial ? <b>*</b> : null }
              안녕하세요 {name}
         </div>
        ```

    - && 연산자 사용

        ```jsx
        <div>
          <h1>Hello!</h1>
          {unreadMessages.length > 0 &&
            <h2>
              You have {unreadMessages.length} unread messages.
            </h2>
        	}
        </div>
        ```

        ```jsx
        <div>
          { count && <h1>Messages: {count}</h1>}
        </div>
        ```

**Q 함수형 컴포넌트 vs 클래스형 컴포넌트**

- [링크](https://devowen.com/298) 참조
- 현재는 공식 문서에서 함수형 컴포넌트와 훅을 함께 사용할 것을 권장
- 함수형 컴포넌트는 클래스형 컴포넌트보다 선언하기가 좀 더 편하고, 메모리 자원을 덜 사용한다는 장점

**Q Component, Container 등으로 파일을 나누는 것이 일반적인지?**
- 보편적인 분리 방법. 이외에도 다양한 파일 구조화 방법이 존재. 
- 리액트 공식 문서 [링크](https://ko.reactjs.org/docs/faq-structure.html) 참조 
- [Atomic Design](https://velog.io/@thsoon/%EC%93%B8%EB%95%8C%EC%97%86%EC%9D%B4-%EA%B3%A0%ED%80%84%EC%9D%B8-%ED%88%AC%EB%91%90%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EB%A7%8C%EB%93%A4%EA%B8%B0-FE-2.-%EB%B7%B0-%EC%84%A4%EA%B3%84)