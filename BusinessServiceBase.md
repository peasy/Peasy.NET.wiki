[BusinessServiceBase](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs) is a custom implementation of [ServiceBase](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase) which offers additional opinionated functionality. Here are the opinionated features that BusinessServiceBase offers:

#### Creating a business service

#### Concurrency Handling 

[Concurrency](https://en.wikipedia.org/wiki/Concurrency_control) handling ensures that updates to a data store don't clobber changes made by other users.  BusinessServiceBase supports concurrency handling via a first-write-wins scenario.

Concurrency handling can be easily achieved by [creating a concrete implementation of BusinessServiceBase](https://github.com/ahanusa/Peasy.NET/wiki/BusinessServiceBase#creating-a-business-service) and having the dependent [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) implement [IVersionContainer](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/IVersionContainer.cs).

BusinessServiceBase overrides [ServiceBase.Update](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L455) and [ServiceBase.UpdateAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L495) providing it's own implementations [here](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs#L46) and [here](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs#L75), respectively.  These methods check whether the supplied DTO implements the IVersionContainer interface.  If it does, they compare the [```Version```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/IVersionContainer.cs#L11) value against the value that is currently in the data store.  In the event that the versions are different, BusinessServiceBase throws a [ConcurrencyException](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/Exception/ConcurrencyException.cs), otherwise it allows execution flow to continue.

It is important to note that the [data proxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy) that is injected into an instance of the BusinessServiceBase must handle the updating and retrieval of the ```Version``` property for concurrency to work properly.

In addition, it offers opinions about how updates against [data proxies]() should be handled and assumes that certain [business rules]() should be associated with varying [service commands]().