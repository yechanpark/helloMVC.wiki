# 프로젝트 구조
- src/controller/ <br>
DoLogin.java <br>
DoRegister.java <br>
Home.java <br>

- src/model/ <br>
Customer.java


- src/service/ <br>
CustomerService.java <br>

- WebContent/ <br>
index.jsp <br>

- WebContent/view/<br>
error.jsp <br>
loginFail.jsp <br>
loginFailNotMatch.jsp <br>
loginForm.jsp <br>
loginSuccess.jsp <br>
registerFail.jsp <br>
registerForm.jsp <br>
registerSuccess.jsp <br>


# 프로젝트 설명
MVC 패턴으로 만든 간단한 회원가입/로그인 프로젝트.
가장 먼저 index.jsp가 보이고, 여기에서 로그인 페이지(loginForm.jsp)와 회원가입 페이지(registerForm.jsp)로 이동할 수 있다.
이때, Home.java에서 어떠한 action 값이냐에 따라 분기를 한다.

registerForm.jsp에서 양식을 적고 가입을 하면 DoRegister.java에서 Customer객체를 생성 후 CustomerService 객체의 해쉬맵에 저장을 한다.(메모리 상에 저장)
이때, 이미 있는 아이디라면 Customer 객체가 생성되지 않아 registerFail.jsp로 forwarding을 한다.
가입이 성공적으로 끝났다면, DoRegister는 registerSuccess.jsp로 forwarding 시킨다.
CustomerService 객체는 Singleton 패턴으로 프로젝트에 하나만 생성되도록 제어한다.

loginForm.jsp에서 양식을 적고 로그인을 시도하면 DoLogin.java에서 CustomerService 객체의 인스턴스를 얻어 파라미터로 받은 id값으로 있는 아이디인지, 비밀번호가 맞는지 확인을 한다.
이때, 아이디가 없는 경우(loginFail.jsp)와 아이디는 있지만 비밀번호가 매치되지 않는 경우의 페이지(loginFailNotMatch.jsp)를 구분하여 보여준다.
아이디가 있고, 해당 아이디의 비밀번호가 매치된다면 loginSuccess.jsp로 forwarding한다.

jsp의 로그인/레지스터 form은 utf-8이기 때문에, DoLogin.java와 DoRegister.java의 캐릭터 인코딩은 "utf-8"로 해줘야 한글 입력 시 깨짐이 없다.

2016-09-28 08:52