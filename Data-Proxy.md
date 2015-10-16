[IDataProxy]() is the actor within the Peasy Framework that is responsible for data storage and retrieval.  An implementation of the [Repository Pattern](https://msdn.microsoft.com/en-us/library/ff649690.aspx), IDataProxy is designed to serve as an abstraction layer for data stores that embrace (but not limited to) the following:

* Relational Databases - SQL Server, MySQL, Oracle, etc.
* Document (NoSQL) Databases - RavenDB, MongoDB, VelocityDB, etc.
* Services - HTTP, SOAP, etc.
* Cache - ASP.NET & Azure caching, Redis, etc.
* Queues - MSMQ, RabbitMQ, etc.
* File System
* Mock data stores for testing

Abstracting the data store layer allows you to _swap_ data proxy implementations within your [service classes]() to achieve scalability and testability, and to support a multitude of deployment scenarios, all while being able to have them subjected to the [command execution pipeline](https://github.com/ahanusa/Peasy.NET/wiki/Command#command-execution-pipeline).

# Public methods

#### GetAll

#### GetAllAsync

#### GetByID

#### GetByIDAsync

#### Insert

#### InsertAsync

#### Update

#### UpdateAsync

#### Delete

#### DeleteAsync