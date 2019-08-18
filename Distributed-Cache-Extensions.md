## Distributed Cache Helpers and Extensions powered by [MessagePack](https://github.com/neuecc/MessagePack-CSharp)  

This library fills in the gaps of not-implemented methods of [IDistributed-Cache](https://github.com/aspnet/Extensions/blob/master/src/Caching/Abstractions/src/IDistributedCache.cs) in ASP.NET Core caching library.

[IDistributed-Cache](https://github.com/aspnet/Extensions/blob/master/src/Caching/Abstractions/src/IDistributedCache.cs) gets and sets arrays of the byte as a basic data structure and for converting all kinds of other data-types (to and from bytes) we use [MessagePack](https://github.com/neuecc/MessagePack-CSharp) 

> The extremely fast [MessagePack](http://msgpack.org/) serializer for C#. It is 10x faster than [MsgPack-Cli](https://github.com/msgpack/msgpack-cli) and outperforms other C# serializers. MessagePack for C# also ships with built-in support for LZ4 compression - an extremely fast compression algorithm. Performance is important, particularly in applications like game development, distributed computing, microservice architecture, and caching.  
