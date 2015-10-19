[IServiceDataProxy](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/IServiceDataProxy.cs) is an interface that implements [IDataProxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy) and provides statuses that allow a proxy consumer to determine whether the proxy is prone to [latency](https://en.wikipedia.org/wiki/Latency_(engineering)) issues as well as determining whether a proxy provides [transactional](https://en.wikipedia.org/wiki/Database_transaction) support.

### Transaction support status

The .NET Framework offers transactional support against many databases via [TransactionScope](https://msdn.microsoft.com/en-us/library/system.transactions.transactionscope(v=vs.110).aspx) or via [ORMs](https://en.wikipedia.org/wiki/Object-relational_mapping) such as [Entity Framework](https://msdn.microsoft.com/en-us/data/ef.aspx).  However, many times you will use data proxies that don't communicate directly against a database, such as a data proxy that interacts with web services (HTTP, SOAP, etc.), and TransactionScope won't help you here.

While you can create your own transactional support for data proxies that interact with web services via a custom implementation of [ITransactionContext](https://github.com/ahanusa/Peasy.NET/wiki/ITransactionContext), doing so is no trivial task. IServiceDataProxy implements [ITransactionSupportStatusProvider](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/ITransactionSupportStatusProvider.cs), which exposes the  ```SupportsTransactions``` property.  This property is meant to allow consumers of your data proxy to make determinations whether or not to invoke data proxy methods within a transactional context based on whether or not your proxy supports transactions.

For those who don't wish to implement custom transactional handling via a custom implementation of ITransactionContext, simply returning ```false`` from the ```SupportsTransactions``` property can be an easy alternative.

### Latency support status