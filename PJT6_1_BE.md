## 에러처리
Controller 마다 @ExceptionHandler 어노테이션이 붙은 메서드를 작성하고 예외를 처리할 필요 없이 예외를 처리하는 클래스에 @ControllerAdvice 어노테이션을 작성하면 글로벌하게 예외를 처리할 수 있다.  
  
@ControllerAdvice, @ExceptionHandler 어노테이션을 활용하여  
GlobalExceptionHandler를 만들어서 예외처리 구간을 한곳으로 모은다.  
여기서 각각 예외에 대한 처리를 커스터마이징 한다.  
분류되지 않은 RuntimeException에 대해서는 디폴트로 500 에러 응답을 리턴할 수 도 있다.


### json 요청 처리 RestController 어노테이션 내에서 발생한 에러 일괄처리
```java
@RestControllerAdvice(annotations = RestController.class)
public class RestSecurityControllerAdvice {
    private static final Logger log = LoggerFactory.getLogger(RestSecurityControllerAdvice.class);

    @ExceptionHandler(UnAuthenticationException.class)
    @ResponseStatus(value = HttpStatus.UNAUTHORIZED)
    public ErrorMessage unAuthentication(UnAuthenticationException e) {
        log.debug("JSON API UnAuthenticationException is happened!");
        return new ErrorMessage(e.getMessage());
    }
}
```
### html 요청 처리 Controller 어노테이션 내에서 발생한 에러 일괄처리
```java
@ControllerAdvice(annotations = Controller.class)
public class SecurityControllerAdvice {
    private static final Logger log = LoggerFactory.getLogger(SecurityControllerAdvice.class);

    @ExceptionHandler(UnAuthenticationException.class)
    @ResponseStatus(value = HttpStatus.UNAUTHORIZED)
    public String unAuthentication() {
        log.debug("UnAuthenticationException is happened!");
        return "/user/login";
    }
}
```
https://heowc.tistory.com/34  
https://www.slipp.net/questions/600  
https://victorydntmd.tistory.com/167  

## Transactional Annotation
* 기본적으로 Transactional 애노테이션은 proxy mode로 설정되어 있으며
private method에서는 동작하지 않는다.  
* Transaction이 적용되지 않은 public method 내부에서 Transaction이 적용된 public method를 호출하는 경우, Transaction이 동작하지 않는다.  
* readOnly Transaction이 적용된 public method 내부에서 not-readOnly Transaction이 적용된 public method를 호출하는 경우, 모든 method는 readOnly Transaction으로 동작하게 된다.(반대의 경우에도 적용된다.)  

https://netframework.tistory.com/entry/Spring-Transactional에-대하여 

* proxy 내부에서 다시 내부 메소드(트랜잭션 대상) 호출시 트랜잭션 적용 안 됨.  

https://www.whiteship.me/spring-transactional-and-spring-aop/
