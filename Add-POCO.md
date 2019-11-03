## Inject a strong-typed object (like configuration) from setting to the `ServiceCollection`  

### How to Use  
consider you have a `Foo` entry in your [appsettings.json](https://github.com/SorenZ/Alamut.AspNet/blob/master/test/Alamut.AspNet.Sut/appsettings.json)
```js
"Foo" : {
    "Bar" : "Bar-Value"
  }
```  

and strong typed POCO which holds your configuration
```csharp
public class Foo
{
    public string Bar { get; set; }
}
```

now you cand bind and inject it (as Singleton) with this extension:  
```csharp
public class Startup
    {
        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
        }

        public IConfiguration Configuration { get; }
        public void ConfigureServices(IServiceCollection services)
        {

            services.AddPoco<Foo>(Configuration);

        }
    }
```






