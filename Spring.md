## 설정의 분리  
RootContext{Web App Scope, ServletContext} 를 여러 ChildContext{Servlet Scope, ServletConfig}가 가져다 씀.  
스프링 서블릿 외에 '추가로' 다른 웹 기술 쓰고 싶을 때(서비스, DAO는 Bean 사용)를 위해 설정을 분리한다.  

### Root Context
* Service, DAO 설정은 root Context 로 빼서 관리  
* org.springframework.web.context.ContextLoader.class  
* ContextLoader 를 통해 생성

```xml
<context-param>
```
Using context initialization parameters to store immutable global data. As the data is bound to the application context, rather than to a particular servlet, we can access them from one or multiple servlets, using the getServletContext() and getInitParameter() methods.


```java

/*
 ContextLoaderListener는 ServletContextListener 메서드를 통해 ServletContext 초기화 시점에 이벤트 수신하여 
 ContextLoader를 호출함으로써 root context를 설정## 한다. 
*/

/**
 서블릿 컨테이너로부터 서블릿 주기 event를 수신하여 WebApplicationContext를 생성 및 제거한다.
*/
public class ContextLoaderListener extends ContextLoader implements ServletContextListener {

        public ContextLoaderListener(WebApplicationContext context) {
		super(context);
	}


	/**
	 * Initialize the root web application context.
	 */
	@Override
	public void contextInitialized(ServletContextEvent event) {    // ServletContextListener 메서드 오버라이드.
		initWebApplicationContext(event.getServletContext());
	}
}


public class ContextLoader {

 	/**
	 * Name of servlet context parameter (i.e., {@value}) that can specify the
	 * config location for the root context, falling back to the implementation's
	 * default otherwise.
	 * @see org.springframework.web.context.support.XmlWebApplicationContext#DEFAULT_CONFIG_LOCATION
	 */
	public static final String CONFIG_LOCATION_PARAM = "contextConfigLocation";

	/**
	 * Config param for the root WebApplicationContext implementation class to use: {@value}
	 * @see #determineContextClass(ServletContext)
	 */
	public static final String CONTEXT_CLASS_PARAM = "contextClass";

    	public WebApplicationContext initWebApplicationContext(ServletContext servletContext) {

          ...

          servletContext.setAttribute(WebApplicationContext.ROOT_WEB_APPLICATION_CONTEXT_ATTRIBUTE, this.context); // 서블렛컨텍스에 웹앱컨텍스트 등록.


          ...

          return this.context; // ContextLoaderListener(context) 생성자로 주입 받은 context. ContextLoader를 상속하고 super(context)로 부모에게 전달함.

        }


}

```

### Child Context  
* 웹 기술에 의존성을 갖는 프레젠테이션 레이어 관련 설정들(Controller, Interceptor) 을 child Context 에 등록  
* org.springframework.web.servlet.DispatcherServlet.class  
* WebApplicationContext 인터페이스 구현체 AnnotationConfigWebApplicationContext는 XmlWebApplicationContext와 달리 디폴트로 ConfigurationLocation을 지정하지 않는다. 따라서 ContextLoader에 대한 context-param= 'contextConfigLocation' 또는 Servlet에 대한 init-param = 'contextConfigLocation'을 반드시 설정해야한다.  
* Servlet이 객체화 되어 생성되는 시점은 사용자로부터 최초의 요청이 발생할 때. 서블릿은 생성과정에서 init()메서드가 실행된다. 그런데 사용자의 요청 여부에 관계없이 서블릿 컨테이너(톰캣)가 시작됨과 동시에 서블릿의 생성과 초기화를 진행하고 싶을 수 있다. 서블릿 컨테이너가 시작될때 web.xml을 읽게 되고 <load-on-startup>가 0이상의 정수값으로 설정되어 있는 경우 해당 서블릿의 인스턴스를 생성하고 init()을 호출한다.  
Child WebApplicationContext 초기화시 어떤 문제가 발생할지 미리 파악하기 위해 웹앱 구동시 서블릿 생성하여 컨텍스트를 미리 생성하는 것이 권장된다.  

* 초기화 과정  
```
FramewokrServlet에서 DispatcherServlet으로 주입받은 root context를 가지고 createWebApplicationContext 호출  
initServletBean() -> initWebApplicationContext() ->

GenericServlet:init(ServletConfig config) {
	this.config = config;
	this.init();
}

HttpServletBean:init() {
	initServletBean();
}

FrameworkServlet extends HttpServletBean {
@Override
 initServletBean -> initWebApplicationContext -> createWebApplicationContext 내에서 XmlWebApplicationContext 사용
}  
```  

### Xml 과 Annotation 을 이용한 설정분리  
```xml

<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
	version="3.1">

	<display-name>ReservationManagerPresentationModelConfig</display-name>

	<context-param>
		<param-name>contextClass</param-name>
		<param-value>org.springframework.web.context.support.AnnotationConfigWebApplicationContext</param-value>
	</context-param>
	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>kr.or.connect.resv.config.ApplicationConfig</param-value>
	</context-param>
	<listener>
		<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
	</listener>

	<servlet>
		<servlet-name>dispatcherServlet</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<init-param>
			<param-name>contextClass</param-name>
			<param-value>org.springframework.web.context.support.AnnotationConfigWebApplicationContext</param-value>
		</init-param>
		<init-param>
			<param-name>contextConfigLocation</param-name>
			<param-value>kr.or.connect.resv.config.WebMvcContextConfiguration</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>
	<servlet-mapping>
		<servlet-name>dispatcherServlet</servlet-name>
		<url-pattern>/</url-pattern>
	</servlet-mapping>

	<filter>
		<filter-name>encodingFilter</filter-name>
		<filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
		<init-param>
			<param-name>encoding</param-name>
			<param-value>UTF-8</param-value>
		</init-param>
	</filter>
	<filter-mapping>
		<filter-name>encodingFilter</filter-name>
		<url-pattern>/*</url-pattern>
	</filter-mapping>

</web-app>

```

### Java Code 를 이용한 Root Context, Child Context 초기화  
* DispatcherServlet, ContextLoaderListener에 생성자 파라미터로 각각 Root ApplicationContext와 Child ApplicationContext가 주입된다.  
* Child Context는  HttpRequest나 HttpSession에 들어있는 ServletContext 객체에 접근하여 거기에 등록된 Root ApplicationContext에 접근하여 자신의 부모컨텍스트로 사용하고 Scan 및 DI 를 수행한다.  
```java
// XML 이 아닌 Java를 통한 설정 초기화 코드
// Servlet Container --call--> SpringServletContainerInitializer --scan--> WebApplicationInitializer
public class MyWebAppInitializer implements WebApplicationInitializer {

    @Override
    public void onStartup(ServletContext container) {
      // Create the 'root' Spring application context
      AnnotationConfigWebApplicationContext rootContext =
        new AnnotationConfigWebApplicationContext(); // @Component 를 입력값으로 받는 구현체
      rootContext.register(ApplicationConfig.class); // CompenetScan 명세

      // Manage the lifecycle of the root application context
      container.addListener(new ContextLoaderListener(rootContext)); // ServletContainer에 리스너 사용하여 rootContext(ApplicationContext, IoC container)를 등록
      /* 
         이미 WebApplicationInitializer에 onStartup 이라는 웹 앱 구동 시점을 알 수 있는 메서드가 있는데 왜 다시
         ServletContext 에 ContextLoaderListener 를 생성하여 리스너 등록을 하는지?
         --> 객체 소멸을 위한 리스너는 WebApplicationInitializer에 없기 때문에
      */

      // Create the dispatcher servlet's Spring application context
      AnnotationConfigWebApplicationContext dispatcherContext =
        new AnnotationConfigWebApplicationContext();
      dispatcherContext.register(WebMvcContextConfiguration.class);

      // Register and map the dispatcher servlet
      ServletRegistration.Dynamic dispatcher =
      container.addServlet("dispatcher", new DispatcherServlet(dispatcherContext));
      dispatcher.setLoadOnStartup(1);
      dispatcher.addMapping("/");
    }

 }

```
* (주의)  
1. 부모컨텍스트는 자식컨텍스트를 참조할 수 없다. 만약 자식컨텍스트에서 Bean을 찾을때 자식컨텍스트에 부모컨텍스트와 동일한 Id를 가진 Bean이 있다면 해당 Bean을 반환한다.  
2. AOP 설정은 해당 컨텍스트로 제한된다.  


### 문제 발생 케이스  
* Although the child can see beans from the root context, AOP defined in the root context doesn't apply to the child context. AOP applies only to beans in the same context. Hence the @EnableTransactionManagement doesn't apply to beans in the child context @Transactional.  

* 부모 컨텍스트에 @EnableTransactionManagement 정의 되어 있고 자식 컨텍스트에 @Transactional 정의 시에 AOP(@Transactional을 찾아 등록하는 과정)는 부모 컨텍스트(해당 컨텍스트)에 대해서만 적용 된다. 자식컨텍스트에서 부모컨텍스트의 transactionManager Bean을 참조할 수 있지만 부모 컨텍스트는 AOP 적용시 자신과 다른 컨텍스트인 자식 컨텍스트에 있는 @Transactional을 찾아 등록하지 못 한 상태다. 따라서 자식은 객체를 호출했음에도 불구하고 등록되지 않아 트랜잰션 관리를 받지 못 한다.  

* @EnableTransactionManagement 은 정의되어 있는 컨텍스트 안에서 빈의 @Transactional을 찾는다. 만약 부모(서비스,데이터),자식(프레젠테이션) 컨텍스트로 설정과 등록이 나눠진 상태에서 @EnableTransactionManagement 를 자식 컨텍스트에 정의하면 컨트롤러 빈 안에서만 찾으려고 할 것이다.  

* RootContext, ChildContext 둘 다 같은 패키지의 Service(@Transactional 설정 되어 있음) 등록. 이 때 @EnableTransactionManagement은 RootContext에만 등록 되어있다면 ChildContext에 있는 Service의 @Transactional은 @EnableTransactionManagement 이 등록 되어있는 Context와 다르기 때문에 AOP가 적용이 안 되어 @EnableTransactionManagement에 등록 되지 않는다. 근데 하필 ChildContext에서 Service Bean을 사용하려고 한다면 부모와 같은 이름의 Bean이 있을 경우 무조건 자식에 있는 Bean을 사용하기 때문에 @Transactional이 등록 안 된 Service Bean을 호출하여 Transaction을 사용할 수 없다.  

**** 

### @Transactional  
* @Transactional 애노테이션이 붙은 메소드는 AOP를 통해 트랜잭션 코드가 추가 되고 이는 Proxy Bean으로 관리된다. 해당 메소드 호출 시 Proxy Bean을 통해 메소드를 호출하고 트랜잭션을 적용한다.  
* _트랜잭션 적용 안 되는 문제_ : fooB()는 별도의 트랜잭션을 요청했지만 기대와 달리 fooA()의 트랜잭션에 묶여버린다.  
```java
@Transactional
public void fooA() {
    fooB();
}

@Transactional(propagation = Propagation.REQUIRES_NEW) // 별도의 트랜잭션 요청.
public void fooB() {

}

```  
이는 `proxy.fooA()`, `this.fooB()` 의 차이로 생각하면 이해가 쉽다. fooA()는 proxy bean(AOP를 통해 transaction코드가 삽입된)을 통해 호출되었지만 fooB()는 AOP가 적용 안 된 원본 클래스 bean 코드가 호출 된 것이라고 보면 된다.  
> 프록시 기반 AOP의 단점 중에 하나인 프록시 내부에서 내부를 호출할 때는 부가적인 서비스(여기서는 그게 바로 트랜잭션)가 적용되지 않는다. 호출하려는 타겟을 감싸고 있는 프록시를 통해야만 부가적인 기능이 적용되는데 프록시 내부에서 내부를 호출 할 때는 감싸고 있는 영역을 거치지 않기 때문이다.


## Appendix  
### @Configuration  
@Configuration 는 클래스에 사용되고 @Bean 사용 메서드가 있음을 암시한다. 그리고 해당 메서드가 리턴하는 객체는 자체적으로 singleton으로 관리해준다. @Component 를 메타 애노테이션으로 갖기 때문에 컴포넌트 스캔 대상이 된다. @EnableTransactionManagement 이 함께 사용하며 @Bean 메서드들을 통해 트랜잭션에 필요한 설정들을 등록한다.  

### ApplicationContext 인터페이스 ( BeanFactory 상속, bean pre-loading, Spring Container )
메타데이터와 POJO 클래스 정보를 스캔하여 Bean생성하고 관리한다.  
DI 주입은 @Autowired(자동와이어링)애너테이션 사용시 BeanPostProcessor가 ApplicationContext에서 Bean꺼내 주입시켜준다.

### Spring 에서의 싱글톤? IoC를 통해 처리  
싱글톤 레지스트리 ApplicationContext (IoC 오브젝트 생성 권한 보유 == 하나만 생성하겠다)
이점 : POJO에서 public 생성자 보유 가능 -> 테스트 용이(엔터프라이즈급 개발의 핵심)  
Bean은 concurrentHashMap으로 관리.

### 싱글톤과 멀티스레드(서블릿 컨테이너는 서블릿 스레드를 생성해서 요청을 처리한다)
싱글톤 클래스 내에 '쓰기' 용도 필드 변수가 있으면 레이스 컨디션 발생함으로 안 된다. 읽기 전용 필드 변수, 메서드 파라미터, 메서드 내 지역변수(Thread Stack)로 DTO, VO 생성하여 넘긴다.(도메인 객체는 Bean으로 만든적 없죠!)  
Typically a developer does not configure fine-grained domain objects in the container, because it is usually the responsibility of DAOs and business logic to create and load domain objects.  

### Web App 이란?
There is one context per "web application" per Java Virtual Machine. (A "web application" is a collection of servlets and content installed under a specific subset of the server's URL namespace such as /catalog and possibly installed via a .war file.)