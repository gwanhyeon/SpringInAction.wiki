# 1.1 스프링이란?

스프링은 스프링 애플리케이션 컨텍스트라는 컨테이너를 제공하는데, 이것은 애플리케이션 컴포넌트들을 생성하고 관리한다. 그리고 애플리케이션 컴포넌트 또는 빈 bean들은 스프링 애플리케이션 컨텍스트 내부에서 서로 연결되어 완전한 애플리케이션을 만듭니다.

빈의 상호연결은 의존성 주입(Dependency Injection) 이라고 알려진 패턴을 기반으로 수행한다. 즉, 애플리케이션 컴포넌트에서 의존하는 다른 빈의 생성과 관리를 자체적으로 하는 대신 별도의 개체(컨테이너가) 해주며, 이 개체는 모든 컴포넌트를 생성, 관리하고 해당 컴포넌트를 필요로 하는 빈에 주입한다. 일반적으로 생성자 인자 또는 속성의 접근자 메서드를 통해 처리됩니다.

> 애플리케이션 컴포넌트는 스프링 애플리케이션 컨텍스트에 의해 관리되고 상호 주입된다.

이전에는 xml으로 빈을 상호 연결하도록 애플리케이션 컨텍스트에게 알려준다

```xml
<bean id="inventoryService" class="com.example.InventoryService">
....
</bean>
```

그러나 최신 스프링에서는 @Configuration를 더 많이 사용한다.

@Configuration 애노태이션은 각 빈을 스프링 애플리케이션 컨텍스트에 제공하는 구성 클래스라는 것을 스프링에게 알려준다. 구성 클래스의 메서드에는 @Bean 애노테이션이 지정되어 있으며 각 메서드에서 반환되는 객체가 애플리케이션 컨텍스트의 빈으로 추가되어야 한다는 것을 나타낸다.

```java
@Configuration
public class ServiceConfiguration {
   @Bean
   public InventoryService inventoryService(){
       return new InventoryService();
   }
}
.....
```

번외로, 각 빈의 id가 각 빈을 정의하는 메서드 이름과 같다.

> xml방식과 뭐가 다를까?

자바 기반의 구성은 타입의 안정성과 리팩토링 기능을 포함해서 몇 가지 장점을 제공한다. 그러나 스프링은 자동으로 컴포넌트들을 구성할 수 있는 자동구성 기능이 있어서 별도의 xml구성이나 자바 구성이 없어도된다.

자동-구성은 autowiring(자동연결)과 컴포넌트 검색(component scanning)이라는 스프링 기법을 기반으로 한다. 컴포넌트를 검색하여 스프링은 자동으로 애플리케이션의 classpath에 지정된 컴포넌트를 찾은 후 스프링 애플리케이션 컨텍스트의 빈으로 생성할 수 있다. 또한, 스프링은 autowiring을 사용하여 의존 관계가 있는 컴포넌트를 자동으로 다른 빈에 주입한다

> 이제 스프링을 초기설정해보자

# 1.2 스프링 애플리케이션 초기 설정하기 

스프링 Initializer RST API를 사용하는 브라우저 기반의 웹 애플리케이션을 사용하여 프로젝트를 생성할 것이다.

Dependency: Gradle, Spring Web, Spring, lombok, Spring Devtools

```java
package kgh.tacocloud;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class HomeController {
    @GetMapping("/")
    public String home(){
        return "home";
    }
}
```

```java
package kgh.tacocloud;

import org.hamcrest.core.StringContains;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.test.web.servlet.MockMvc;

import static org.hamcrest.core.StringContains.containsString;
import static org.springframework.test.web.client.match.MockRestRequestMatchers.content;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.view;

@WebMvcTest(HomeController.class)
class HomeControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    public void testHomePage() throws Exception {
        mockMvc.perform(get("/"))
                .andExpect(status().isOk())
                .andExpect(view().name("home"));
                //.andExpect(content().string(containsString("welcome to...")));
    }

}

```

> DevTools 장점?

- 코드 변경시 애플리케이션 다시 시작
- 브라우저 전송되는 리소스가 변경될때 자동으로 브라우저를 새로고침
- 템플릿 캐시를 자동으로 비활성화
- h2콘솔 활성화

> 현재까지 프로세스

- Spring Initializer 
- 웹 요청을 위하여 컨트롤러 작성
- 뷰 템플릿 정의
- 테스트

그런데, 어떻게 이 톰캣이 스프링부트내에서 작동이 되고 있는것일까? 추후에 살펴보도록 하자.

> 스프링부트는 어떤 일을 하는가?

- 스프링 MVC를 활성화하기 위해 스프링 애플리케이션 컨텍스트에 관련된 빈들을 구성한다
- 내장된 톰캣 섭를 스프링 애플리케이션 컨텍스트에 구성한다.
- Thymeleaf

# 1.4 스프링 살펴보기

- 스프링 MVC의 특징
- 리액티브 프로그래밍 지원이 추가
- Webflux
- 액추에이터 애플리케이션의 내부 동작을 런타임시에 살펴볼 수 있는 기능
- 메트릭, 스레드 덤프 정보, 애플리케이션의 상태, 애플리케이션에서 사용할 수 있는 환경 속성
- 환경 속성의 명세
- 핵심 프레임워크에 추가되는 테스트 지원 
- 스프링 데이터 JPA, Mongo, Neo4j
- Authentication, Authorization, API 보안
- 스프링 통합과 배치(실시간 통합, 트리거)
- 스프링 클라우드(MSA)

# 요약

- 웹 애플리케이션 생성, 사용, 보안, 마이크로서비스 제공
- 스프링부트는 손쉬운 의존성 관리, 자동-구성, 런타임시에 애플리케이션 내부 작동 파악 
- 빈이라고 하는 컴포넌트는 스프링 애플리케이션에서 컨텍스트에서 자바나 XML으로 선언, 자동구성



