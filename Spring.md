## annotations

* @SpringBootApplication  contains -> @SpringBootConfiguration @EnableAutoConfiguration, @ComponentScan
* @SpringBootApplication(scanBasePackages="com.*")
* @SpringBootConfiguration is alias for @Configuration, it tells spring boot application to make file bootable, and load additional beans/customized configuration from this file.
* @EnableAutoConfiguration will load all @AutoConfiguration classes, like DataSoruce will be automatically loaded by this configuration if either SpringDataJPA or Springboot JDBC stater depedency will be added to POM file. There is @Condition attribute on all @Autoconfiguration classes if that matches then only Configuration will be laoded.
* BeanScopes are: singleton, prototype, request, session, application, websocket.
* if a prototype bean will be autowired in singleton bean it will be initialized as singlton for that class.
* To initialize as prototype you can use applicationContext.getBean(""), @Lookup (it will create proxy to intialze bean as prototype, method could return null), ObjectFactory<HelloBean> hello = ObjectFactory.getObject()
* You can create your own scope. like threadlocal scope for bean by implementing Scope interface, overriding its method and registering it to application context
* you can access application properties by @Value(${abc.xyz}), by Autowiring spring Enviroment or @ConfigurationProperties("spring.datasource.*")
* @PreDestroy and @PostConstruct called in side a bean and will be triggered just before destroying or initializing bean.
* BranPostProcessor interface is having methods postProcessBeforeInitialization and postProcessAfterInitialization, both are called on application context intialization and not for each bean initialization.
* @RestController v/s @Controller -> Controller is implementing Component annotation where RestController implements Controller and @ResponseBody, 

```
@Controller
@ResponseBody
public @interface RestController


// if @Controller then 
//will look for welcome.html
@GetMapping("/hello")
    public String main(Model model) {
             return "welcome";
}
// wiil return string
 @GetMapping("/hello")
 @ResponseBody
    public String main(Model model) {
             return "welcome";
}

// will return string
 @GetMapping("/hello")
    public ResponseEntity<String> main(Model model) {
             return ResponseEntity.of(Optional.of("welcome"));
    }
```

```
@PostMapping("/employees")
ResponseEntoity<Employee> newEmployee(@RequestBody Employee newEmployee) {
return ResponseEntity.status(HttpStatus.CREATED).
                header("hheader","hello").
                body("hello");
}

@GetMapping("/employees/{id}")
Employee one(@PathVariable Long id)



```
* global exception handling
```
@RestControllerAdvice
class EmployeeNotFoundAdvice {

  @ExceptionHandler(EmployeeNotFoundException.class)
  @ResponseStatus(HttpStatus.NOT_FOUND)
  String employeeNotFoundHandler(EmployeeNotFoundException ex) {
    return ex.getMessage();
  }

```

* specify API version

```
in urls:

@GetMapping(value = "/{version}/users", version = "1.0")
public List<User> findAllv1() {
    return userRepository.findAll();
}
@GetMapping(value = "/users", version = "2.0")
public List<UserDTOv2> getUsersV2() {
    return userRepository.findAll()
        .stream()
        .map(userMapper::toV2)
        .collect(Collectors.toList());
}

// version control configuration

@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        configurer
                // Choose ONE of these approaches (they cannot be mixed)
                //.usePathSegment(1)                              // Path-based: /api/v1/users
                //.useRequestHeader("X-API-Version")              // Header-based
                //.useQueryParam("version")                       // Query parameter-based
                .useMediaTypeParameter(MediaType.APPLICATION_JSON, "version")  // Media type
                .addSupportedVersions("1.0","2.0")
                .setDefaultVersion("1.0")
                .setVersionParser(new ApiVersionParser());
    }
}
// if version in path
.usePathSegment(1)  // Index of the path segment containing version // example GET /api/v1/users  # Version 1
spring.mvc.apiversion.use.path-segment=1 // in property file

// if version defined in X-API-Version
configurer.useRequestHeader("X-API-Version"); // in java, 

request example 
"GET /api/users 
X-API-Version: 2.0"
spring.mvc.apiversion.use.header=X-API-Version // in property file

// 

// in query 
configurer.useQueryParam("version"); // ?version=1
spring.mvc.apiversion.use.query-parameter=version

public List<UserDTOv1> listUsersV1(@RequestParam String version)

// media type
@GetMapping(value = "/users/media", version = "1.0", produces = "application/json")
public List<UserDTOv1> getUsersMediaV1()

configurer.useMediaTypeParameter(MediaType.APPLICATION_JSON, "version");
spring.mvc.apiversion.use.media-type-parameter[application/json]=version

Example
"
GET /api/users/media
Accept: application/json;version=2.0"



```
#### SpringBoot Rest clients
* RestTemplate
* @FeignClient - declarative rest client, part of spring cloud starter project (spring-cloud-starter-openfeign), requires to add @EnableFeignClients on main class and @FeignClient on client class
* RestClient (Advance Rest Client)
* WebClient 

```
public String callHello() {

        SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
        factory.setConnectTimeout(Duration.ofSeconds(1L)); // Connection timeout
        factory.setReadTimeout(Duration.ofSeconds(5L));    // Response (read) timeout

        RestClient client = RestClient.builder()
                .requestFactory(factory)
                .build();

        return  client.get()
                .uri(uriBuilder -> uriBuilder
                        .path("/" + "123")
                        .queryParam("param1", "value1")
                        .queryParam("param2", "value2")
                        .build())
                .header("Content-Type", "application/json")
                .retrieve()
                .onStatus(status -> status.value() == HttpStatus.BAD_REQUEST.value(), (request, response) -> {
                    // You can log the error, read the response body, and throw a specific exception
                    throw new RuntimeException("Client error: " + response.getStatusCode());
                })
                .body(String.class);

    }
```

```
https://cloud.spring.io/spring-cloud-netflix/multi/multi_spring-cloud-feign.html
```

* Rest Controller Advice 
```
@RestControllerAdivce
class adivce{

@ExceptionHandler(Exception.class)
public ProblemDetail handleException(Exception ex){
return ProblemDetail.forStatusDetail(HttpStatusCode.INTERNAL_SERVER_ERROR, e.getMessage())
}
```

* BeanValidation : add depedency spring-boot-starter-validation
* inbuilt properties validation @NotNull(message="error message"), @NotBlank(message="error message"), @Min(100,message="error message"), Max(1000, message="errormessage")
* Exception can be handle by rest controller advice by handling exception MethodArgumentNotValidException.

* Custom Bean Validation
```
// defining annotation interface and mention validator class

@Constraint(validatedBy = CorrectPhoneValidator.class)
@Target({ElementType.PARAMETER, ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface CorrectNumber {

    String message() default "Invalid phone number.";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};

}

// implement validator class by implement ConstraintValidator
public class CorrectPhoneValidator implements ConstraintValidator<CorrectNumber, String> {

    private final Logger log = LoggerFactory.getLogger(CorrectPhoneValidator.class);

    @Override
    public boolean isValid(String phoneNumber, ConstraintValidatorContext constraintValidatorContext) {

// use it like bellow
@CorrectNumber
private String phoneNumber;

```

* Spring Profile: 

```
bellow command will activate profile and will load external configuration
java -jar myapp.jar --spring.profiles.active=prod --spring.config.location=file:/path/to/external-config.properties

you can also activate profile by mentioning it in applcation.properties file
```
* profile specific configuration

```
application-dev.properties or application-dev.yml
application-prod.properties or application-prod.yml
application-test.properties or application-test.yml
```
```
@Profile("prod")
@Configuration
public class ProdDataSourceConfig {

    @Bean
    public DataSource dataSource() {
        // Create a data source for production (e.g., MySQL)
        return new MysqlDataSource();
    }
}
```

* JPA is specification, Hibernate is its implementation, SpringDataJPA is abstraction on top of JPA and that uses Hibernate as JPA provider
* For SQL query you have to use nativeQuery=true in @Query
* Specification interface is used to create dynamic where clause, and can be pass to findAll method.
* Projection is used to featch specific fields rather than complete object
* Optimistic Locking Failure -> optimistic lock can be aquired by defining version property in Entity using annotion @Version. after adding this if two thread will try to access same row/emtity and will modify thier value then prgram will throw error.
* N+1 problem can be solved by setting fetch mode to eager or use join query in JPQL
```
 @OneToMany(mappedBy = "order", fetch = FetchType.EAGER)
    private Set<OrderItem> items = new HashSet<>();
```
* pagination can be achieve by bellow code

```
List<User> users = entityManager.createQuery("SELECT u FROM User u", User.class)
    .setFirstResult(pageNumber * pageSize)
    .setMaxResults(pageSize)
    .getResultList();
```

* QBE - Query By Example

```
public interface PersonRepository extends JpaRepository<Person, Long> {
    // JpaRepository provides methods like findAll(Example<S> example)
}

```
* Probe/Prob Entity: An actual instance of the domain object with the fields populated that you want to use as criteria for the search. Null fields are ignored by default. Primitive types, however, are always included unless explicitly ignored.

```
Person person = new Person();
person.setFirstName("Jon");
person.setLastName("Snow");
```
* Create an ExampleMatcher (Optional): Configure how the fields should be matched. If omitted, default matching (exact match, ignore nulls, store-specific string matching) is used.

```
ExampleMatcher matcher = ExampleMatcher.matching()
    .withMatcher("firstName", ExampleMatcher.GenericPropertyMatchers.startsWith())
    .withMatcher("lastName", ExampleMatcher.GenericPropertyMatchers.endsWith().ignoreCase());
// Use matchingAny() to create OR queries, default is matchingAll() (AND).

```
* Example: Consists of the probe and the ExampleMatcher. This immutable object is used to create the final query
```
Example<Person> example = Example.of(person, matcher);

List<Person> foundPersons = personRepository.findAll(example);
```
* Limitations it can not cover coplex inner queries

* Projections - used to get selective fields rather than complete object

```
public interface UserSummaryProjection {
    String getFirstName();
    String getEmail();
    int getOrderCount();
}

// using projection object
public interface UserRepository extends JpaRepository<User, Long> {
    @Query("SELECT u.firstName as firstName, u.email as email, COUNT(o) as orderCount " +
           "FROM User u LEFT JOIN u.orders o GROUP BY u")
    List<UserSummaryProjection> findUserSummaries();
}
```

### junit

```
@ExtendWith(MockitoExtension.class) - to add mockito
@Mock - to mock any depedencies
@InjectMocks - to mock depedencies of mock class
Mockito.when(method calling).thenReturn("value")

@WebMvcTest(ProductController.class) to create test class of controller
@MockBean to mock depedency and final code

when(productService.getMsg()).thenReturn(expected); // Mockito
        mockMvc.perform(get("/products"))
               .andExpect(status().isOk())
               .andExpect(content().string(expected));

```

