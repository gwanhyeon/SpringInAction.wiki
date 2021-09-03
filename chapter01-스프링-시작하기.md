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



