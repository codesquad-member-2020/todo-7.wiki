# Interceptor
![Untitled 2](https://user-images.githubusercontent.com/58318786/78633032-77b8eb80-78db-11ea-94a7-b8460c65aebe.png)
- 공통 부분 빼서 따로 관리하기
- Filter → Interceptor → AOP → Interceptor → Filter
- Filter, Interceptor 는  Servlet 단위
- AOP는 Proxy 패턴의 형태
    - **Filter**
        - ex. 한글설정을 위한 인코딩 변환 처리같은 것
        - 스프링 컨텍스트 외부에 존재, 스프링과 무관한 자원에 대해 동작
    - **Interceptor**
        - ex. 로그인 체크, 권한체크, 프로그램 실행시간 계산작업 로그 확인
        - 스프링의 DispatcherServlet이 컨트롤러를 호출하기 전, 후
        - 스프링 컨텍스트 내부에서 컨트롤러에 관한 요청과 응답에 대해 처리
    - **AOP**
        - 메소드 전후 지점 자유롭게 설정 가능

![Untitled 4](https://user-images.githubusercontent.com/58318786/78633069-928b6000-78db-11ea-86bf-fb51cf36b874.png)
- 컨트롤러에 들어오는 요청(HttpRequest), 컨트롤러 응답(HttpResponse) 가로채기
- 원하는 컨트롤러에만 적용도 가능함
    - ex)  홈 화면은 로그인 필요 없으니까 적용하지 않고 그 외의 필요한 경우에 HTTP 통신 시 유효한 토큰인지 확인하기 위해 사용
    - 로그인 후에 로그인 한 유저의 정보를 컨트롤러가 쓰게 하도록 request에 덧붙여서 넣어주기

## HandlerInterceptor, HandlerInterceptorAdapter

```java
public interface HandlerInterceptor {
    // Controller 메소드 실행 전
    boolean preHandle(HttpServletRequest request,
        HttpServletResponse response, Object handler)
            throws Exception;
    
    // Controller 메소드 실행 후
    void postHandle(
            HttpServletRequest request, 
            HttpServletResponse response, 
            Object handler, ModelAndView modelAndView)
            throws Exception;
    
    // 클라이언트에 응답을 보낸 후
    void afterCompletion(
            HttpServletRequest request, 
            HttpServletResponse response, 
            Object handler, Exception ex)
            throws Exception;
}
```
- HandlerInterceptor: 인터페이스
- HandlerInterceptorAdapter: 추상 클래스
    - HandlerInterceptor 상속받아서 세 가지 메서드 제공