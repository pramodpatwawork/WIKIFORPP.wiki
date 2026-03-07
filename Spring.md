## annotations

* @SpringBootApplication  contains -> @SpringBootConfiguration @EnableAutoConfiguration, @ComponentScan
* @SpringBootApplication(scanBasePackages="com.*")
* @SpringBootConfiguration is alias for @Configuration, it tells spring boot application to make file bootable, and load additional beans/customized configuration from this file.
* @EnableAutoConfiguration will load all @AutoConfiguration classes, like DataSoruce will be automatically loaded by this configuration if either SpringDataJPA or Springboot JDBC stater depedency will be added to POM file. There is @Condition attribute on all @Autoconfiguration classes if that matches then only Configuration will be laoded.