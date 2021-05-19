 #부스트코스#웹

## 패턴 변화
### MVC pattern model 2
controller와 view를 분리하여 유지 보수성을 높임
![image](https://user-images.githubusercontent.com/12610035/62214953-025a5a00-b3e1-11e9-9f29-9d9a327b4ae7.png)

### Front Controller pattern
서버로 들어오는 모든 요청을 받아서 공통적인 작업을 먼저 수행한 후에 적절한 세부 컨트롤러로 작업을 위임해주고, 클라이언트에게 보낼 뷰를 선택해서 최종 결과를 생성하는 등의 작업을 수행한다. 예외가 발생했을 때 이를 일관된 방식으로 처리한다.
![image](https://user-images.githubusercontent.com/12610035/62279082-59fdd180-b484-11e9-8a8d-71846954b00d.png)

## Front Controller 패턴 구현
### Servlet으로 구현한 Front Controller
```java
@Webservlet("*.controller") // .controller로 끝나는 맵핑을 모두 처리
public class FrontController extends HttpServlet {

  ... 
 protected void doHandle(HttpServletRequest request, HttpServletResponse response) throws ServletException 
exception, IOException {
   String uri = request.getRequestURI();
   Control control = null;

   if(uri.equals("/guestbook/list.controller")) { // 요청 URI에 따라 controller 분기
     control = new GuestBookListControl();
     control.setForward(true);
     control.setPath("/list.jsp");
   } else if(uri.equals("/guestbook/del.controller")) {
     control = new GuestBookDelControl();
     control.setForward(false);
     control.setPath("/del_result.jsp");
   }

   control.execute(request, response);
   if(control.isForward()) {
     request.getRequestDispatcher(control.getPath()).forward(request,response);
   } else {
     response.sendRedirect(control.getPath());
   }
 }

}
```

### DispatcherServlet로 구현한 Front Controller
![image](https://user-images.githubusercontent.com/12610035/62214841-ce7f3480-b3e0-11e9-8e95-a5df3dfdeba3.png)
![image](https://user-images.githubusercontent.com/12610035/62277300-d42c5700-b480-11e9-869b-a7bd31689aa8.png)

## Spring MVC의 핵심 DispatcherServlet(Front Controller)이란?  
DispatcherServlet은 MVC 아키텍처로 구성된 프레젠테이션 계층을 만들 수 있도록 설계되어있다.
DispatcherServlet은 URL이나 파라미터 정보, HTTP 명령 등을 참고로 해서 어떤 컨트롤러에게 작업을 위임할지 결정한다. 컨트롤러를 선정하는 것은 DispatcherServlet의 **핸들러 매핑 전략**을 이용한다. 스프링에서는 컨트롤러를 핸들러라고 부른다. 웹의 요청을 다루는(handle) 오브젝트라는 의미다. 사용자 요청을 기준으로 어떤 핸들러에게 작업을 위임할지를 결정해주는 것을 핸들러 매핑 전략이라고 한다.  
**이를 전략이라고 부르는 이유는 DI의 가장 대표적인 용도라고 할 수 있는 전략 패턴**이 적용되어 있기 때문이다. DispatcherServlet의 **핸들러 매핑 전략은 DispatcherServlet의 수정 없이도 DI를 통해 얼마든지 확장 가능하다.** 어떤 URL이 들어오면 어떤 컨트롤러 오브젝트가 이를 처리하게 할지를 매핑해주는 전략을 만들어서 DI로 제공해주기만 하면 된다.

## Handler Adapter ( 어댑터 패턴 적용 )  
핸들러 어댑터는 핸들러 매핑으로 선택한 컨트롤러/핸들러를 DispatcherServlet이 호출할 때 사용하는 어댑터다.
DispatcherServlet은 컨트롤러가 어떤 메소드를 가졌고 어떤 인터페이스를 구현했는지 전혀 알지 못한다. 대신 컨트롤러의 종류에 따라 적절한 어댑터를 사용한다.**DispatcherServlet이 핸들러 어댑터에 웹 요청을 전달할 때는 모든 웹 요청 정보가 담긴 HttpServletRequest 타입의 오브젝트를 전달해준다.** 이를 어댑터가 적절히 변환해서 컨트롤러의 메소드가 받을 수 있는 파라미터로 변화해서 전달해준다.

## AnnotationMethodHandlerAdapter
_다른 핸들러 어댑터들이 특정 인터페이스를 구현한 컨트롤러만을 지원하는 반면, 이 어댑터는 지원하는 컨트롤러의 타입이 정해져 있지 않다._
대신 클래스와 메소드에 붙은 몇 가지 애노테이션의 정보와 메소드 이름, 파라미터, 리턴 타입에 대한 규칙 등을 종합적으로 분석해서 컨트롤러를 선별하고 호출 방식을 결정한다. 그 덕분에 상당히 유연한 방식으로 컨트롤러를 작성할 수 있다.
또 다른 특징은 컨트롤러 하나가 하나 이상의 URL에 매핑이 될 수 있다는 점이다. 여타 컨트롤러는 특정 인터페이스를 구현하면 그 인터페이스의 대표 메소드를 통해 컨트롤러가 호출되기 때문에, 특별한 확장 기능을 사용하는 경우를 제외하면 URL당 하나의 컨트롤러가 매핑되는 구조다. 이렇게 하면 컨트롤러는 단순해지지만 웹 요청의 개수가 늘어나면 그에 따라 컨트롤러의 숫자도 급격하게 늘어날 수밖에 없다. 따라서 **URL의 매핑을 컨트롤러 단위가 아니라 메소드 단위로 가능하게 했다. 메소드 단위로 컨트롤러 로직을 넣으려면 유연한 방식으로 매핑정보 등을 지정해줘야 하기 때문에 애노테이션을 필요로 한다.** AnnotationMethodHandlerAdapter는 여타 핸들러 어댑터와는 다르게 DefaultAnnotationHandlerMapping 핸들러 매핑과 함께 사용해야 한다. 두 가지 모두 동일한 애노테이션을 사용하기 때문이다.

### Reference
토비의 스프링


