## Distributed Cache Helpers and Extensions powered by [MessagePack](https://github.com/neuecc/MessagePack-CSharp)  

This library fills in the gaps of not-implemented methods of [IDistributed-Cache](https://github.com/aspnet/Extensions/blob/master/src/Caching/Abstractions/src/IDistributedCache.cs) in ASP.NET Core caching library.

[IDistributed-Cache](https://github.com/aspnet/Extensions/blob/master/src/Caching/Abstractions/src/IDistributedCache.cs) gets and sets arrays of the byte as a basic data structure and for converting all kinds of other data-types (to and from bytes) we use [MessagePack](https://github.com/neuecc/MessagePack-CSharp) (for object data-type) and [BitConverter](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter?view=netcore-2.2) (for primitive data-types).

> The extremely fast [MessagePack](http://msgpack.org/) serializer for C#. It is 10x faster than [MsgPack-Cli](https://github.com/msgpack/msgpack-cli) and outperforms other C# serializers. MessagePack for C# also ships with built-in support for LZ4 compression - an extremely fast compression algorithm. Performance is important, particularly in applications like game development, distributed computing, microservice architecture, and caching.  

***

### [Distributed Cache Value Type Extensions](https://github.com/SorenZ/Alamut.AspNet/blob/master/src/Alamut.AspNet/Caching/DistributedCacheValueTypeExtensions.cs)  

Provides extension methods to set and get primitive data-types (powered by [BitConverter](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter?view=netcore-2.2))  
support types:
* bool
* string
* char
* double
* short
* int
* long
* float
* ushort
* uint
* ulong 
* DateTime

**Samples:**
```csharp
// arrange 
var key = "foo-bool";
var expected = true;

// act
await _cache.SetAsync(key, expected, new DistributedCacheEntryOptions());
var actual = await _cache.GetBoolAsync(key);

// assert 
Assert.Equal(expected, actual);
```
[comprehensive samples](https://github.com/SorenZ/Alamut.AspNet/blob/master/test/Alamut.AspNet.Test/DistributedCacheValueTypeExtensionsTest.cs)


***


### [Distributed Cache Object Type Extensions](https://github.com/SorenZ/Alamut.AspNet/blob/master/src/Alamut.AspNet/Caching/DistributedCacheRefTypeExtensions.cs)  

Provides extension methods to set and get object data-type
methods:
* void Set<T>
* T Get<T>
* Task SetAsync<T>
* Task<T> GetAsync<T>
* bool TryGet<T>
* Task<(bool exist, T returnValue)> TryGetAsync<T>

**Samples:**

```csharp
// arrange
const string key = "basic-test";
var expected = new RefTypeObject
{
    foo = 1,
    bar = "test", 
    Created = DateTime.UtcNow
};

_session.Set(key, expected);

// act
var actual = _session.Get<RefTypeObject>(key);

// assert
Assert.Equal(expected, actual);
```  
