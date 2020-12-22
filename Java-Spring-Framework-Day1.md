# Spring Framework


- 스프링 프레임워크의 특징
 . IoC (Inversion of Control) : 
개발자가 직접 객체 생성하지 않고 컨테이너에서 관리한다. 개발자는 컨테이너에 담겨있는 객체를 불러와서 사용한다.
  * DI (Dependency Injection) : 객체 불러오기


Handling class <-> Service class <-> dto class <-> db  / dao class

dto : data transfer object
dao : data access object


class(bean)을 생성하여 사용한다.
xml 파일 생성 후 빈 등록 등 관련된 구조 입력


- Handling class 에서 xml 인식시키기
GenericXmlApplicationContext ctx = new GenericXmlApplicationContext("x.xml");
xml 파일이 패키지로 이루어져 있으면 "/"로 구분하여 입력. --> com/config/x.xml


- 생성된 빈 얻기
// xml 파일에 입력된 빈의 id로 클래스를 불러온다. getBean 
UserService service = ctx.getBean("service", UserService.class);
System.out.println(service.getService());


- Injection 
 . constructor
  xml 파일 내에 빈 등록 시 명령어 입력
   <constructor-arg name="dao" ref="userDAO"></constructor-arg>    // bean 객체를 참조해서 넣을 때
   <constructor-arg name="name" value="김은별"></constructor-arg>  // 변수(property)에 값을 직접 넣을 때

 . setter method
  xml 파일 내에 빈 등록 시 명령어 입력
   // setDao() 를 호출하여 입력하는 것과 의미상 동일
   <property name="dao" ref="userDAO"></property>

 . annotation
  1. @Required 
   : 객체에 데이터를 반드시 주입시키도록 명시하여 강제화. 필수로 user.xml에서 활성화 지정한다. <context:annotation-config />
     method 위에 사용함.

  2. @Autowired
   : 데이터를 자동으로 주입, 활성화 필요 : 변수(프라퍼티);가장 일반적, set메서드, 생성자
     Autowired를 쓰면 'xml에 등록된 bean' 중 이름이 같은걸 찾는다.
     변수에 하면 getter, setter 메서드 불필요. 코드가 간결해짐
     ex) @Autowired
	 UserDAO dao;

     @Autowired(required = false) : @Required 기능 제거 효과. 강제적으로 무조건 넣는게 아닌, 있으면 넣고 없으면 안넣는 옵션으로 변경. 별로 안씀

  3. @Qualifier
   : 동일한 타입이 xml에 여러개 존재하는 경우, 명시적으로 injection될 값의 id를 지정한다.
     ex) @Qualifier(value="userDAO")  // 동일한 클래스를 가지는 bean이 두개 일때 명시하지 않으면 에러남.
	 UserDAO dao;
        
        [user.xml]
        <bean id="userDAO" class="com.dao.UserDAO"></bean>
	<bean id="userDAO2" class="com.dao.UserDAO"></bean>


- 외부파일 읽기(Property PlaceHolder)
 resources 폴더 내에 user.properties 파일이 있고, 그 안에 변수값 설정이 되어 있을 때,
 
 [person.xml]
 <!-- user.properties 인식 -->
 <context:property-placeholder location="user.properties" file-encoding="utf-8"/>

 <bean id="p02" class="com.dto.Person">
	<property name="name" value="${user.name2}" />  <!-- $블록 안에 외부 파일 안에 있는 변수값을 넣음 -->
	<property name="age" value="${user.age}" />
	<property name="address" value="${user.address}" />
 </bean>