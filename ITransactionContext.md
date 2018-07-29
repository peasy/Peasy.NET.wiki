[ITransactionContext](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ITransactionContext.cs) is the actor within the peasy framework that helps with [transactional support](https://en.wikipedia.org/wiki/Database_transaction) and [fault tolerance](https://en.wikipedia.org/wiki/Fault_tolerance).

Many times you will create a [command](https://github.com/peasy/Peasy.NET/wiki/Command) that orchestrates updates against multiple [data proxies](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy).  In addition, you might need a workflow such as this to execute atomically, either succeeding or failing as a whole.  

By providing an implementation of ITransactionContext, you can execute a block of code atomically within a transaction.  Also, because ITransactionContext is an abstraction, you can more easily test your code by injecting fake or mock transactional contexts within your commands in your unit tests.

The .NET Framework offers transactional support against many databases and message queues via [TransactionScope](https://msdn.microsoft.com/en-us/library/system.transactions.transactionscope(v=vs.110).aspx).  However, you will often use data proxies that don't communicate directly with a database, such as a data proxy that interacts with web services (HTTP, SOAP, etc.), and TransactionScope won't help you here.

While not a trivial task, you can create a concrete implementation of ITransactionContext that handles transactional support.  For example, if you wanted to take on the daunting task of adding transactional support against web services, you could write code to help facilitate rollback functionality.

* [Public methods](https://github.com/peasy/Peasy.NET/wiki/ITransactionContext#public-methods)
* [Sample consumption scenario](https://github.com/peasy/Peasy.NET/wiki/ITransactionContext#sample-consumption-scenario)
* [Sample implementation](https://github.com/peasy/Peasy.NET/wiki/ITransactionContext#sample-implementation-of-itransactioncontext)

### Public methods

### [Execute](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ITransactionContext.cs#L8)

Overloaded method that accepts an [```Action```](https://msdn.microsoft.com/en-us/library/system.action(v=vs.110).aspx) or [```Func```](https://msdn.microsoft.com/en-us/library/bb549151(v=vs.110).aspx) that will be synchronously executed within a transaction.  Based on the supplied argument, Execute will return [```void```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ITransactionContext.cs#L8) or an object of type [```T```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ITransactionContext.cs#L9).

### [ExecuteAsync](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ITransactionContext.cs#L11)

Overloaded method that accepts a [```Task<Action>```](https://msdn.microsoft.com/en-us/library/system.action(v=vs.110).aspx) or [```Task<Func>```](https://msdn.microsoft.com/en-us/library/bb549151(v=vs.110).aspx) that will be asynchronously executed within a transaction.  Based on the supplied argument, Execute will return [```Task```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ITransactionContext.cs#L11) or a [```Task<T>```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ITransactionContext.cs#L10).

### Sample consumption scenario

```c#

protected override OrderItem OnExecute()
{
    return _transactionContext.Execute(() =>
    {
        try
        {
            _inventoryService.DecrementQuantityOnHandCommand(CurrentOrderItem.ProductID, CurrentOrderItem.Quantity).Execute();
        }
        catch (InsufficientStockAmountException)
        {
            return _orderItemDataProxy.BackOrder(_orderItemID, DateTime.Now);
        }

        return _orderItemDataProxy.Ship(_orderItemID, DateTime.Now);
    });
}
```

In this example, we are synchronously decrementing the quantity on hand for a product in our data store.  Immediately following, we update the state of the order item based on the success or failure of the inventory change.  Regardless of this outcome, we need both data store updates to succeed or fail atomically, and executing it within our ITransactionContext.Execute method ensures this.

### Sample implementation of ITransactionContext

[Here](https://github.com/peasy/Samples/blob/master/Orders.com.WPF/DTCTransactionContext.cs) is a sample implementation of ITransactionContext that consumes the .NET [TransactionScope](https://msdn.microsoft.com/en-us/library/system.transactions.transactionscope(v=vs.110).aspx).