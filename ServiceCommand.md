[ServiceCommand](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceCommandBase.cs) is an actor responsible for orchestrating the execution of [initialization logic](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#providing-initialization-logic), [validation](https://github.com/peasy/Peasy.NET/wiki/Validation-Rules)/[business](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) rule execution, and command logic ([data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.), respectively. ServiceCommand inherits from [Command](https://github.com/peasy/Peasy.NET/wiki/commandbase) and implements [ICommand](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ICommandBase.cs), and instances of it are returned from the [public methods](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#public-methods) of [ServiceBase](https://github.com/peasy/Peasy.NET/wiki/ServiceBase).  

ServiceCommand is meant to serve as an easy way to deliver custom command functionality from your service implementations without the hassle of having to create your own command implementations.  However, if you don't find ServiceCommand to be flexible enough, you can also [create your own commands](https://github.com/peasy/Peasy.NET/wiki/commandbase#creating-a-command-derived-from-command) that inherit from [Command](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/CommandBase.cs) or alternatively, implement [ICommand](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ICommandBase.cs).

ServiceCommand uses a functional design pattern that wraps functions ([```Func```](https://msdn.microsoft.com/en-us/library/bb549151(v=vs.110).aspx)) and actions ([```Action```](https://msdn.microsoft.com/en-us/library/system.action(v=vs.110).aspx)) that participate in the [command execution pipeline](https://github.com/peasy/Peasy.NET/wiki/commandbase#command-execution-pipeline).  This pattern was used to offer a quick and easy way to expose command methods from your service classes.  

ServiceCommand exposes many contructor overloads, each requiring different variations of arguments of type ```Func``` and ```Action``` covering different use cases.  For example, many times you will not need initialization logic or business rules to execute before executing command logic and interacting with [data proxies](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy).  Other times, you may want to inject initialization logic into the command execution pipeline, but forego business rule validation.  

Below are a couple of examples of [service class](https://github.com/peasy/Peasy.NET/wiki/ServiceBase) methods that consume ServiceCommand:

### A simple example:

```c#
public ICommand<InventoryItem> GetByProductCommand(long productID)
{
    var proxy = DataProxy as IInventoryItemDataProxy;
    return new ServiceCommand<InventoryItem>
    (
        executeMethod: () => proxy.GetByProduct(productID),
        executeAsyncMethod: () => proxy.GetByProductAsync(productID)
    );
}
```

In this example, we expose the ```GetByProductCommand``` method that returns ```ICommand<InventoryItem>```.  Within this method, we instantiate a new ServiceCommand (```ServiceCommand<InventoryItem>```) passing in functions for the command execution methods.  These functions simply interact with its [data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) to retrieve an inventory item.

Note that in this example, we chose the constructor overload that only accepts execution methods, as we don't require any initialization logic or validation of any [validation](https://github.com/peasy/Peasy.NET/wiki/Validation-Rules)/[business](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) rules in our execution pipeline.  Also note that we include the parameter names with the constructor args for better readability and that this practice is optional.

### A busier example

Here is an example that specifies the logic to execute during command execution and injects business rules into the command execution pipeline offering both synchronous and asynchronous support:

```c#
public ICommand<OrderItem> SubmitCommand(long orderItemID)
{
    var proxy = DataProxy as IOrderItemDataProxy;
    return new ServiceCommand<OrderItem>
    (
        executeMethod: () => proxy.Submit(orderItemID, DateTime.Now),
        executeAsyncMethod: () => proxy.SubmitAsync(orderItemID, DateTime.Now),
        getBusinessRulesMethod: () => GetBusinessRulesForSubmit(orderItemID),
        getBusinessRulesAsyncMethod: () => GetBusinessRulesForSubmitAsync(orderItemID)
    );
}

private IEnumerable<IRule> GetBusinessRulesForSubmit(long orderItemID)
{
    var orderItem = DataProxy.GetByID(orderItemID);
    yield return new CanSubmitOrderItemRule(orderItem);
}

private async Task<IEnumerable<IRule>> GetBusinessRulesForSubmitAsync(long orderItemID)
{
    var orderItem = await DataProxy.GetByIDAsync(orderItemID);
    return new[] { new CanSubmitOrderItemRule(orderItem) };
}
```

In this example, we create an instance of ServiceCommand, but this time we specify business rule methods in addition to our execution methods.