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

### 170502
- quiz의 category를 어떻게 사용할까?  
1. 랜덤으로 문제낼 때, 카테고리에서 하나씩 선정  
: 문제를 String으로 하나씩 반환하기 때문에 이전에 어떤 카테코리에서 선정되었는지 알 수 없음  
2. 반환형  
: 문제를 List로 반환하면 클라에서 보안상의 문제가 우려  
: 클라에서 한 문제씩 서버에 요청해야 함

==> 퀴즈의 카테코리 컬럼은 존재하지만 아직 주요한 용도는 없음  
==> 문제를 한 개씩 랜덤으로 조회하기 때문에 중복 가능성 있음  


### 170523
**로그인 관련**  

1. DB에 접속한 사람의 세션 id 저장 여부를 확인한다.
2. 없다면  
2-1. 세션 생성 후, Player객체 생성
2-2. DB에 insert
3. 있다면  
3-1. Player객체에 저장된 정보 getAttribute  
4. User와 Player  
4-1. Player  
유저가 웹소켓에 연결 했을 때 게임플레이를 위해 생성(대기실에서부터 생성되어있음)  
id, sessionID, isMaster, isGuest, isExaminer, isReady, score에 대한 정보가 들어감  
isGuest가 true이면 DB update  
4-2. User  
유저가 로그인을 성공하여 세션을 서버에 저장할 때 필요한 객체  
사용자의 ID(fb, google 일 때는 거기서 생성된 ID / 게스트는 100부터), nick, level, totalexp, curexp  
사용방법 ex) session.setAttribute("user", new User(...));  

- json형식의 [websocket-protocol](https://github.com/firepunch/sket.io/blob/master/docs/websocket-protocol.md) 업데이트
- 세션 만료 시간 : 따로 명시하지는 않고, 창을 닫거나 로그아웃할 때 세션을 삭제함  
- 세션 종료 전 DB에서도 삭제할 수 있는 방법은? : 웹 소켓이 끊길 때, onclose 실행 
- 대기실에 있을 때의 웹 소켓 : 연결 되어있지만 방 안에 있을 때 새로고침하면 나갈 수 있게 설정  
- 레벨 경험치 : 등비수열을 사용한 계산식을 이용하여 각 레벨마다의 필요한 총 경험치를 클라에 같이 보내준다.  


### 170525~29  
- 세션
  - redirect 
    - 클라이언트가 새로 페이지를 요청한 것처럼 페이지를 이동한다. resp,req가 유지되지 않는다. `forward(req,resp)`를 사용하여 해결 할 수 있는 것으로 안다.
  - fb, google oauth 로그인  
    - 기존에 페이지는 새로고침을 해도 세션이 바뀌지 않지만 이것은 세션이 매번 바귄다. Oauth 인증 방식을 이용해 로그인을 할 때 fb, google에서 보안문제와 관련하여 매번 세션을 재생성하기 때문이다. `SessionList`로 방문의 여부를 확인했었는데 이 방법을 사용하지 못한다. 이 문제에 대해 골머리를 썩고 있었는데 다른 친구와의 얘기를 통하여 문제점을 찾아냈다.

- 문제점
  1. 원페이지  
      - 세션은 일정 시간동안 같은 사용자(브라우저)로 부터 들어오는 일련의 요구를 하나의 상태로 유지하기 위해서 사용한다. 하지만 현재 개발중인 웹은 원(one)페이지다. 즉, 페이지를 이동할 일이 없다. (Oauth인증 로그인 한 세션이 전달되지 않는 문제도 있었음)  
      => 근본적으로 세션이 필요없다는 판단을 했다.  
 
- 결론  
HttpSession대신 websocket session으로 해결