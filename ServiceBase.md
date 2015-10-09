ServiceBase is the main actor within the Peasy Framework.  A concrete implementation becomes a class that exposes [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) and other methods (defined by you) that are subjected to [validation](https://github.com/ahanusa/Peasy.NET/wiki/Validation-Rules) and [business rules](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules) before execution.  These methods can be consumed synchronously or asynchronously in a [thread-safe](https://github.com/ahanusa/Peasy.NET/wiki/Thread-Safety) manner by any .NET consumer (WPF, Windows Forms, ASP.NET MVC, ASP.NET Web API, ASP.NET Web Forms, Windows Services, Windows Workflow Foundation, etc.).

ServiceBase is responsible for exposing [commands] (https://github.com/ahanusa/Peasy.NET/wiki/ICommand) that subject [data proxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy) operations to [validation](https://github.com/ahanusa/Peasy.NET/wiki/Validation-Rules) and [business](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules) rules before execution.  You can think of a an implementation of ServiceBase as a [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) command factory.  A command can be executed, which returns an [ExecutionResult](https://github.com/ahanusa/Peasy.NET/wiki/ExecutionResult).  The ExecutionResult simply contains a success status, a list of potential validation errors, and optionally, a value that is the result from the command execution.  

Here's a sample usage scenario:

```c#
var service = new CustomerService(new CustomerEFDataProxy());
var customer = new Customer() { Name = "Frank Zappa" };
var executionResult = service.InsertCommand(customer).Execute();

if (executionResult.Success)
{
   customer = executionResult.Value;
   Debug.WriteLine(customer.ID.ToString();
}
else
   Debug.WriteLine(String.Join(",", executionResult.Errors.Select(e => e.ErrorMessage)));
```

### Public methods

ServiceBase exposes five public methods:

#### [GetByIDCommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L238)
Accepts the id of the entity that you want to query and returns a constructed command.  The command subjects the id to validation and business rules (if any) before marshaling the call to IDataProxy.GetByID() (link).  ```GetByIDCommand``` invokes [GetBusinessRulesForGetByID](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L46) and [GetBusinessRulesForGetByIDAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L54) for business rule retrieval.

#### [GetAllCommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L258)
Returns a command that delivers all values from a data source and is especially useful for lookup data. The command executes business rules (if any) before marshaling the call to IDataProxy.GetAll() (link).  ```GetAllCommand``` invokes [GetBusinessRulesForGetAll](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L30) and  [GetBusinessRulesForGetAllAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L38) for business rule retrieval. 

#### [InsertCommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L278)
Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)----The-currency-of-exchange) that you want inserted into a data store and returns a constructed command.  The command subjects the DTO (link) to validation and business rules (if any) before marshaling the call to IDataProxy.Insert() (link).  ```InsertCommand``` invokes [GetBusinessRulesForInsert](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L62) and [GetBusinessRulesForInsertAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L70) for business rule retrieval.

#### [UpdateCommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L299)
Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)----The-currency-of-exchange) that you want updated in a data store and returns a constructed command.  The command subjects the DTO (link) to validation and business rules (if any) before marshaling the call to IDataProxy.Update() (link).  ```UpdateCommand``` invokes [GetBusinessRulesForUpdate](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L78) and [GetBusinessRulesForUpdateAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L86) for business rule retrieval.

#### [DeleteCommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L319)
Accepts the id of the entity that you want to delete from the data store and returns a constructed command.  The command subjects the id to validation and business rules (if any) before marshaling the call to IDataProxy.Delete() (link).  ```DeleteCommand``` invokes [GetBusinessRulesForDelete](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L94) and [GetBusinessRulesForDeleteAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L102) for business rule retrieval.

### Creating a business service

To create a business service, you must inherit from the abstract classes [Peasy.Core.ServiceBase](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs) or [Peasy.BusinessServiceBase](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs).  There are 3 contractual obligations to fulfill when inheriting from one of these classes:

1. Create a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)----The-currency-of-exchange) - your DTO will define an ID property which will need to be specified as the ```TKey``` generic parameter.
2. Create a [data proxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy) that implements [```IDataProxy<T, TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDataProxy.cs).
3. Specify the DTO (```T```) and ID (```TKey```) as the generic type arguments, respectively, and require the data proxy as a constructor argument, passing it to the base class constructor.

Here's an example:
```c#
public class CustomerService : Peasy.Core.ServiceBase<Customer, int>
{
    public CustomerService(Peasy.Core.IDataProxy<Customer, int> dataProxy) : base(dataProxy)
    {
    }
}
```
The CustomerService class inherits from [Peasy.Core.ServiceBase](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs), specifying the ```Customer``` DTO as the ```T ``` argument and an ```int``` for the ```TKey``` argument.  Specifying these values creates strongly typed command method signatures.  In addition, a required constructor argument of ```IDataProxy<Customer, int>``` must be passed to the constructor of ServiceBase.

### Wiring up business rules

[Peasy.Core.ServiceBase](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs) and [Peasy.BusinessServiceBase](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs) expose commands for invoking create, retrieve, update, and delete (CRUD) operations against the injected [data proxies] (https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy).  These operations ensure that all validation and business rules are valid before marshaling the call to their respective data proxy CRUD operations.

For example, we may want to ensure that new customers and existing customers are subjected to an age verification check before successfully persisting it into our data store entity.  

Let's consume the [CustomerAgeVerificationRule](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules#creating-a-business-rule), here's how that looks:
```c#
public class CustomerService : ServiceBase<Customer, int>
{
    public CustomerService(IDataProxy<Customer, int> customerDataProxy) : base(customerDataProxy)
    {
    }

    // Synchronous support
    protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
    {
        yield return new CustomerAgeVerificationRule(entity.BirthDate);
    }

    // Synchronous support
    protected override IEnumerable<IRule> GetBusinessRulesForUpdate(Customer entity, ExecutionContext<Customer> context)
    {
        yield return new CustomerAgeVerificationRule(entity.BirthDate);
    }

    // Asynchronous support
    protected override async Task<IEnumerable<IRule>> GetBusinessRulesForInsertAsync(Customer entity, ExecutionContext<Customer> context)
    {
        return new CustomerAgeVerificationRule(entity.BirthDate).ToArray();
    }

    // Asynchronous support
    protected override async Task<IEnumerable<IRule>> GetBusinessRulesForUpdateAsync(Customer entity, ExecutionContext<Customer> context)
    {
        return new CustomerAgeVerificationRule(entity.BirthDate).ToArray();
    }
}
```

In the following example, we simply override the [```GetBusinessRulesForInsert```](LINK) and [```GetBusinessRulesForUpdate```](LINK) methods and provide the rule(s) that we want to pass validation before marshaling the call to the [data proxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy).  

What we've essentially done is inject business rules into the [thread-safe](https://github.com/ahanusa/Peasy.NET/wiki/Thread-Safety) [service command] (https://github.com/ahanusa/Peasy.NET/wiki/ServiceCommand) execution pipeline, providing clarity as to what business rules are executed for each type of CRUD operation.

Also note that we have overridden [```GetBusinessRulesForInsertAsync```](LINK) and [```GetBusinessRulesForUpdateAsync```](LINK).  In this example, these async methods don't acquire any data asynchronously to pass to the rules as they do [here](https://github.com/ahanusa/Peasy.NET/wiki/servicebase#wiring-up-business-rules-that-consume-data-proxy-data), however, it is important that these be wired up when you want your rules to be subjected to the asynchronous pipeline.

### Wiring up multiple business rules

There's really not much difference between returning one or multiple business rules.  Because the GetBusinessRulesForCRUD methods return ```IEnumerable<IRule>```, simply return rules sequentially via yield return, or construct an enumerable source of [```IRule```](LINK) (note that [```RuleBase```](LINK) implements ```IRule```) and return them all at once.

Here's how that looks:

```c#
public class CustomerService : ServiceBase<Customer, int>
{
    public CustomerService(IDataProxy<Customer, int> customerDataProxy) : base(customerDataProxy)
    {
    }

    // Synchronous support
    protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
    {
        yield return new CustomerAgeVerificationRule(entity.BirthDate);
        yield return new CustomerNameRule(entity.Name);
    }

    // Asynchronous support
    protected override async Task<IEnumerable<IRule>> GetBusinessRulesForInsertAsync(Customer entity, ExecutionContext<Customer> context)
    {
        return new []
        {
            new CustomerAgeVerificationRule(entity.BirthDate),
            new CustomerNameRule(entity.Name)
        };
    }
}
```
### Wiring up business rules that consume data proxy data

Sometimes business rules require data from data proxies for validation.

Here's how that might look:

```c#
public class CustomerService : ServiceBase<Customer, int>
{
    public CustomerService(IDataProxy<Customer, int> customerDataProxy) : base(customerDataProxy)
    {
    }

    // Synchronous Support
    protected override IEnumerable<IRule> GetBusinessRulesForUpdate(Customer entity, ExecutionContext<Customer> context)
    {
        var existingCustomer = base.DataProxy.GetByID(entity.ID);
        yield return new SomeCustomerRule(existingCustomer);
        yield return new AnotherCustomerRule(existingCustomer);
    }

    // Asynchronous Support
    protected override async Task<IEnumerable<IRule>> GetBusinessRulesForUpdateAsync(Customer entity, ExecutionContext<Customer> context)
    {
        var existingCustomer = await base.DataProxy.GetByIDAsync(entity.ID);
        return new []
        {
            new SomeCustomerRule(existingCustomer),
            new AnotherCustomerRule(existingCustomer)
        };
    }
}
```
### Exposing new commands

The ServiceBase [command methods](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#public-methods) invoke any business rules that have been wired up.  Each command is configured to obtain business rules from its respective GetBusinessRulesForXYZ  [template methods](https://en.wikipedia.org/wiki/Template_method_pattern) (one synchronous and one asynchronous).

Each command exposes an Execute() and ExecuteAsync() method, each one invoking the GetBusinessRulesForXYZ() and GetBusinessRulesForXYZAsync(), respectively.

[Here](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules#wiring-up-business-rules) are examples on how to attach business rules.

# Adding new commands

There are cases when you would want to create new commands in addition to the default commands.  For example, you might want your Orders service to return all orders placed on a specific date.  In this case, you could provide a GetOrdersPlacedOnCommand(DateTime date).  

There will also be times when you want to disallow updates to certain fields on a DTO in the UpdateCommand, however, you need to provide a way to update the field in a different context.  An example of this (link to OrderItem) github file or CODE? would be when your DTO has a status or state property that your application needs to change.  This scenario is a good candidate for command.

There are 2 ways to add a command.  You can create a new method that returns ICommand by leveraging ServiceCommand.

Here’s a sample of a command that changes an OrderItem status



— CODE

The other way to expose a command is to create a new class that implements ICommand.  Here (link) is a sample of what that looks like.  When the command is complete, you can simply return that command from your new service command method, like so:

— CODE



# ExecutionContext

# Manipulating validation and business rule execution