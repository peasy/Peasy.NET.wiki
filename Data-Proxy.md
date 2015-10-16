[IDataProxy]() is the actor within the Peasy Framework that is responsible for data storage and retrieval.  An implementation of the [Repository Pattern](https://msdn.microsoft.com/en-us/library/ff649690.aspx), IDataProxy is designed to serve as an abstraction layer for data stores that embrace (but not limited to) the following:

* Relational Databases - SQL Server, MySQL, Oracle, etc.
* Document (NoSQL) Databases - RavenDB, MongoDB, VelocityDB, etc.
* Services - HTTP, SOAP, etc.
* Cache - ASP.NET & Azure caching, Redis, etc.
* Queues - MSMQ, RabbitMQ, etc.
* File System
* Mock data stores for testing

Abstracting the data store layer allows you to _swap_ data proxy implementations within your [service classes]() to achieve scalability and testability, and to support a multitude of deployment scenarios, all while being able to have them subjected to the [command execution pipeline](https://github.com/ahanusa/Peasy.NET/wiki/Command#command-execution-pipeline).

### Public methods

#### GetAll

Synchronously returns all values from a data source in the form of an enumerable list ```IEnumerable<T>```, where ```T``` is a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs), and is especially useful for lookup data.

#### GetAllAsync

Asynchronously returns all values from a data source in the form of an enumerable list ```IEnumerable<T>```, where ```T``` is a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs), and is especially useful for lookup data.

#### GetByID

Accepts the id of the entity that you want to query and synchronously returns a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs).

#### GetByIDAsync

Accepts the id of the entity that you want to query and asynchronously returns a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs).

#### Insert

Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs) and synchronously inserts it into the data store.  This method should return a new DTO instance with updated state.

#### InsertAsync

Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs) and asynchronously inserts it into the data store.  This method should return a new DTO instance with updated state.

#### Update

Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs) and synchronously updates it in the data store.  This method should return a new DTO instance with updated state.

#### UpdateAsync

Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) that implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs) and asynchronously updates it in the data store.  This method should return a new DTO instance with updated state.

#### Delete

Accepts the id of the entity that you want deleted and synchronously deletes it from the data store.

#### DeleteAsync

Accepts the id of the entity that you want deleted and asynchronously deletes it from the data store.
