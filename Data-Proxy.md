[IDataProxy](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDataProxy.cs) is the actor within the Peasy Framework that is responsible for data storage and retrieval.  An implementation of the [Repository Pattern](https://msdn.microsoft.com/en-us/library/ff649690.aspx), IDataProxy serves as an abstraction layer for data stores that encompass (but not limited to) the following:

* Relational Databases - SQL Server, MySQL, Oracle, etc.
* Document (NoSQL) Databases - RavenDB, MongoDB, VelocityDB, etc.
* Services - HTTP, SOAP, etc.
* Cache Stores - ASP.NET & Azure caching, Redis, etc.
* Queues - MSMQ, RabbitMQ, etc.
* File System
* Mock data stores for testing

Abstracting the data store layer allows you to _swap_ data proxy implementations within your [service classes](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase) to achieve scalability and testability, and to support a multitude of deployment scenarios, all while being able to have them subjected to the [command execution pipeline](https://github.com/ahanusa/Peasy.NET/wiki/Command#command-execution-pipeline).

[IDataProxy](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDataProxy.cs) implements [ISupportCRUD](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUD.cs) and [ISupportCRUDAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUDAsync.cs).  When implementing IDataProxy, by contractual agreement you must provide all of the [methods](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy#public-methods) defined by the interface.  However, you can choose to provide an actual implementation for any or all of these methods.  

For example, you might only want to expose synchronous functionality that retrieves lookup values, but it may not make sense to provide insert, update, or delete functionality.  Further, you may want to only support synchronous behavior if your data store does not provide the means to communicate with it asynchronously.

If this seems like a code smell, you are free to implement ISupportCRUD or ISupportCRUDAsync directly.  If that's not granular enough, each of these interfaces is defined by other interfaces that provide CRUD functionality at the most granular level.  Note that if you choose this route you will have to create your own [service base](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase), [service command](https://github.com/ahanusa/Peasy.NET/wiki/ServiceCommand), and/or [command](https://github.com/ahanusa/Peasy.NET/wiki/Command) implementations.

### Public methods

#### [GetAll](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUD.cs#L17)

Synchronously returns all values from a data source in the form of an enumerable list ```IEnumerable<T>```, where ```T``` is a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs), and is especially useful for lookup data.

#### [GetAllAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUDAsync.cs#L17)

Asynchronously returns all values from a data source in the form of an enumerable list ```IEnumerable<T>```, where ```T``` is a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs), and is especially useful for lookup data.

#### [GetByID](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUD.cs#L22)

Accepts the id of the entity that you want to query and synchronously returns a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs).

#### [GetByIDAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUDAsync.cs#L22)

Accepts the id of the entity that you want to query and asynchronously returns a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs).

#### [Insert](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUD.cs#L27)

Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs) and synchronously inserts it into the data store.  This method should return a new DTO instance with updated state.

#### [InsertAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUDAsync.cs#L27)

Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs) and asynchronously inserts it into the data store.  This method should return a new DTO instance with updated state.

#### [Update](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUD.cs#L32)

Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs) and synchronously updates it in the data store.  This method should return a new DTO instance with updated state.

#### [UpdateAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUDAsync.cs#L32)

Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs) and asynchronously updates it in the data store.  This method should return a new DTO instance with updated state.

#### [Delete](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUD.cs#L37)

Accepts the id of the entity that you want deleted and synchronously deletes it from the data store.

#### [DeleteAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ISupportCRUDAsync.cs#L37)

Accepts the id of the entity that you want deleted and asynchronously deletes it from the data store.


### No IQueryable support?