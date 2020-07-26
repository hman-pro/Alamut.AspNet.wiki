## API-Exception-Handler-Middleware provides a global exception handling for API Actions
It Helps you to globally cache APIs or Ajax-call exception and create a custom message for them.


### How to use it: 
add the middleware to the Startup Configure method:   
```csharp
app.UseApiExceptionHandler(new ApiExceptionHandlerOptions());
```

Consider that in some scenarios you need to use multiple _Exception Handler Middleware_; In that case, use `ApiExceptionHandler` after other Middlewares:  
```csharp
app.UseExceptionHandler("/Error");  
app.UseApiExceptionHandler(new ApiExceptionHandlerOptions());  
```

### How does it work:  
By default, `ApiExceptionHandlerMiddleware` Handles all exception and produces [Result](https://github.com/SorenZ/Alamut.Abstractions/blob/master/src/Alamut.Abstractions/Structure/Result.cs) object with the content-type of `application/json`.   
The result would be something like this:  
```json
{
  "succeed": false,
  "message": "customized error",
  "statusCode": 500
}
```  

### ApiExceptionHandlerOptions:  
**HandleAjaxCallOnly**
* by default it's `false`
* if its set to `true`, handles only requests that produced by `XMLHttpRequest` (ajax-call) 
  
setting:
```csharp
app.UseApiExceptionHandler(new ApiExceptionHandlerOptions
{
    HandleAjaxCallOnly = true
});
```  

**ResultBuilder**   
* it gives you the ability to change the result that produced from `Exception` object.  

default settings:
```csharp
public Func<Exception, object> ResultBuilder { get; set; } =
    ex => new Result
    {
        Succeed = false,
        Message = ex.Message,
        StatusCode = 500,
    };
```

sample (for fluent validation exceptions):   
```csharp
app.UseApiExceptionHandler(new ApiExceptionHandlerOptions()
{
    HandleAjaxCallOnly = true,
    ResultBuilder = ex =>
    {
        if (ex is ValidationException fve)
        {
            return new Result
            {
                Succeed = false,
                StatusCode = 500,
                Message = fve.Errors.Select(s => s.ErrorMessage).Aggregate((a, b) => $"{a}, {b}")
            };
        }
        else
        {
            return // anonymous type
            {
                succeed = false,
                message = ex.Message,
                statusCode = 500,
            };
        }

    }
});
```

