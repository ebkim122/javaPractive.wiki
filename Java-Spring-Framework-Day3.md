- Spring MVC 아키텍처

M (Model) : data

V (View) : .jsp

C (Controller) : Controller 클래스


1. client가 서버 url로 접근함 (Dispatcher Servlet)
2. client가 요청한 작업을 HandlerMapping이 url로 분석하고 그 결과를 return한다.
3. client가 요청한 작업에 대해 실행할 메서드를 Controller에 요청.
4. Controller가 메서드를 실행하고 Model And View를 return.
5. return된 Model And View에 필요한 View를 View Resolver에서 확정(경로, 확장자 등) & return.
6. return된 View에 Model을 요청하여 return하여 client가 요청한 작업 수행