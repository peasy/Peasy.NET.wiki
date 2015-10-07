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


ServiceBase exposes five public methods:

# Public methods
### [GetByIDCommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L238)
Accepts the id of the entity that you want to query and returns a constructed command.  The command subjects the id to validation and business rules (if any) before marshaling the call to IDataProxy.GetByID() (link).

### [GetAllCommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L258)
Returns a command that delivers all values from a data source and is especially useful for lookup data. The command executes business rules (if any) before marshaling the call to IDataProxy.GetAll() (link).

### [InsertCommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L278)
Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)----The-currency-of-exchange) that you want inserted into a data store and returns a constructed command.  The command subjects the DTO (link) to validation and business rules (if any) before marshaling the call to IDataProxy.Insert() (link).

### [UpdateCommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L299)
Accepts a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)----The-currency-of-exchange) that you want updated in a data store and returns a constructed command.  The command subjects the DTO (link) to validation and business rules (if any) before marshaling the call to IDataProxy.Update() (link).

### [DeleteCommand](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L319)
This command accepts the id of the entity that you want to delete from the data store and returns a constructed command.  The command subjects the id to validation and business rules (if any) before marshaling the call to IDataProxy.Delete() (link).

# Creating a business service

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

# Attaching business rules

As mentioned earlier, commands invoke any business rules that have been wired up.  Each command is configured to obtain business rules from its respective GetBusinessRulesForXYZ  [template methods](https://en.wikipedia.org/wiki/Template_method_pattern) (one synchronous and one asynchronous).

Below are the service commands and the business rule methods that they map to:

[GetAllCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#getallcommand) —> [GetBusinessRulesForGetAll](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L30), [GetBusinessRulesForGetAllAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L38)

[GetByIDCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#getbyidcommand) —> [GetBusinessRulesForGetByID](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L46), [GetBusinessRulesForGetByIDAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L54)

[InsertCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#insertcommand) —> [GetBusinessRulesForInsert](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L62), [GetBusinessRulesForInsertAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L70)

[UpdateCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#updatecommand) —> [GetBusinessRulesForUpdate](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L78), [GetBusinessRulesForUpdateAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L86)

[DeleteCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#deletecommand) —> [GetBusinessRulesForDelete](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L94), [GetBusinessRulesForDeleteAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L102)

Each command exposes an Execute() and ExecuteAsync() method, each one invoking the GetBusinessRulesForXYZ() and GetBusinessRulesForXYZAsync(), respectively.

Let’s wire a few up:

— CODE

Synchronous

Asynchronous

