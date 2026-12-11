# Spring Boot API Response and Global Exception Handling

A reusable guide and starter template for Spring Boot REST APIs.

> **Baseline:** Spring Boot 3.x, Spring Framework 6.x, Java 17+, and
> `jakarta.*` validation APIs. The ideas also apply to newer versions,
> but check imports and framework-specific exception types if your
> project uses a different version.

------------------------------------------------------------------------

## 1. Why create an `ApiResponse` DTO?

An API response is the message your backend sends back to its client
(for example, a frontend, mobile app, or another service).

Without a shared response format, different endpoints may return
completely different JSON structures:

``` json
{
  "id": 12,
  "name": "Alice"
}
```

Another endpoint might return:

``` json
{
  "message": "User created"
}
```

And an error endpoint might return:

``` json
{
  "timestamp": "2026-12-11T10:30:00Z",
  "status": 404,
  "error": "Not Found"
}
```

This makes client-side code harder to write because the client must
understand many response formats.

An `ApiResponse<T>` DTO gives your API a consistent structure for both
success and failure responses.

### Main benefits

1.  **Consistency:** Every endpoint follows the same response contract.
2.  **Simpler frontend integration:** The client knows where to find the
    success flag, message, data, and errors.
3.  **Centralized error format:** Exceptions can be converted into the
    same structure in one place.
4.  **Maintainability:** If you change the response structure, you
    update one DTO rather than every controller.
5.  **Clear separation:** The DTO represents the API response; it is not
    your database entity.

### Example success response

``` json
{
  "success": true,
  "message": "User retrieved successfully",
  "data": {
    "id": 12,
    "name": "Alice"
  },
  "errors": [],
  "timestamp": "2026-12-11T10:30:00Z",
  "path": "/api/users/12"
}
```

### Example error response

``` json
{
  "success": false,
  "message": "Validation failed",
  "data": null,
  "errors": [
    {
      "field": "email",
      "message": "must be a well-formed email address"
    }
  ],
  "timestamp": "2026-12-11T10:31:00Z",
  "path": "/api/users"
}
```

**Important:** The `success` property is application-level information.
The actual HTTP status code must still be correct. For example, return
HTTP `404 Not Found` for a missing resource, not HTTP `200 OK` with
`"success": false`.

------------------------------------------------------------------------

## 2. Why create a `GlobalExceptionHandler`?

An exception is an event that interrupts the normal execution of your
code. It may happen because a user sends invalid input, a requested
record does not exist, a database constraint is violated, or an
unexpected bug occurs.

You could handle exceptions inside every controller method:

``` java
@GetMapping("/{id}")
public ResponseEntity<?> getUser(@PathVariable Long id) {
    try {
        UserDto user = userService.getUser(id);
        return ResponseEntity.ok(user);
    } catch (UserNotFoundException ex) {
        // Build a 404 response
    } catch (Exception ex) {
        // Build a 500 response
    }
}
```

But repeating this in every endpoint creates duplicated code and makes
controllers harder to read.

Spring provides:

-   `@RestControllerAdvice`: a class that applies controller advice
    globally and writes response bodies.
-   `@ExceptionHandler`: a method that handles a particular exception
    type.

A global handler catches exceptions that escape controller execution and
converts them into appropriate HTTP responses.

### Main benefits

1.  **One central place:** Handle common exceptions across the
    application.
2.  **Cleaner controllers and services:** Business code focuses on
    business operations, not repeated error-response construction.
3.  **Consistent errors:** All handled exceptions use the same
    `ApiResponse` format.
4.  **Correct HTTP status codes:** Each known failure can map to a
    meaningful status.
5.  **Safer messages:** Internal database or implementation details do
    not have to be exposed to clients.

### Typical request flow

1.  A client sends an HTTP request.
2.  Spring routes it to a controller.
3.  The controller calls a service.
4.  The service may call a repository.
5.  An exception occurs and is not handled locally.
6.  Spring looks for a matching exception handler.
7.  `GlobalExceptionHandler` creates an `ApiResponse`.
8.  The client receives the response with the appropriate HTTP status.

`@RestControllerAdvice` does not magically catch every failure in the
entire application. For example, exceptions raised in Spring Security's
filter chain may happen before a controller is called. Authentication
and access-denied failures often need a `AuthenticationEntryPoint` and
`AccessDeniedHandler` in the security configuration.

------------------------------------------------------------------------

## 3. Common exception types in Spring Boot projects

The exact exceptions depend on the libraries and features you use. These
are common examples, not a list that every project must handle.

### A. Request and input exceptions

  ----------------------------------------------------------------------------------------------
  Exception                                   Typical cause                   Common HTTP status
  ------------------------------------------- --------------------- ----------------------------
  `MethodArgumentNotValidException`           A request DTO                                  400
                                              annotated with        
                                              `@Valid` fails        
                                              validation            

  `ConstraintViolationException`              Validation fails on                            400
                                              method parameters or  
                                              constrained values    

  `HttpMessageNotReadableException`           Invalid JSON,                                  400
                                              malformed body, or    
                                              incompatible JSON     
                                              value                 

  `MethodArgumentTypeMismatchException`       A path or query                                400
                                              parameter cannot be   
                                              converted to the      
                                              expected type         

  `MissingServletRequestParameterException`   A required query                               400
                                              parameter is missing  

  `HttpRequestMethodNotSupportedException`    The endpoint does not                          405
                                              support the HTTP      
                                              method used           

  `HttpMediaTypeNotSupportedException`        The request uses an                            415
                                              unsupported content   
                                              type                  
  ----------------------------------------------------------------------------------------------

### B. Resource and database exceptions

  ----------------------------------------------------------------------------------------
  Exception                             Typical cause                   Common HTTP status
  ------------------------------------- --------------------- ----------------------------
  `EntityNotFoundException`             A JPA entity lookup                            404
                                        or operation cannot   
                                        find the expected     
                                        entity                

  `EmptyResultDataAccessException`      A data-access                404, depending on the
                                        operation expected a                     operation
                                        row but found none    

  `NoResourceFoundException`            Spring MVC cannot                              404
                                        find the requested    
                                        static/resource path  
                                        (Spring Framework     
                                        6.1+)                 

  `DataIntegrityViolationException`     A database constraint    409, when it represents a
                                        is violated, such as               client conflict
                                        a unique or           
                                        foreign-key           
                                        constraint            

  `DuplicateKeyException`               An insert/update                               409
                                        violates a unique key 
                                        or primary-key        
                                        constraint            

  `OptimisticLockingFailureException`   Concurrent updates                             409
                                        conflict with an      
                                        optimistic-locking    
                                        check                 
  ----------------------------------------------------------------------------------------

Database exceptions should be translated carefully. A constraint
violation might mean a duplicate email, an invalid relationship, or a
server-side data problem. Do not assume every database error is the
client's fault.

### C. Security exceptions

  ------------------------------------------------------------------------------
  Exception                   Typical cause                   Common HTTP status
  --------------------------- --------------------- ----------------------------
  `AccessDeniedException`     An authenticated user                          403
                              lacks permission      

  `AuthenticationException`   Authentication fails                           401
                              or is missing         
  ------------------------------------------------------------------------------

**Security note:** These exceptions are frequently handled by Spring
Security filters, not by `@RestControllerAdvice`. Configure an
`AuthenticationEntryPoint` for 401 responses and an
`AccessDeniedHandler` for 403 responses when using Spring Security. Make
those handlers return the same JSON response contract if consistency is
required.

### D. General Spring and application exceptions

  -------------------------------------------------------------------------------
  Exception                    Typical cause                   Common HTTP status
  ---------------------------- --------------------- ----------------------------
  `ResponseStatusException`    Application code             Its configured status
                               deliberately throws   
                               an exception with an  
                               HTTP status           

  `IllegalArgumentException`   A method receives an   400 only when it represents
                               argument that                 invalid client input
                               violates its contract 

  `IllegalStateException`      An operation is            Depends on the meaning;
                               attempted when the                often 409 or 500
                               object/application is 
                               in an invalid state   

  `RuntimeException` /         An unexpected or                               500
  `Exception`                  unclassified failure  
  -------------------------------------------------------------------------------

Do not map every `IllegalArgumentException` to 400 automatically if it
can also be caused by a programming bug. Prefer specific custom
exceptions when the meaning matters.

------------------------------------------------------------------------

## 4. How to discover exceptions for each feature

Do not try to guess every possible exception before implementing a
feature. Instead, inspect the feature's request flow and ask yourself
the questions below.

A useful way to think is:

**Request → Controller → Validation → Service → Repository → Database /
External service**

At every step, ask what can fail, why it can fail, and whether the
failure is caused by the client, the current application state, or the
server.

### A. Questions to ask for every feature

#### 1. Request and controller questions

-   Can the client omit a required path variable or query parameter?
-   Can a parameter have the wrong type, such as sending `"abc"` where a
    `Long` is expected?
-   Can the request body be missing, empty, malformed, or invalid JSON?
-   Can the client send an unsupported HTTP method?
-   Can the client send an unsupported `Content-Type`?
-   Does the endpoint use `@Valid` or `@Validated`?
-   What happens if a required header is missing?

Possible exceptions include:

-   `HttpMessageNotReadableException`
-   `MethodArgumentNotValidException`
-   `ConstraintViolationException`
-   `MethodArgumentTypeMismatchException`
-   `MissingServletRequestParameterException`
-   `HttpRequestMethodNotSupportedException`
-   `HttpMediaTypeNotSupportedException`

#### 2. Validation and business-rule questions

-   Which fields are required?
-   What are the allowed minimum and maximum values?
-   Must a string follow a format, such as email or phone number?
-   Must two fields match each other?
-   Is a value valid only under certain business conditions?
-   Can the request be syntactically valid but still violate a business
    rule?
-   Should a failure be represented by a built-in exception or a custom
    exception?

Possible exceptions:

-   `MethodArgumentNotValidException` for invalid request DTO fields.
-   `ConstraintViolationException` for method-level validation.
-   Custom exceptions such as `InvalidOrderStateException` or
    `InsufficientBalanceException`.

#### 3. Service-layer questions

-   Does the feature require an existing user, product, order, or other
    resource?
-   What if that resource does not exist?
-   Can the current resource state prevent the operation?
-   Can the user perform this action more than once?
-   Can two requests try to update the same resource at the same time?
-   Can the operation violate a business rule?
-   Does the service call another service that can fail?

Possible exceptions:

-   `EntityNotFoundException` or a custom `UserNotFoundException`.
-   `IllegalStateException` where appropriate.
-   `OptimisticLockingFailureException`.
-   Custom business exceptions.

#### 4. Repository and database questions

-   Does the operation assume that a record exists?
-   Is a field unique, such as email, username, or product code?
-   Can a foreign-key relationship be invalid?
-   Can a `NOT NULL`, `CHECK`, or unique constraint be violated?
-   Can deleting this record fail because another record references it?
-   Can the query return no result?
-   Can the query unexpectedly return more than one result?
-   Can concurrent requests cause a locking or integrity conflict?

Possible exceptions:

-   `DataIntegrityViolationException`
-   `DuplicateKeyException`
-   `EmptyResultDataAccessException`
-   `IncorrectResultSizeDataAccessException`
-   `OptimisticLockingFailureException`
-   JPA-related exceptions

#### 5. Authentication and authorization questions

-   Must the user be logged in?
-   What if the token is missing, invalid, or expired?
-   Does the user have the required role or authority?
-   Can a user try to access another user's resource?
-   Should the response be 401 or 403?

Possible exceptions:

-   `AuthenticationException`
-   `AccessDeniedException`

Remember that Spring Security often handles these before the request
reaches your controller advice.

#### 6. External-service questions

-   Does this feature call a payment, email, shipping, or other external
    API?
-   What if the external service is unavailable?
-   What if it responds too slowly?
-   What if it returns an error status?
-   What if the response body is invalid or incomplete?
-   Can retrying the request create a duplicate operation?
-   Should the client receive a 502, 503, or 504 response?

Possible exceptions depend on the HTTP client you use, such as
`RestClient`, `RestTemplate`, or `WebClient`. Create
application-specific exceptions such as `PaymentProviderException`
rather than exposing low-level client exceptions directly.

### B. A practical feature checklist

Before considering a feature complete, write down its failure cases:

``` text
Feature: Create Product

[ ] Request body is missing or malformed.
[ ] Required fields are missing.
[ ] Name is too long.
[ ] Price is zero or negative.
[ ] Category does not exist.
[ ] Product code already exists.
[ ] Current user is not authorized.
[ ] Database is unavailable.
[ ] An unexpected server error occurs.
```

Then classify each case:

  --------------------------------------------------------------------------------------
  Failure case          Exception / handling                                 HTTP status
  --------------------- ----------------------------------- ----------------------------
  Invalid JSON          `HttpMessageNotReadableException`                            400

  Invalid fields        `MethodArgumentNotValidException`                            400

  Invalid price         `InvalidProductPriceException`                        400 or 422
  business rule         (custom)                            

  Category not found    `CategoryNotFoundException`                                  404
                        (custom)                            

  Duplicate product     `DataIntegrityViolationException`                            409
  code                  translated to a safe conflict       
                        response, or a custom exception     

  User lacks permission Security configuration /                                     403
                        `AccessDeniedHandler`               

  Unexpected failure    Fallback `Exception` handler                                 500
  --------------------------------------------------------------------------------------

The status code is a design decision. Choose it consistently and
document it. For example, some APIs use 422 for semantically invalid
input, while others use 400.

### C. How to find the real exceptions in your codebase

Use these techniques rather than relying only on memory:

1.  **Read method signatures and annotations.** Look for `@Valid`,
    `@Validated`, repository methods returning `Optional`, and methods
    that declare or throw exceptions.
2.  **Inspect the libraries you call.** Check Spring Data JPA,
    Hibernate, Spring Security, and HTTP-client documentation for the
    exceptions they can raise.
3.  **Inspect database constraints.** Unique, foreign-key, check, and
    not-null constraints create important failure cases.
4.  **Search the codebase.** Search for `throw new`, `orElseThrow`,
    `getReferenceById`, `findById`, and `@ExceptionHandler`.
5.  **Test failure scenarios.** Write tests for invalid input, missing
    resources, duplicate data, unauthorized access, and unexpected
    failures.
6.  **Check logs and stack traces during development.** The root cause
    often reveals which exception is actually thrown. Do not expose raw
    stack traces to API clients.

A useful rule: handle an exception centrally when the same response
policy applies across the application. Handle or translate it closer to
the feature when only that feature understands what the failure means.

------------------------------------------------------------------------

## 5. Reusable `ApiResponse` DTO template

Suggested package:

``` text
src/main/java/com/example/project/common/api/ApiResponse.java
```

This template uses Java 17 records. If your project uses an older Java
version, convert the record into a normal class with fields,
constructors, and getters.

``` java
package com.example.project.common.api;

import java.time.Instant;
import java.util.List;

public record ApiResponse<T>(
        boolean success,
        String message,
        T data,
        List<ApiError> errors,
        Instant timestamp,
        String path
) {

    // Represents one error, such as a validation error for a specific field.
    public record ApiError(
            String field,
            String message
    ) {}

    // Factory method for successful responses.
    public static <T> ApiResponse<T> success(String message, T data) {
        return new ApiResponse<>(
                true,
                message,
                data,
                List.of(),
                Instant.now(),
                null
        );
    }

    // Factory method for error responses without field-specific details.
    public static ApiResponse<Void> error(String message, String path) {
        return new ApiResponse<>(
                false,
                message,
                null,
                List.of(),
                Instant.now(),
                path
        );
    }

    // Factory method for errors that contain one or more details.
    public static ApiResponse<Void> error(
            String message,
            List<ApiError> errors,
            String path
    ) {
        return new ApiResponse<>(
                false,
                message,
                null,
                errors == null ? List.of() : List.copyOf(errors),
                Instant.now(),
                path
        );
    }
}
```

### Using it in a controller

``` java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<UserDto>> getUser(
            @PathVariable Long id
    ) {
        UserDto user = userService.getUserById(id);

        return ResponseEntity.ok(
                ApiResponse.success("User retrieved successfully", user)
        );
    }
}
```

You can return `ApiResponse<T>` directly, but using
`ResponseEntity<ApiResponse<T>>` is useful when you need to control the
HTTP status, headers, or other response metadata.

**Design note:** This DTO intentionally uses `null` for `data` on errors
and an empty list for `errors` on success. You can change this contract,
but keep it consistent across endpoints.

------------------------------------------------------------------------

## 6. Reusable `GlobalExceptionHandler` template

Suggested package:

``` text
src/main/java/com/example/project/common/exception/GlobalExceptionHandler.java
```

The following template handles common MVC, validation, JPA, and Spring
Data failures. Add your own custom exception handlers as your features
grow.

``` java
package com.example.project.common.exception;

import com.example.project.common.api.ApiResponse;
import jakarta.persistence.EntityNotFoundException;

import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.dao.EmptyResultDataAccessException;
import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.ResponseEntity;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.MissingServletRequestParameterException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;
import org.springframework.web.servlet.NoResourceFoundException;
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;

import java.util.List;

@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    // 1. Validation errors from @Valid request bodies.
    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex,
            HttpHeaders headers,
            HttpStatusCode status,
            WebRequest request
    ) {
        List<ApiResponse.ApiError> errors = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(error -> new ApiResponse.ApiError(
                        error.getField(),
                        error.getDefaultMessage() == null
                                ? "Invalid value"
                                : error.getDefaultMessage()
                ))
                .toList();

        ApiResponse<Void> body = ApiResponse.error(
                "Validation failed",
                errors,
                getPath(request)
        );

        return handleExceptionInternal(ex, body, headers, status, request);
    }

    // 2. Invalid JSON or a request body that cannot be read.
    @Override
    protected ResponseEntity<Object> handleHttpMessageNotReadable(
            HttpMessageNotReadableException ex,
            HttpHeaders headers,
            HttpStatusCode status,
            WebRequest request
    ) {
        ApiResponse<Void> body = ApiResponse.error(
                "Request body is missing, malformed, or contains invalid values",
                getPath(request)
        );

        return handleExceptionInternal(ex, body, headers, status, request);
    }

    // 3. A required query parameter is missing.
    @Override
    protected ResponseEntity<Object> handleMissingServletRequestParameter(
            MissingServletRequestParameterException ex,
            HttpHeaders headers,
            HttpStatusCode status,
            WebRequest request
    ) {
        ApiResponse<Void> body = ApiResponse.error(
                "Required request parameter is missing: " + ex.getParameterName(),
                getPath(request)
        );

        return handleExceptionInternal(ex, body, headers, status, request);
    }

    // 4. A path/query parameter cannot be converted to the expected Java type.
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ResponseEntity<ApiResponse<Void>> handleTypeMismatch(
            MethodArgumentTypeMismatchException ex,
            WebRequest request
    ) {
        String message = "Invalid value for parameter: " + ex.getName();

        return ResponseEntity.badRequest().body(
                ApiResponse.error(message, getPath(request))
        );
    }

    // 5. Bean Validation failures on method parameters or constrained values.
    @ExceptionHandler(jakarta.validation.ConstraintViolationException.class)
    public ResponseEntity<ApiResponse<Void>> handleConstraintViolation(
            jakarta.validation.ConstraintViolationException ex,
            WebRequest request
    ) {
        List<ApiResponse.ApiError> errors = ex.getConstraintViolations()
                .stream()
                .map(violation -> new ApiResponse.ApiError(
                        violation.getPropertyPath().toString(),
                        violation.getMessage()
                ))
                .toList();

        return ResponseEntity.badRequest().body(
                ApiResponse.error("Validation failed", errors, getPath(request))
        );
    }

    // 6. A JPA entity or expected database result was not found.
    @ExceptionHandler({
            EntityNotFoundException.class,
            EmptyResultDataAccessException.class
    })
    public ResponseEntity<ApiResponse<Void>> handleNotFound(
            RuntimeException ex,
            WebRequest request
    ) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(
                ApiResponse.error("The requested resource was not found", getPath(request))
        );
    }

    // 7. Spring MVC could not find the requested resource path (Spring 6.1+).
    @Override
    protected ResponseEntity<Object> handleNoResourceFoundException(
            NoResourceFoundException ex,
            HttpHeaders headers,
            HttpStatusCode status,
            WebRequest request
    ) {
        ApiResponse<Void> body = ApiResponse.error(
                "The requested resource was not found",
                getPath(request)
        );

        return handleExceptionInternal(ex, body, headers, status, request);
    }

    // 8. A database constraint was violated (for example, a unique constraint).
    // Do not return ex.getMessage(): it may reveal database or SQL details.
    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ApiResponse<Void>> handleDataIntegrityViolation(
            DataIntegrityViolationException ex,
            WebRequest request
    ) {
        return ResponseEntity.status(HttpStatus.CONFLICT).body(
                ApiResponse.error(
                        "The request conflicts with existing data",
                        getPath(request)
                )
        );
    }

    // 9. An optimistic-locking conflict occurred during an update.
    @ExceptionHandler(OptimisticLockingFailureException.class)
    public ResponseEntity<ApiResponse<Void>> handleOptimisticLocking(
            OptimisticLockingFailureException ex,
            WebRequest request
    ) {
        return ResponseEntity.status(HttpStatus.CONFLICT).body(
                ApiResponse.error(
                        "The resource was modified by another request. Please refresh and try again",
                        getPath(request)
                )
        );
    }

    // 10. A ResponseStatusException carries an intentional HTTP status.
    @ExceptionHandler(org.springframework.web.server.ResponseStatusException.class)
    public ResponseEntity<ApiResponse<Void>> handleResponseStatus(
            org.springframework.web.server.ResponseStatusException ex,
            WebRequest request
    ) {
        HttpStatusCode status = ex.getStatusCode();
        String message = ex.getReason() == null
                ? "Request could not be completed"
                : ex.getReason();

        return ResponseEntity.status(status).body(
                ApiResponse.error(message, getPath(request))
        );
    }

    // 11. Fallback: any exception not handled by a more specific handler.
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleUnexpectedException(
            Exception ex,
            WebRequest request
    ) {
        // Log the full exception on the server; do not expose its details to the client.
        logger.error("Unexpected application error", ex);

        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(
                ApiResponse.error(
                        "An unexpected error occurred",
                        getPath(request)
                )
        );
    }

    // Extract the request path from Spring's WebRequest.
    private String getPath(WebRequest request) {
        return request.getDescription(false).replace("uri=", "");
    }
}
```

### Why does this class extend `ResponseEntityExceptionHandler`?

`ResponseEntityExceptionHandler` already provides handling for several
standard Spring MVC exceptions. By extending it, you can override
selected methods and return your own response body.

This also means you should not add duplicate `@ExceptionHandler` methods
for the same MVC exceptions that the superclass already handles. The
template uses overrides for those cases and `@ExceptionHandler` methods
for other exception types.

### Important version note

The `handleNoResourceFoundException` override requires Spring Framework
6.1 or newer (normally Spring Boot 3.2+). If your version does not
contain `NoResourceFoundException` or this override, remove that import
and method.

If you use an older Spring Boot version, check the exact signatures of
`ResponseEntityExceptionHandler` in your version before copying the
overrides.

### Optional: add custom exceptions

For example, create a custom exception:

``` java
package com.example.project.common.exception;

public class UserNotFoundException extends RuntimeException {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

Add a handler inside `GlobalExceptionHandler`:

``` java
@ExceptionHandler(UserNotFoundException.class)
public ResponseEntity<ApiResponse<Void>> handleUserNotFound(
        UserNotFoundException ex,
        WebRequest request
) {
    return ResponseEntity.status(HttpStatus.NOT_FOUND).body(
            ApiResponse.error(ex.getMessage(), getPath(request))
    );
}
```

Then throw it from your service:

``` java
public UserDto getUserById(Long id) {
    User user = userRepository.findById(id)
            .orElseThrow(() ->
                    new UserNotFoundException("User not found with id: " + id)
            );

    return userMapper.toDto(user);
}
```

Use custom exceptions when they express a meaningful application or
business condition. You do not need to create a custom exception for
every Java or Spring exception.

------------------------------------------------------------------------

## 7. Choosing HTTP status codes

Use status codes to describe the result of the HTTP request. A useful
starting guide:

  ------------------------------------------------------------------------
                        Status Meaning               Example
  ---------------------------- --------------------- ---------------------
                        200 OK Request succeeded     Fetch or update a
                                                     resource

                   201 Created A resource was        Create a new user
                               created               

                204 No Content Request succeeded     Delete a resource
                               with no response body 

               400 Bad Request The request is        Invalid JSON or field
                               invalid               validation

              401 Unauthorized Authentication is     Missing/invalid
                               required or failed    access token

                 403 Forbidden User is authenticated Insufficient
                               but not allowed       permissions

                 404 Not Found Resource does not     User ID does not
                               exist                 exist

        405 Method Not Allowed HTTP method is        POST sent to a
                               unsupported           GET-only endpoint

                  409 Conflict Request conflicts     Duplicate unique
                               with current state or value or update
                               data                  conflict

    415 Unsupported Media Type Request content type  Unsupported
                               is unsupported        `Content-Type`

     422 Unprocessable Content Request syntax is     Business validation
                               valid but its         failure, if this is
                               instructions cannot   your API convention
                               be processed          

     500 Internal Server Error Unexpected            Unhandled programming
                               server-side failure   or infrastructure
                                                     error

               502 Bad Gateway An upstream service   External service
                               returned an invalid   integration
                               response              

       503 Service Unavailable Service is            Planned outage or
                               temporarily           overloaded dependency
                               unavailable           

           504 Gateway Timeout An upstream service   External API timeout
                               did not respond in    
                               time                  
  ------------------------------------------------------------------------

These are conventions, not automatic rules. Choose a policy that
accurately describes your API and apply it consistently.

------------------------------------------------------------------------

## 8. Important best practices

### 1. Never expose internal exception details

Avoid returning:

``` java
ApiResponse.error(ex.getMessage(), path);
```

for every exception.

An exception message may reveal SQL, table names, internal paths,
implementation details, or sensitive values.

For unexpected errors, return a generic message and log the full
exception on the server.

For expected business exceptions, a safe, intentional message is
appropriate.

### 2. Do not catch `Exception` everywhere

A broad catch block inside every service can hide failures and make
debugging harder. Let exceptions reach the global handler unless the
current layer can genuinely recover from them or translate them into a
more meaningful application exception.

### 3. Use custom exceptions for business meaning

Examples:

-   `UserNotFoundException`
-   `ProductNotFoundException`
-   `DuplicateEmailException`
-   `InsufficientBalanceException`
-   `OrderAlreadyCancelledException`
-   `InvalidOrderStateException`
-   `PaymentProviderException`

A custom exception should communicate a meaningful condition, not merely
rename a generic exception without adding clarity.

### 4. Do not confuse validation with business rules

-   **Input validation:** Is the email formatted correctly? Is the
    quantity positive?
-   **Business validation:** Is this user allowed to buy this product?
    Is the order still cancellable?

Both can reject a request, but business rules often deserve custom
exceptions and feature-specific messages.

### 5. Keep database details out of API responses

Do not expose raw SQL errors, constraint names, database hostnames, or
stack traces. Translate database failures into safe messages that make
sense to API clients.

### 6. Handle Spring Security separately when necessary

`@RestControllerAdvice` is not a replacement for Spring Security's
filter-chain error handling. Configure:

-   `AuthenticationEntryPoint` for authentication failures (usually
    401).
-   `AccessDeniedHandler` for authorization failures (usually 403).

You can use the same `ApiResponse` DTO in those components.

### 7. Test your error responses

For each feature, test at least:

-   A successful request.
-   Invalid request data.
-   A missing resource.
-   A business-rule failure.
-   An unauthorized or forbidden request, if security applies.
-   A duplicate/conflicting operation, if applicable.

Verify both the HTTP status and the JSON response structure.

### 8. Keep response design consistent, but practical

A common response DTO is useful, but do not force every response into it
if your API has a deliberate reason not to. For example, file downloads,
streaming responses, and `204 No Content` responses naturally have
different response shapes.

------------------------------------------------------------------------

## 9. A repeatable workflow for every new feature

Use this sequence whenever you build a feature:

1.  Define the endpoint and its expected success response.
2.  List every input and its validation rules.
3.  Identify the resources the feature depends on.
4.  Ask what happens if each resource is missing.
5.  List the business rules and invalid state transitions.
6.  Inspect repository operations and database constraints.
7.  Check authentication and authorization requirements.
8.  Check external dependencies and their failure modes.
9.  Choose built-in or custom exceptions for meaningful failure cases.
10. Decide the correct HTTP status and safe client-facing message.
11. Add custom handlers only when the global defaults are not enough.
12. Write tests for the failure cases.

### Final mental model

-   `ApiResponse<T>` defines **what the response looks like**.
-   `GlobalExceptionHandler` defines **how uncaught application
    exceptions become HTTP error responses**.
-   Custom exceptions define **which meaningful business or application
    failure occurred**.
-   HTTP status codes define **the result from the HTTP protocol's point
    of view**.

Keep these responsibilities separate, and your Spring Boot API will be
easier to maintain, test, and integrate with frontend applications.
