[Command](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs) is the actor responsible for orchestrating the execution of [initialization logic](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#providing-initialization-logic), [validation](https://github.com/ahanusa/Peasy.NET/wiki/Validation-Rules)/[business](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules) rule execution, and command logic ([data proxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.), respectively.  Command implements [Peasy.Core.ICommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ICommand.cs), and custom implementations can be consumed directly or exposed via [custom service command methods](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#exposing-new-service-command-methods) of your [service class](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase) implementations.  

A command can be executed [synchronously](https://github.com/ahanusa/Peasy.NET/wiki/Command#synchronous-support) or [asynchronously](https://github.com/ahanusa/Peasy.NET/wiki/Command#asynchronous-support) and returns an [ExecutionResult](https://github.com/ahanusa/Peasy.NET/wiki/ExecutionResult).  The ExecutionResult simply contains a success status, a list of potential validation errors, and optionally, a value that is the result from the command execution.  

* [Public methods](https://github.com/ahanusa/Peasy.NET/wiki/command#public-methods)
* [Command execution pipeline](https://github.com/ahanusa/Peasy.NET/wiki/command#command-execution-pipeline)
* [Creating a command derived from Command](https://github.com/ahanusa/Peasy.NET/wiki/command#creating-a-command-derived-from-command)

### Public methods

#### [Execute](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L16)

Synchronously executes [initialization logic](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#providing-initialization-logic), [validation](https://github.com/ahanusa/Peasy.NET/wiki/Validation-Rules)/[business](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules) rule execution, and command logic ([data proxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.).

#### [ExecuteAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L32)

Asynchronously executes [initialization logic](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#providing-initialization-logic), [validation](https://github.com/ahanusa/Peasy.NET/wiki/Validation-Rules)/[business](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules) rule execution, and command logic ([data proxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.).

### Command execution pipeline

During command execution, initialization logic, validation and business rules, and command logic ([data proxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.) is executed in a specific order (or sometimes not at all).  Through protected members of [ServiceBase](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase), you have the opportunity to manipulate the execution pipeline by adding [initialization logic](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#providing-initialization-logic), [wiring up business rules](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#wiring-up-business-rules), and [overriding default command logic](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#overriding-default-command-logic).  

This execution can occur synchronously or asynchronously.  Viewing the sequences for the [synchronous pipeline](https://github.com/ahanusa/Peasy.NET/wiki/The-synchronous-pipeline) and [asynchronous pipeline](https://github.com/ahanusa/Peasy.NET/wiki/The-asynchronous-pipeline) can help to visualize all of this.

### Creating a command derived from Command

The easiest way to create a custom command is to inherit from [```Peasy.Core.Command```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L11) or [```Peasy.Core.Command<T>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L81).

Inheriting from ```Peasy.Core.Command``` returns ```void``` on synchronous execution and ```Task``` on asynchronous execution via [ExecutionResult](https://github.com/ahanusa/Peasy.NET/wiki/ExecutionResult).

Inheriting from ```Peasy.Core.Command<T>``` returns the object specified by ```T``` on synchronous execution and the object wrapped in a ```Task``` on asynchronous execution via [ExecutionResult](https://github.com/ahanusa/Peasy.NET/wiki/ExecutionResult).

Next decide whether you want to support synchronous behavior, asynchronous behavior, or [both](https://github.com/ahanusa/Peasy.NET/wiki/Sync-or-Async%3F).  For each [command execution pipeline](https://github.com/ahanusa/Peasy.NET/wiki/Command#command-execution-pipeline), there is 1 contractual and 1 optional obligation that must be made when inheriting from Command:

#### Synchronous Support:
1. Override [```OnExecute```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L48) - this method is invoked synchronously via [```Command.Execute```](https://github.com/ahanusa/Peasy.NET/wiki/Command#execute) and conditionally invoked based on the absence of any errors returned from ```GetErrors```.
2. Override [```GetErrors```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L67)(optional) - this method can be overridden to execute custom business rules before ```OnExecute``` is invoked.

#### Asynchronous Support:
1. Override [```OnExecuteAsync```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L53) - this method is invoked asynchronously via [```Command.ExecuteAsync```](https://github.com/ahanusa/Peasy.NET/wiki/Command#executeasync) and conditionally invoked based on the absence of any errors returned from ```GetErrorsAsync```.
2. Override [```GetErrorsAsync```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L72)(optional) - this method can be overridden to execute custom business rules before ```OnExecuteAsync``` is invoked.

Here is a custom command that orchestrates the shipping of an order item:

```c#
   public class ShipOrderItemCommand : Command<OrderItem>
    {
        private IOrderItemDataProxy _orderItemDataProxy;
        private InventoryItemService _inventoryService;
        private long _orderItemID;
        private ITransactionContext _transactionContext;

        public ShipOrderItemCommand(long orderItemID, IOrderItemDataProxy orderItemDataProxy, InventoryItemService inventoryService, ITransactionContext transactionContext)
        {
            _orderItemID = orderItemID;
            _orderItemDataProxy = orderItemDataProxy;
            _inventoryService = inventoryService;
            _transactionContext = transactionContext;
        }

        private OrderItem CurrentOrderItem { get; set; }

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
      
        public IEnumerable<IRule> GetRules()
        {
            yield return new CanShipOrderItemRule(CurrentOrderItem);
        }

        public override IEnumerable<ValidationResult> GetErrors()
        {
            CurrentOrderItem = _orderItemDataProxy.GetByID(_orderItemID);

            foreach (var error in GetRules().GetBusinessRulesResults())
                yield return error;

            foreach (var error in _inventoryService.DecrementQuantityOnHandCommand(CurrentOrderItem.ProductID, CurrentOrderItem.Quantity).GetErrors())
                yield return error;
        }
}
```

In this example, the ShipOrderItemCommand is responsible for a few things.  

As part of our contractual agreement, we override the ```OnExecute``` method.  Within this method, we orchestrate decrementing inventory via the inventory service, and updating the status of the order item.  In the event that there is insufficient inventory, we set the state of the order item to _BackOrder_, otherwise we set it to _Shipped_.  Lastly, to provide some [fault tolerance](https://github.com/ahanusa/Peasy.NET/wiki/ITransactionContext) around this orchestration, we subject the code to the [ITransactionContext.Execute](https://github.com/ahanusa/Peasy.NET/wiki/ITransactionContext#execute) method. 

Notice that we invoke either the ```orderItemDataProxy.Backorder``` or ```orderItemDataProxy.Ship``` method.  This behavior is completely optional, as we could have directly manipulated the state of the back order item, followed by an invocation of ```orderItemDataProxy.Update```.  However sometimes you might want to [prevent the updating of certain DTO](https://github.com/ahanusa/Peasy.NET/wiki/BusinessServiceBase#opt-out-field-update-support) properties, so we've circumvented this behavior by updating the status via specialized methods of the order item data proxy.

We also override the ```GetErrors``` method, and return a combined list of errors specific to the order item as well as the inventory service.

Note: For brevity, the ShipOrderItemCommand supports the [synchronous pipeline](https://github.com/ahanusa/Peasy.NET/wiki/The-Synchronous-Pipeline) only.  You can see a full synchronous and asynchronous implementation of ShipOrderItemCommand [here](https://github.com/ahanusa/Peasy.NET/blob/master/Orders.com.BLL/Commands/ShipOrderItemCommand.cs).

While this example is a bit _busy_, hopefully it provides a better picture of when you'd want to create your own custom command over using the more convenient [ServiceCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceCommand).

As stated previously, Command has a very specific orchestration workflow with hooks that give you opportunities to inject logic and or business rules before actual command logic execution.  However, sometimes you may want to define your own execution workflow that provides more granular orchestration steps.  In this case, you can create a custom command that implements [Peasy.Core.ICommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ICommand.cs) directly.