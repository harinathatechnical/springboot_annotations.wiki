# Bean Validation 
## @NotNull 
    the fields will not be null if null gives the error message 
## @Email
   email format validation
## @Pattern 
    Provide the regex to validate the format.
## @Min & @Max
   provide the min and max 
## @NotBlank 
    its combination of @NotNull and @NotEmpty
## @Valid 
    Use the controller to inform the spring to validate the POJO with the above annotations.

# Exception Handler
## @ExceptionHandler 
    Use this to redirect the exception to this annotated method.
