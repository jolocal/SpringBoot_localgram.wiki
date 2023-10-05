### :pushpin: AOP를 이용하여 유효성 검사 자동화


---


### :computer: CODE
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