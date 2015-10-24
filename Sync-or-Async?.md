The peasy framework supports both [synchronous](https://github.com/ahanusa/Peasy.NET/wiki/The-Synchronous-Pipeline) and [asynchronous](https://github.com/ahanusa/Peasy.NET/wiki/The-Asynchronous-Pipeline) functionality.  You might wonder if your middle tier should support both, and the answer is "it depends".  

Asynchronous functionality is great if your [commands](https://github.com/ahanusa/Peasy.NET/wiki/Command) consume  [data proxies](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy) which consume data access technologies that truly support asynchronous operations.  For example, if you create a data proxy that consumes [Entity Framework (EF)](https://msdn.microsoft.com/en-us/data/ef.aspx) 6.0 or higher, supporting _async all the way_ is a great choice, as it supports true [asynchronous methods](https://msdn.microsoft.com/en-us/data/jj819165.aspx).  Additionally, creating a data proxy that consumes [System.Net.HttpClient](https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx) to interact with HTTP services can also be a great choice as it also exposes true [asynchronous methods](https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx#Anchor_4).

If you are consuming data access technologies within your data proxies that don't support asynchronous methods, you might be tempted to wrap your data access invocations within a [Task](https://msdn.microsoft.com/en-us/library/system.threading.tasks.task(v=vs.110).aspx), like in the following snippet from a fictitious products data proxy implementation:

```c#
public Product GetByID(long id)
{
    var product = SomeTechnologyContext.Products.First(c => c.ID == id);
    return Mapper.Map(product, new Product());
}

public Task<Product> GetByIDAsync(long id)
{
    return Task.Run(() => GetByID(id));
}
```

In this example, we have supplied both synchronous and asynchronous implementations for the ```GetByID``` methods for our products data proxy.  For argument sake, our data proxy is using a data access technology that does not provide asynchronous methods.  

However, because we want our middle tier to support both synchronous and asynchronous operations, we simply override ```IDataProxy.GetByIDAsync``` and return a ```Task``` that wraps the marshaling of a call to the synchronous ```IDataProxy.GetByID``` method.  While doing this within the [asynchronous pipeline](https://github.com/ahanusa/Peasy.NET/wiki/The-Asynchronous-Pipeline) can appear to give you true asynchronous functionality, it might come with an unintended cost.

This is especially true within the context of an ASP.NET application (MVC, Web API, Web Forms) hosted on an IIS Server.  When an application request is received and you create Tasks to provide the _illusion_ of asynchrony, precious threads from the available request pool are removed, reducing the number of available threads that your server can use to handle new requests.  There is alot of information out there regarding this topic, but [this](http://blogs.msdn.com/b/pfxteam/archive/2012/04/13/10293638.aspx) article is a particularly good learning resource.  

To reiterate, when deciding whether or not to support both synchronous and asynchronous operations in your middle tier using peasy, it is encouraged to only support the asynchronous pipeline if you your data proxy implementations consume data access technologies that support asynchronous operations.

If you find yourself in a situation where you won't be able to support the asynchronous pipeline, all is not lost. 
Many .NET UI technologies (WPF, Win Forms, Windows Services, etc.) can take advantage of asynchronous _like_ behavior via Tasks or the [Parallel](https://msdn.microsoft.com/en-us/library/system.threading.tasks.parallel(v=vs.110).aspx) class without having to worry about thread pool resource contention.  An example of synchronously consuming a command in an asynchronous manner via threads (Parallel.ForEach) can be found on [this](https://github.com/ahanusa/Peasy.NET/wiki/Thread-Safety) page.