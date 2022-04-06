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
   Be default spring beans are eager loading, load or create the bean on-demand only using this annotation  

 

     