## :pushpin: AOP를 이용하여 유효성 검사 자동화
- 스프링 AOP를 사용하여 API 및 웹 컨트롤러 메서드 호출 전후에 유효성 검사를 수행하는 클래스인 ValidationAdvice 클래스 입니다.
- apiAdvice와 advice 메서드는 BindingResult 객체를 확인하고 유효성 검사 오류가 발생하면 커스텀 예외를 던집니다. 
- 이를 통해 유효성 검사를 자동화하고 오류를 처리합니다.



#### :computer: CODE
- ValidationAdvice.java


```
@Component
@Aspect
@Slf4j
public class ValidationAdvice {

    @Around("execution(* com.local.localgram.web.api.*Controller.*(..))")
    public Object apiAdvice(ProceedingJoinPoint proceedingJoinPoint) throws Throwable {
        log.info("----- WEB API CONTROLLER -----");
        Object[] args = proceedingJoinPoint.getArgs();

        for (Object arg : args){
            if (arg instanceof BindingResult){
                log.info("ValidationApiAdvice 유효성 검사 시작");

                BindingResult bindingResult = (BindingResult) arg;

                if (bindingResult.hasErrors()){
                    HashMap<String, String> errorMap = new HashMap<>();

                    for (FieldError error : bindingResult.getFieldErrors()){
                        errorMap.put(error.getField(),error.getDefaultMessage());
                    }
                    throw new CustomValidationApiException("유효성 검사 실패함",errorMap);
                }
            }
        }
        return proceedingJoinPoint.proceed();
    }

    @Around("execution(* com.local.localgram.web.*Controller.*(..))")
    public Object advice(ProceedingJoinPoint proceedingJoinPoint) throws Throwable {
        log.info("----- WEB CONTROLLER -----");
        Object[] args = proceedingJoinPoint.getArgs();
        for (Object arg : args){
            if (arg instanceof BindingResult) {
                log.info("ValidationAdvice 유효성 검사 시작");

                BindingResult bindingResult = (BindingResult) arg;

                if (bindingResult.hasErrors()){
                    HashMap<String, String> errorMap = new HashMap<>();

                    for (FieldError error : bindingResult.getFieldErrors()){
                        errorMap.put(error.getField(),error.getDefaultMessage());
                    }
                    throw new CustomValidationException("유효성 검사 실패함",errorMap);
                }
            }

            }

        return proceedingJoinPoint.proceed();
    }
}

```