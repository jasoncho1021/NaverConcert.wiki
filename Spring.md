* 설정의 분리
* Root Context
> Service, DAO 설정은 root Context
> org.springframework.web.context.ContextLoader.class
> XmlWebApplicationContext


* Child Context
> 나머지 설정들(Controller, Interceptor) 는 child Context 
> org.springframework.web.servlet.DispatcherServlet.class
> WebApplicationContext 인터페이스 구현체 AnnotationConfigWebApplicationContext

> DispatcherServlet, ContextLoaderListener에 ApplicationContext가 주입된다.(예를 들면, 생성자 파라미터)

```java

public class MyWebAppInitializer implements WebApplicationInitializer {

    @Override
    public void onStartup(ServletContext container) {
      // Create the 'root' Spring application context
      AnnotationConfigWebApplicationContext rootContext =
        new AnnotationConfigWebApplicationContext();
      rootContext.register(AppConfig.class);

      // Manage the lifecycle of the root application context
      container.addListener(new ContextLoaderListener(rootContext));

      // Create the dispatcher servlet's Spring application context
      AnnotationConfigWebApplicationContext dispatcherContext =
        new AnnotationConfigWebApplicationContext();
      dispatcherContext.register(DispatcherConfig.class);

      // Register and map the dispatcher servlet
      ServletRegistration.Dynamic dispatcher =
      container.addServlet("dispatcher", new 
      DispatcherServlet(dispatcherContext));
      dispatcher.setLoadOnStartup(1);
      dispatcher.addMapping("/");
    }

 }

```

* ApplicationContext 인터페이스 ( BeanFactory 상속, bean pre-loading )
> 메타데이터와 POJO 클래스 정보를 스캔하여 Bean생성하고 관리한다.
> DI 주입은 @Autowired(자동와이어링) 사용시 BeanPostProcessor가 ApplicationContext에서 Bean꺼내 주입시켜준다.

* Spring 에서의 싱글톤이란? IoC를 통해 처리  
* 싱글톤 레지스트리 ApplicationContext (IoC 오브젝트 생성 권한 보유 == 하나만 생성하겠다)
이점 : POJO에서 public 생성자 보유 가능 -> 테스트 용이(엔터프라이즈급 개발의 핵심)  
Bean은 concurrentHashMap으로 관리.

* 싱글톤과 멀티스레드(서블릿 컨테이너는 서블릿 스레드를 생성해서 요청을 처리한다)
> 싱글톤 클래스 내에 '쓰기' 용도 필드 변수가 있으면 레이스 컨디션 발생함으로 안 된다.
> 읽기 전용 필드 변수, 메서드 파라미터, 메서드 내 지역변수로 DTO, VO 생성하여 넘긴다.