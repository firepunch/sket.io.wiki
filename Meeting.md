해야 할 일, 하고있는 일, 끝마친 일은 일정관리표.xlsx를 참고  

### 170418화
- React와 JSP  
: React는 v8엔진에서 작동하기 때문에 서버언어로 Node.js를 쓴다. 하지만 이번 프로젝트는 JSP를 공부하는 목적도 있으므로 서버언어를 JSP로 정했다. 

### 170420목
- React와 JSP  
: 연동은 Nashorn(나스호른)을 사용하기로 했다.
  - [Nashorn: 욱's노트](http://opennote46.tistory.com/210)
  - [Use Nashorn Engine To Do Server-Side Rendering with React](https://medium.com/@jimmy_shen/use-nashorn-engine-to-do-server-side-rendering-with-react-eba835e33d77)

### 170421금
- FB로그인 시 토큰  
: 페북의 토큰이 주기적으로 바뀐다. 그래서 토큰을 이용해 페북의 정보를 불러오려면 DB에 저장된 토큰을 주기적으로 변경할 필요가 있다. 하지만 이번 프로젝트에서 토큰은 유저 구분 목적으로만 사용된다. 또한, 사용자 ID가 생성되기 때문에 괜찮을 것이라 판단된다.
- 문제 파싱  
: 처음 로직은 웹 파싱 -> txt파일로 변환 -> DB 삽입이었다. 하지만 이 중 웹 파싱, txt로 변환하는 과정이 무의미하다고 판단했다. 왜냐하면 웹에서 제공해주는 파일을 다운받아 개발자가 바로 DB에 삽입할 수 있기 때문이다. 이 때, 같은 사이트의 단어 파일을 다운받아야 형식이 똑같기 때문에 삽입 시 편리할 것으로 생각한다. 개발자가 문제를 생성하기 위해 수행해야 할 로직은 다음과 같다.  
웹에서 단어파일을 다운로드 -> DB 삽입
  - [csv to sql](https://sqlizer.io/#/upload) : 다운로드한 파일이 csv일 때 쿼리 생성시 편리하게 쓰인다.

### 170425, 170427
- 장호, 승우, 미림 면접 준비로 바빴음 죄송!

### 170428
- react 연동
: JSP에서 react를 연동시켜야 한다. 이것을 제일 먼저 해야할 것 같다.
- text 파일 파싱
: 인터넷에서 text 파일을 파싱하여 DB에 삽입
- redux 공부
: 프로젝트 redux 적용하여 액션 선언