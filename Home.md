Welcome to the hw1-helloMVC wiki!

*registerForm.jsp

registerForm 파일은 제공된 영상과 같이 아이디, 패스워드, 이름, 성별, 이메일을 입력할 수 있도록 만들었고 register버튼을 누르면 DoRegister.java가 수행되도록 만들었습니다.

*DoRegister.java

doPost 매서드를 사용하여 registerForm 파일에서 입력된 정보를 받아서 new를 사용하여 만든 Customer 빈 객체에 입력을 하고 Customer에 저장된 정보를 map에 저장하기 위해 CustomerService 파일에 있는 addCustomer를 이용하여 map에 저장시키는 DoRegister 자바파일을 만들었고 registerSuccess.jsp파일로 넘어가도록 만들었습니다.

*registerSuccess.jsp

registerForm.jsp에서 입력된 정보가 나타나게 만들었습니다.