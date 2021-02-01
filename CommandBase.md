[CommandBase](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/Command.cs) is the actor responsible for orchestrating the execution of [initialization logic](https://github.com/Peasy/Peasy.NET/wiki/ServiceBase#providing-initialization-logic), [validation](https://github.com/Peasy/Peasy.NET/wiki/Validation-Rules)/[business](https://github.com/Peasy/Peasy.NET/wiki/Business-Rules) rule execution, and command logic ([data proxy](https://github.com/Peasy/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.), respectively.  CommandBase implements [ICommand](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ICommand.cs), and custom implementations can be consumed directly or exposed via [custom service command methods](https://github.com/Peasy/Peasy.NET/wiki/ServiceBase#exposing-new-service-command-methods) of your [service class](https://github.com/Peasy/Peasy.NET/wiki/ServiceBase) implementations.

A command can be executed [synchronously](https://github.com/Peasy/Peasy.NET/wiki/commandbase#synchronous-support) or [asynchronously](https://github.com/Peasy/Peasy.NET/wiki/commandbase#asynchronous-support) and returns an [ExecutionResult](https://github.com/Peasy/Peasy.NET/wiki/ExecutionResult).  The ExecutionResult simply contains a success status, a list of potential validation errors, and optionally, a value that is the result from the command execution.

* [Public methods](https://github.com/Peasy/Peasy.NET/wiki/commandbase#public-methods)
* [Command execution pipeline](https://github.com/Peasy/Peasy.NET/wiki/commandbase#command-execution-pipeline)
* [Creating a command derived from CommandBase](https://github.com/Peasy/Peasy.NET/wiki/commandbase#creating-a-command-derived-from-command)
* [Configuring business and validation rules](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#Configuring-rules-in-a-command)

### Public methods

#### __ExecuteAsync__

Asynchronously executes [initialization logic](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#providing-initialization-logic), [validation](https://github.com/peasy/Peasy.NET/wiki/Validation-Rules)/[business](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) rule execution, and command logic ([data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.).

### Command execution pipeline

During command execution, initialization logic, validation and business rules, and command logic ([data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.) is executed in a specific order (or sometimes not at all).  Through protected members of [ServiceBase](https://github.com/peasy/Peasy.NET/wiki/ServiceBase), you have the opportunity to manipulate the execution pipeline by adding [initialization logic](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#providing-initialization-logic), [wiring up business rules](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#wiring-up-business-rules), and [overriding default command logic](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#overriding-default-command-logic).

The [command execution pipeline diagram](https://github.com/peasy/Peasy.NET/wiki/The-asynchronous-pipeline) can help to visualize all of this.

### Creating a command derived from CommandBase

The easiest way to create a custom command is to inherit from [```CommandBase```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/Command.cs#L11) or [```CommandBase<T>```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/Command.cs#L95).

1. Override `OnExecuteAsync` - this method is invoked asynchronously via [```CommandBase.ExecuteAsync```](https://github.com/peasy/Peasy.NET/wiki/commandbase#executeasync) and conditionally invoked based on the success of any configured business rule invocations.
2. Override [```OnGetRulesAsync```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/Command.cs#L86)(optional) - this method can be overridden to configure business rules whose execution must pass validation in order for `OnExecuteAsync` to be invoked.
3. Override [```OnInitializationAsync```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/Command.cs#L86)(optional) - this method can be overridden to provide initialization logic before the remainder of the command is executed.

Here is a custom command that orchestrates the shipping of an order item:

```c#
public class ShipOrderItemCommand : CommandBase<OrderItem>
{
    private IOrderItemDataProxy _orderItemDataProxy;
    private long _orderItemID;
    private IInventoryItemDataProxy _inventoryDataProxy;

    public ShipOrderItemCommand(long orderItemID, IOrderItemDataProxy orderItemDataProxy, IInventoryItemDataProxy inventoryDataProxy)
    {
        _orderItemID = orderItemID;
        _orderItemDataProxy = orderItemDataProxy;
        _inventoryDataProxy = inventoryDataProxy;
    }

    private OrderItem CurrentOrderItem { get; set; }

    protected override async Task OnInitializationAsync()
    {
        CurrentOrderItem = await _orderItemDataProxy.GetByIDAsync(_orderItemID);
    }

    protected override Task<IEnumerable<IRule>> OnGetRulesAsync()
    {
        return TheseRules
        (
            new CanShipOrderItemRule(CurrentOrderItem)
        );
    }

    protected override Task<OrderItem> OnExecuteAsync()
    {
        using (var scope = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled))
        {
            var inventoryItem = await _inventoryDataProxy.GetByProductAsync(CurrentOrderItem.ProductID);
            if (inventoryItem.QuantityOnHand - CurrentOrderItem.Quantity >= 0)
            {
                CurrentOrderItem.OrderStatus().SetShippedState();
                CurrentOrderItem.ShippedDate = DateTime.Now;
                inventoryItem.QuantityOnHand -= CurrentOrderItem.Quantity;
                await _inventoryDataProxy.UpdateAsync(inventoryItem);
            }
            else
            {
                CurrentOrderItem.OrderStatus().SetBackorderedState();
                CurrentOrderItem.BackorderedDate = DateTime.Now;
            }
            var result = await _orderItemDataProxy.UpdateAsync(CurrentOrderItem);
            scope.Complete();
            return result;
        }
    }
}
```

In this example, the ShipOrderItemCommand is responsible for a few things.

First, we override the `OnInitializationAsync` method.  Within this method, we load the order item based on the `orderItemID` that was supplied to the command.  This item will be reused throughout the command execution pipeline.

Next, we override the `OnGetRulesAsync` method and return a rule that determines whether the item can be shipped.  In the event that the rule fails validation, command execution will stop and return a failed [ExecutionResult]().  Otherwise, it will continue to `OnExecuteAsync`.

Finally, we override the `OnExecuteAsync` method, where the business orchestration logic resides.  Within this method, we orchestrate decrementing inventory via the inventory data proxy and updating the status of the order item.  In the event that there is insufficient inventory, we set the state of the order item to _BackOrder_, otherwise we set it to _Shipped_.  Lastly, we wrap everything within a [Transaction]() to ensure that the command succeeds or fails atomically.

While this example is a bit _busy_, hopefully it provides a better picture of when you'd want to create your own custom command over using a [ServiceCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceCommand).

As stated previously, CommandBase has a very specific orchestration workflow with hooks that give you opportunities to inject logic and or business rules before actual command logic execution.  However, sometimes you may want to define your own execution workflow that provides more granular orchestration steps.  In this case, you can create a custom command that implements [ICommand](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ICommand.cs) directly.
