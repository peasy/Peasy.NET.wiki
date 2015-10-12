The Command is the actor responsible for orchestrating [initialization logic](), [validation]()/[business]() rule execution, and [data proxy]() invocation.  Command implements [ICommand], and can custom implementations can be used directly or exposed via [custom service command methods](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#exposing-new-service-command-methods) of [service base]().  

### Public methods

#### [Execute](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L16)

Executes initialization logic, validation and business rules, and the data proxy synchronously.

#### [ExecuteAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L32)

Executes initialization logic, validation and business rules, and the data proxy asynchronously.

### Command execution pipeline

During command execution, initialization, validation and business rules, and data proxies are executed in a specific order (or sometimes not at all).  Through protected members of [ServiceBase](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase), you have the opportunity to manipulate the execution pipeline by adding initialization logic and wiring up business rules.  

This execution can occur synchronously or asynchronously.  Viewing the sequences for the [synchronous pipeline](https://github.com/ahanusa/Peasy.NET/wiki/The-synchronous-pipeline) and [asynchronous pipeline](https://github.com/ahanusa/Peasy.NET/wiki/The-asynchronous-pipeline) might help to visualize all of this.

### Creating a command derived from Peasy.Core.Command

However, you may want to define your own execution workflow, in which case you can implement [Peasy.Core.ICommand]() directly.
The easiest way to create a custom command is to inherit from [Peasy.Core.Command]().  Then you should decide whether you want to support synchronous and/or asynchronous behavior.  Should I support [both]()?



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