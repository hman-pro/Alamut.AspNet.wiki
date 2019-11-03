# Access current user information 
_There are times when in the heart of your codebase you need a piece of information about current user (userId, userIp, ...).  
This library makes it easy for you._

provided information by [IUserInfo](https://github.com/SorenZ/Alamut.Abstractions/blob/master/src/Alamut.Abstractions/Principal/IUserInfo.cs):
* UserName
* UserId
* GetClientIpAddress
* UserAgent
* Name (user full-name)
* GivenName (user friendly-name) 
* UserAgent (for current request)
* RequestPath (for current request)
* RequestQueryString (for current request)
* RequestMethod (cor current request)

## Setting up
Reference DI extension package:  
`dotnet add package Alamut.AspNet.DependencyInjection`

Dependency Injection registration:
```csharp
services.AddUserInfo();
```
## Usage
In order to use it in Domain or Application Layer first reference the interface:  
`dotnet add package Alamut.Abstractions`

and inject it wherever you need that information: 
```csharp
public class FooService
    {
        private readonly IUserInfo _userInfo;

        public FooService(IUserInfo userInfo)
        {
            _userInfo = userInfo;
        }

        public string GetUserId() => _userInfo.UserId;
    }
```




