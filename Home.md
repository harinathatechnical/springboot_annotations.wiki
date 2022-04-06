# @SpringBootApplication 

    this is the combination of @ComponentScan, @Configuration and @EnableAutoConfiguration 

# @EnableAutoConfiguration    
   
   This automatically configures the spring application based on the jar dependency added in pom.xml 
# @ComponentScan 
    Scan the beans to be visible to the IOC container, we can provide the base package or base package class

# @Configuration
    We use this annotation for a java-based configuration where we can define the bean definition inside this class so spring IOC can load it. 
# Stereotype annotations 
   @Component is the parent for the below 3 annotations
## @Component 
## @Service
## @Repositoty
## @Controller / @RestController 
   use the above one to identify the class purpose like its service, repository class 

# Spring Core Annotations 
## @Configuration, @Bean 
    Use these two annotations with Java-based configuration, when the class is annotated with @Configuration then IOC identity that class is the source of the beans.
## @Autowired
   inform the spring boot to inject the bean in the current class 
## @Qualifier 
   if the interface has more than one implementation then we get the error that has more than one bean found 
   use this annotation to specify which bean we need to inject
## @Primary
   use this annotation to use the bean which will load with priority if more than one implementation exists.
   If we have multiple data sources, we can specify the primary source as MySQL or Oracle 
## @Lazy
   Be default spring beans are eager to load, load or create the bean on-demand only using this annotation. When we use this lazy bean with autowire that time it initiates the bean.
  
## @Value
    Read the values from the application properties file.
## @PropertySource
    Default spring loads the properties from the application properties file, but if we want to load the properties from the custom properties file, we need to use this annotation with the file name.
## @ConfigurationProperties
   list of properties into the single POJO class, need to provide the prefix which is unique for all the properties 
## @Profile 
   we use this annotation when we want to load some configuration specific to the environment 
## @Scope 
   Indicates the scope of the bean

# REST API Annotations 
## @Restcontroller 
    With this annotation, we define the class as exposing the endpoints 
## @RequestMapping 
    which HTTP method we want to expose. the below annotations @GetMapping, @PostMapping , @PutMapping , @DeleteMapping  derived from this annotations 
## @GetMapping
## @PostMapping 
## @PutMapping
## @DeleteMapping 

## @RequestBody
   it automatically deserializes the body of the HTTP request to DTO or POJO class
## @PathVariable 
    Read the path variable of the URL.
## @RequestParam 
    Read the query param values from the URL.

## @ControllerAdvice & @ExceptionHandler 
   When the exception throw the spring boot application search for the class which annotates the @ControllerAdvice or @RestControllerAdvice, once found that it delates to the class just to match the annotation/exception class 

# Spring Data JPA Annotations 
## @Enity
   Telling the JPA this class used for DB operations
## @Table
## @Id   
## @Column 

## @Transactional 
    Rollback the transaction in any failure 



 

     