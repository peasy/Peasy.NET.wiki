[IServiceDataProxy](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/IServiceDataProxy.cs) is an interface that implements [IDataProxy](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/IDataProxy.cs) and provides statuses that allow a [data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) consumer to determine whether the proxy is prone to [latency](https://en.wikipedia.org/wiki/Latency_(engineering)) issues as well as determining whether a proxy provides [transactional](https://en.wikipedia.org/wiki/Database_transaction) support.

### Transaction support status

The .NET Framework offers transactional support against many databases and message queues via [TransactionScope](https://msdn.microsoft.com/en-us/library/system.transactions.transactionscope(v=vs.110).aspx).  However, you will often use data proxies that don't communicate directly with a database, such as a data proxy that interacts with web services (HTTP, SOAP, etc.), and TransactionScope won't help you here.

While you can create your own transactional support for data proxies that interact with web services via a custom implementation of [ITransactionContext](https://github.com/peasy/Peasy.NET/wiki/ITransactionContext), doing so is no trivial task. IServiceDataProxy implements [ITransactionSupportStatusProvider](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ITransactionSupportStatusProvider.cs), which exposes the  ```SupportsTransactions``` property.  This property is meant to allow consumers of your data proxy to determine whether or not to invoke data proxy methods within a transactional context based on whether or not your proxy supports transactions.

For those who don't wish to implement custom transactional handling via a custom implementation of ITransactionContext, simply returning ```false``` from the ```SupportsTransactions``` property and basing decisions from it can be an easy alternative.

### Latency support status

Sometimes your data proxies might converse with web services (HTTP, SOAP, etc.) which can provide a high degree of latency.  Knowing whether you are dealing with a high latency [data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) can save you from making unnecessary calls against that data source.

IServiceDataProxy implements [ILatencyProneStatusProvider](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ILatencyProneStatusProvider.cs), which exposes the  ```IsLatencyProne``` property.  This property is meant to help consumers of your data proxy make determinations about taking certain actions based on its latency status.

For example, assume that your enterprise application is composed of windows clients ([WPF](https://msdn.microsoft.com/en-us/library/ms754130(v=vs.110).aspx)) that consume web services ([Web API](http://www.asp.net/web-api)).  Further assume that your windows clients and web services both consume your middle tier, as they should.  Because both clients consume your middle tier, they can be configured to run with different proxy implementations.

Now assume that your WPF clients have been configured to be injected with data proxies that communicate with your web services.  Further assume that your web services have been configured to be injected with data proxies that communicate directly with a database.

In this scenario, we have a potentially latent data proxy (consumed by WPF clients, ```IServiceDataProxy.IsLatencyProne == true```) and a far less latent data proxy (consumed by Web API client, ```IServiceDataProxy.IsLatencyProne == false```).  Because each proxy that implements IServiceDataProxy exposes ```IsLatencyProne```, your code can make determinations about performing needlessly _chatty_ communications with their configured data store.

For example, suppose that one of your [ServiceBase.InsertCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#insertcommand) methods is configured to run a few expensive [business rules](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) that require many calls to a data store.  Checking the status of ```IsLatencyProne``` can help to avoid these potentially expensive rule invocations by off putting them and allowing the client configured with the less latent data proxy to handle them.