# Using Aspect (relieve passing argument through layers)

Let's say that backend needs to access an external api to get a specific complex data structure (like complex json object).
And this json object contains sections that can be avoided in order to reduce response size. So a parameter is added in the api call in order to avoid adding sections in the json object.

- Rest Api Call:
> /data/<id>?withSubSection=<boolean>

Let's assume that layered architecture is used in the backend Controller -> Service -> Repository.
We use Repository in order to call the rest api.

- A common way to access data is doing like this :
> Controller.getData(idData) -> Service.getData(idData) -> Repository.getData(idData)  
Or more layers are added  
> Controller.getData(idData) -> Factory.getData(idData) -> Service.getData(idData) -> Mapper.getData(idData) -> Repository.getData(idData)  
> Controller.getLightData(idData) -> Factory.getData(idData) -> Service.getData(idData) -> Mapper.getData(idData) -> Repository.getData(idData)

If we want to use the boolean in order to condition the response content having sub-sections, we'd need to add the boolean as a parameter through all layers.
> Controller.getLightData(idData) -> Factory.getData(idData, boolean) -> Service.getData(idData, boolean) -> Mapper.getData(idData, boolean) -> Repository.getData(idData, boolean)

In order to avoid passing the boolean parameter we can use Aspects.
Let's assume we have a clear separation between Domain and Infrastructure.

- Create an annotation in the domain :

```java
package domain;

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface WithSubsection {
}
```

- In Factory we will copy getData method, rename the new method and add anotation.

```java
package domain;

@DomainService
public class Factory {
  ...
  @WithSubsection
  public Data getData(idData) {
    ...
  }
  ...
}
```

- Create a bean that will be request scope one :

```java
package infrastructure;

@Component
@RequestScope // This only works for web request scope, be sure that this is what is needed
public class RequestContext {
  public static final String withSubsectionKey = "withSubsection";
  private final ConcurrentHashMap<String, String> context = new ConcurrentHashMap();

  public String getByKey(String key) {
    return context.getOrDefault(key, true); // true is the default value
  }

  public void setByKey(String key, String value) {
    return context.put(key, value); // true is the default value
  }
}
```

- Create an Aspect in the infrastructure :

```java
package infrastructure;

@Aspect
@Component
public class WithSubsectionAspect {
  private final RequestContext requestContext;

  @Before("@annotation(domain.WithSubsection)")
  void setWithSubsection() {
    requestContext.setByKey(RequestContext.withSubsectionKey, false");
  }
}
```

- In repository adapter :

```java
package infrastructure;

@Repository
public class DataRepositoryImpl implements DataRepository {
  private final RequestContext requestContext;
  private final RestTemplate restTemplate;

  @Override
  public Data getData(idData) {
    var withSubsection = requestContext.getByKey(RequestContext.withSubsectionKey);
    // Use restTemplate to call external api    
    ...
  }
}
```

Note : we are doing this in a request scope, as we needed to condition by request. We can change scope if necessary.

# Using Aspect (use of ThreadLocal)

Let's say that instead of relaying on @RequestScope, we can relay on thread context. 
In this example Adapters need to call external APIs, but extra headers will be necessary to be added for certain methods of the Adapter.
For this I'll to set a value that will be only valid during the method lifecycle and the thread that runs it.

In this example I'll do everything in the infrastructure package.

```java
package infrastructure;

@Documented
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface InjectHeader {
}
```

```java
package infrastructure;

@Component
public class HeaderContext { // As what we need is a Singleton, other way to do it is to remove @Component and turn header variable into static
  private final ThreadLocal<String> header = new ThreadLocal<>();

  public void set(String headerValue) {
      header.set(headerValue);
  }

  public String get() {
      return header.get();
  }

  public void clear() {
      header.remove();
  }
}
```

```java
package infrastructure;

@Aspect
@Component
public class HeaderContextAspect {
  private final HeaderContext headerContext;

  @Around("@annotation(InjectHeader)")
  void setHeader() {
    headerContext.set("headerValue");
    try {
        return joinPoint.proceed();
    } finally {
        headerContext.clear();
    }
  }
}
```

```java
package infrastructure;

@Component
public class DataAdapter implements DataPort {
  private final ApiCaller caller;

  @Override
  @InjectHeader
  public Data getData(idData) {
    var data = caller.getByUrl("fix-url");
    // Use restTemplate to call external api    
    ...
  }

  @Override
  public Data otherMethod(idData) {
    ...
  }
}

```

```java
package infrastructure;

@Component
public class ApiCaller {
  public HeaderContext headerContext;

  public Data getByUrl(String url) {
    var headerValue = headerContext.get();
    var headerKey = "X-Header-Example";
    // call url with header
    ...
  }
}
```
