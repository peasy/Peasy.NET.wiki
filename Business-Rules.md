When a [service command method](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#public-methods) is invoked, its parameters are subjected to business rules. Business rules are generally considered to be rules that govern changing the state of data, or [DTOs](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)----The-currency-of-exchange) within the context of the Peasy framework.

Business rules cover a wide array of use cases.  For example, you may want a business rule that states that new customers have to be at least 18 years old, or you may want to ensure that an item can't be deleted from a data store if it has been shipped.  

You may also want authorization rules to allow or prohibit access to particular [service commands](https://github.com/ahanusa/Peasy.NET/wiki/ServiceCommand).  For example, administrators are the only users that can insert or update product information.

The Peasy Business Rules Engine is at the heart of the Peasy framework, and offers an extremely efficient, thread-safe, and reusable way to create rules that are easily maintainable and testable.  Rules themselves are extremely easy to create and consume, offer synchronous and asynchronous support, and are flexible in that they cover many common use cases.

* [Creating a business rule](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules/#creating-a-business-rule)
* [Passing lookup data to a business rule](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules#passing-lookup-data-to-a-business-rule)
* [Wiring up business rules](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules#wiring-up-business-rules)
* [Wiring up multiple business rules](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules#wiring-up-multiple-business-rules)
* [Wiring up rules that consume data proxy data](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules#wiring-up-business-rules-that-consume-data-proxy-data)
* [Chaining business rules](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules#chaining-business-rules)
* [Executing code on failed validation of a business rule](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules#executing-code-on-failed-validation-of-a-business-rule)
* [Executing code on successful validation of a business rule](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules#executing-code-on-successful-validation-of-a-business-rule)

### Creating a business rule

To create a business rule, simply:
* Create a class that inherits from [Peasy.Core.RuleBase](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/RuleBase.cs)
* Override [```OnValidate()```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/RuleBase.cs#L130) and/or [```OnValidateAsync()```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/RuleBase.cs#L132). [Should I implement both?](https://github.com/ahanusa/Peasy.NET/wiki/Sync-or-Async%3F) 
* Invoke [```Invalidate()```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/RuleBase.cs#L141) if the rule does not pass

```c#
public class CustomerAgeVerificationRule : RuleBase
{
    private DateTime _birthDate;

    CustomerAgeVerificationRule(DateTime birthDate)
    {
        _birthDate = birthDate;
    }

    // Synchronous support
    protected override void OnValidate()
    {
        if ((DateTime.Now.Year - _birthDate.Year) >= 18)
        {
            Invalidate("New users must be at least 18 years of age");
        }
    }

    // Asynchronous support
    protected override async Task OnValidateAsync()
    {
        OnValidate();
    }
}
```

The CustomerAgeVerificationRule simply checks that the supplied birth date is at least 18 years of age.

Here is how we can easily test the rule:

```c#
var rule = new CustomerAgeVerificationRule(DateTime.Now.AddYears(-19));
rule.Validate().IsValid.ShouldBe(false);
rule.Validate().ErrorMessage.ShouldBe("New users must be at least 18 years of age");
```

### Passing lookup data to a business rule

Rules can be passed any form of data from any data source imaginable.  Often times, you'll want the rule itself to be responsible for obtaining data that it will use to determine validity.

Here's an example:

```c#
public class CanDeleteOrderItemRule : RuleBase
{
    private int _itemID;
    private IDataProxy<OrderItem, int> _orderItemDataProxy;

    public CanDeleteOrderItemRule(int itemID, IDataProxy<OrderItem, int> orderItemDataProxy)
    {
        _itemID = itemID;
        _orderItemDataProxy = orderItemDataProxy;
    }

    // Synchronous support
    protected override void OnValidate()
    {
        var orderItem = _orderItemDataProxy.GetByID(_itemID);
        if (orderItem.Status == STATUS.Shipped)
        {
            Invalidate("This item has been shipped and cannot be deleted");
        }
    }

    // Aynchronous support
    protected override async Task OnValidateAsync()
    {
        var orderItem = await _orderItemDataProxy.GetByIDAsync(_itemID);
        if (orderItem.Status == STATUS.Shipped)
        {
            Invalidate("This item has been shipped and cannot be deleted");
        }
    }
}
```

### Wiring up business rules

[Peasy.Core.ServiceBase](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase) and Peasy.BusinessServiceBase (link) expose commands for invoking create, retrieve, update, and delete (CRUD) operations against the injected data proxies (link).  As mentioned earlier, these operations ensure that all validation and business rules are valid before marshaling the call to their respective data proxy CRUD operations.

For example, we may want to ensure that new customers and existing customers are subjected to an age verification check before successfully persisting it into our data store entity.  

Let's consume our CustomerAgeVerificationRule, here's how that looks:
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

In the following example, we simply override the GetBusinessRulesForInsert() and GetBusinessRulesForUpdate() methods and provide the rule(s) that we want to pass validation before marshaling the call to the [data proxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy).  What we've essentially done is inject business rules into the [service command] (https://github.com/ahanusa/Peasy.NET/wiki/ServiceCommand) execution pipeline that is [thread-safe](https://github.com/ahanusa/Peasy.NET/wiki/Thread-Safety), providing clarity as to what business rules are executed for each type of CRUD operation. Yep, it's that easy!

Also note that we have overridden GetBusinessRulesForInsertAsync() and GetBusinessRulesForUpdateAsync().  In this example, these async methods don't acquire any data asynchronously to pass to the rules as they do [here](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules#wiring-up-business-rules-that-consume-data-proxy-data), however, it is important that these be wired up when you want your to be subjected to the asynchronous pipeline.

### Wiring up multiple business rules

There's really not much difference between returning one or multiple business rules.  Because the GetBusinessRulesForCRUD methods return ```IEnumerable<IRule>```, simply return rules sequentially via yield return, or construct an enumerable source of IRule (note that RuleBase implements IRule) and return them all at once.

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

### Chaining business rules

Business rule execution can be expensive, especially if a rule requires data from a data source which could result in a hit to a database or a call to a an external service, such as an HTTP or SOAP service.  To help circumvent potentially expensive data retrievals, ```Peasy.Core.RuleBase``` exposes ```IfValidThenValidate()```, which accepts a ```params``` list of ```Phoeb.Core.IRule```, and will only be validated in the event that the parent rule's validation is successful.  

Let's take a look at an example:

```c#
protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
{
    yield return new SomeRule().IfValidThenValidate
                                (
                                    new ExpensiveRule(_someDataProxy)
                                );
}
```

In this example, we create a parent rule ```SomeRule``` and specify that upon successful validation, it should validate ```ExpensiveRule```, who requires a data proxy and will most likely perform a method invocation to retrieve data for validation.  It's important to note that the error message of a parent rule will be set to it's child rule should it's child fail validation.

Let's look at another example and introduce another rule that's really expensive to validate, as it requires getting data from two data proxies.

```c#

protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
{
    yield return new SomeRule().IfValidThenValidate
                                (
                                    new ExpensiveRule(_someDataProxy),
                                    new TerriblyExpensiveRule(_anotherDataProxy, _yetAnotherDataProxy)
                                );
}
```

In this example, both ExpensiveRule and TerriblyExpensiveRule will only be validated upon successful validation of SomeRule.  But what if we only wanted each rule to be validated upon successful validation of its predecessor?

Here's how that would look:
```c#
protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
{
    yield return new SomeRule().IfValidThenValidate
                                (
                                    new ExpensiveRule(_someDataProxy).IfValidThenValidate
                                    (
                                        new TerriblyExpensiveRule(_anotherDataProxy, _yetAnotherDataProxy)
                                    )
                                );
}
```

### Executing code on failed validation of a business rule

Sometimes you might want to execute some logic based on the failed validation of a business rule.

Here's how that might look:

```c#
protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
{
    yield return new SomeRule().IfInvalidThenExecute((rule) => _logger.LogError(rule.ErrorMessage));
}
````

### Executing code on successful validation of a business rule

Sometimes you might want to execute some logic based on the successful validation of a business rule.

Here's how that might look:

```c#
protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
{
    yield return new SomeRule().IfInvalidThenExecute((rule) => _logger.LogSuccess("Your success details"));
}
````