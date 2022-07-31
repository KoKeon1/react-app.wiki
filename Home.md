- 2022-07-31
# 리액트에서 컴포넌트의 의미 = 사용자 정의 Tag
'''javascript
<header><h1><a href='/'>Web112221</a></h1></header>
'''
위와 같은 코드가 아래의 컴포넌트로 정의가 가능한 점이 React의 강점 중 하나
'''javascript
function Header(){
  return <header>
           <h1><a href='/'>Web112221</a></h1>
         </header>
}
'''