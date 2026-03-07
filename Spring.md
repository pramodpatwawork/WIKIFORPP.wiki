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
