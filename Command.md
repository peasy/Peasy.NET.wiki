### Public methods

#### [Execute](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L16)

Executes initialization logic, validation and business rules, and the data proxy synchronously.

#### [ExecuteAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L32)

Executes initialization logic, validation and business rules, and the data proxy asynchronously.

### Command execution pipeline

During command execution, initialization, validation and business rules, and data proxies are executed in a specific order (or sometimes not at all).  Through protected members of [ServiceBase](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase), you have the opportunity to manipulate the execution pipeline by adding initialization logic and wiring up business rules.  

This execution can occur synchronously or asynchronously.  Viewing the sequences for the [synchronous pipeline](https://github.com/ahanusa/Peasy.NET/wiki/The-synchronous-pipeline) and [asynchronous pipeline](https://github.com/ahanusa/Peasy.NET/wiki/The-asynchronous-pipeline) might help to visualize all of this.

### Creating your own command

To create a business service, you must inherit from the abstract classes Peasy.Core.ServiceBase or Peasy.BusinessServiceBase. There are 3 contractual obligations to fulfill when inheriting from one of these classes:

Create a DTO - your DTO will define an ID property which will need to be specified as the TKey generic parameter.
Create a data proxy that implements IDataProxy<T, TKey>.
Specify the DTO (T) and ID (TKey) as the generic type arguments, respectively, and require the data proxy as a constructor argument, passing it to the base class constructor.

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

        protected override async Task<OrderItem> OnExecuteAsync()
        {
            return await _transactionContext.ExecuteAsync(async () =>
            {
                try
                {
                    await _inventoryService.DecrementQuantityOnHandCommand(CurrentOrderItem.ProductID, CurrentOrderItem.Quantity).ExecuteAsync();
                }
                catch (InsufficientStockAmountException)
                {
                    return await _orderItemDataProxy.BackOrderAsync(_orderItemID, DateTime.Now);
                }

                return await _orderItemDataProxy.ShipAsync(_orderItemID, DateTime.Now);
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

        public override async Task<IEnumerable<ValidationResult>> GetErrorsAsync()
        {
            CurrentOrderItem = await _orderItemDataProxy.GetByIDAsync(_orderItemID);
            
            var rules = await GetRules().GetBusinessRulesResultsAsync();
            var inventoryRules = await _inventoryService.DecrementQuantityOnHandCommand(CurrentOrderItem.ProductID, CurrentOrderItem.Quantity).GetErrorsAsync();

            return rules.Concat(inventoryRules);
        }
    }