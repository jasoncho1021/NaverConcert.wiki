### 웹에서의 상태 유지 기술
HTTP프로토콜은 상태 유지가 안되는 프로토콜이다.
- 이전에 무엇을 했고, 지금 무엇을 했는지에 대한 정보를 갖고 있지 않다.
- 웹 브라우저(클라이언트)의 요청에 대한 응답을 하고 나면 해당 클라이언트와의 연결을 지속하지 않다.
상태 유지를 위해 Cookie와 Session기술이 등장했다.

### Session Scope
웹 브라우저별로 변수를 관리하고자 할 경우 사용한다.
웹 브라우저간의 탭 간에는 세션정보가 공유되기 때문에, 각각의 탭에서는 같은 세션정보를 사용할 수 있다.
HttpSession 인터페이스를 구현한 객체를 사용한다.
JSP에서는 session 내장 변수를 사용한다.
서블릿에서는 HttpServletRequest의 getSession()메소드를 이용하여 session 객체를 얻는다.
값을 저장할 때는 session 객체의 setAttribute()메소드를 사용한다.
값을 읽어 들일 때는 session 객체의 getAttribute()메소드를 사용한다.
장바구니처럼 사용자별로 유지가 되어야 할 정보가 있을 때 사용한다.

### Stateful protocol
The File Transfer Protocol (FTP) is an example for stateful protocol. Why? Because every time the FTP server accepts a control channel connection (e.g. 21/tcp by default) it will maintain the current working directory and other flags for the duration of the connection.  
https://www.quora.com/What-is-the-difference-between-stateful-and-stateless-protocol

### PUT, POST  
``create 수행``
- PUT : 생성할 url 명시
- POST : url 없이 요청, 서버에서 생성후 응답

``update 수행``
- PUT : 기존 값이 요청 body값에 의해 덮어씌여지기 때문에 수정할 부분 프로퍼티 외에 모든 프로퍼티들의 기존 값들도 기입해서 요청해야한다.  
- POST : 2개 이상의 요청이 같은 url 데이터에 수정을 요청할 경우 각 요청이 수정할 부분 프로퍼티 값만 기입하여 요청해도 각 요청별 부분 수정이 적용된다.  
https://stackoverflow.com/questions/630453/put-vs-post-in-rest/630475

since PUT is idempotent, you MUST send all the available properties/values, not just the ones you want to change.
 Note that idempotency has a strong correlation to being cacheable by HTTP caching servers, and therefore POST requests are generally not cached. If you are ok with this caching side effect, you can use POST for both full and partial updates.  
https://stormpath.com/blog/put-or-post

### 차이
POST는 request message로 포함된 엔티티를 이용해 새로운 자원을 생성하는 것이고, PUT은 request message와 함께 넘어온 식별자의 자원을 생성하는 것이다. PUT으로 동일한 요청을 2번 날린다고 생각해보자. 이때 PUT은 식별자를 포함해야한다. 다만 꼭 존재하는 식별자를 포함할 필요는 없으므로 존재하지 않는 식별자로 요청을 하게되면 이때는 POST와 동일하게 자원을 생성한다. 하지만 두번째 요청에선 이미 첫번째 요청에서 생성된 자원이 있으므로 자원을 생성하지않고 교체하게된다.  
https://multifrontgarden.tistory.com/245  

### Idempotent
REST는 각 개별 API를 상태 없이 수행하게 된다. 그래서, 해당 REST API를 다른 API와 함께 호출하다가 실패하였을 경우, 트렌젝션 복구를 위해서 다시 실행해야 하는 경우가 있는데, Idempotent 하지 않은 메서드들의 경우는 기존 상태를 저장했다가 다시 원복해줘야 하는 문제가 있지만, Idempotent 한 메서드의 경우에는 반복적으로 다시 메서드를 수행해주면 된다.
예를 들어 게시물 조회를 하는 API가 있을때, 조회시 마다 조회수를 올리는 연산을 수행한다면 이 메서드는 Idempotent 하다고 볼수 없고, 조회하다가 실패하였을 때는 올라간 조회수를 다시 -1로 빼줘야 한다. 즉 Idempotent 하지 않은 메서드에 대해서는 트렌젝션에 대한 처리가 별다른 주의가 필요하다.  
https://bcho.tistory.com/953

### 브라우저마다 쿠키 사이즈 제한이 있는 이유  
they are being sent with every request to a server, taking bandwidth and slowing down website speed even if they are not used on this particular page
web servers enforce a limit on maximum HTTP header size and cookies are part of them! // connection error
https://www.internetrix.com.au/blog/whats-your-cookie-size-are-you-safe/

### 쿠키는 이름과 값이 모두 문자열이지만, 세션의 키값은 문자열이고 값은 객체를 저장할 수 있다. 왜 이런 차이가 있을까?  
클라이언트측에서 텍스트파일로 저장하기 위해

### Filter vs Interceptor  
Filter는 Servlet에서 처리하기 전후를 다룰 수 있다.  
Interceptor는 Handler를 실행하기전(preHandle), Handler를 실행한 후(postHandle), view를 렌더링한 후(afterCompletion) 등, Servlet내에서도 메서드에 따라 실행 시점을 다르게 가져간다.  
Filter에서 예외가 발생하면 Web Application에서 처리해야 한다. tomcat을 사용한다면 ``<error-page>`` 를 잘 선언하든가 아니면 Filter 내에서 예외를 잡아 request.getRequestDispatcher(String)으로 마치 핑퐁 하듯이 예외 처리를 미뤄야 한다. 하지만 Interceptor에서 예외가 발생하면? Interceptor의 실행 시점을 보자, Spring의 ServletDispatcher 내에 있다. 즉 @ControllerAdvice에서 @ExceptionHandler를 사용해서 예외를 처리를 할 수 있다  
https://supawer0728.github.io/2018/04/04/spring-filter-interceptor/