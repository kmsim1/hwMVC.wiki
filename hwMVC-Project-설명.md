= hwMVC 프로젝트 설명

MVC 디자인 패턴으로 설계한 로그인/회원가입 기능을 가지고 있는 프로젝트이다.

Model 
 로그인과 회원가입 서비스를 이용하는 객체인 Customer클래스를 가지고있는 Customer.java를 lombok을 이용하여 구현하였고

View
 사용자에게 보여주는 page들을 jsp Expression Language를 이용하여 작성하였다.

 로그인 성공/실패 시 보여주는 page : loginSuccess.jsp / loginFail.jsp
 회원가입 성공 시 보여주는 page : registerSuccess.jsp
 로그인/회원가입 page : loginform.jsp / registerForm.jsp
 에러 및 회원가입 실패 시 로딩되는 page : error.jsp

Controller
 view에서 어떠한 이벤트를 발생시켰을 때 내부적인 연산 등이 있다. 즉 view에 출력하기 위해 사용됨.

 사용자가 로그인/회원가입 요청 시 호출 : DoLogin.java / DoRegister.java
 Form데이터의 action값의 따라서 알맞는 page를 보여주는 파일 : Home.java

Service
 Controller가 제공받는 Service를 위한 코드 : CustomerService.java
 



 