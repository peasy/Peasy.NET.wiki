When a [command](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#public-methods) is invoked, its parameters are subjected to business and [validation](https://github.com/peasy/Peasy.NET/wiki/Validation-Rules) rules. Business rules are generally considered to be rules that govern changing the state of data, or [DTOs](https://github.com/peasy/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) within the context of the Peasy framework.

Business rules cover a wide array of use cases.  For example, you may want a business rule that states that new customers have to be at least 18 years old, or you may want to ensure that an item can't be deleted from a data store if it has been shipped.

You may also want authorization rules to allow or prohibit access to particular service [commands](https://github.com/peasy/Peasy.NET/wiki/Command).  For example, administrators might be the only users that can insert or update product information.

The Peasy Business Rules Engine is at the heart of the Peasy framework, and offers an easy way to create rules that are flexible, thread-safe, and easy to consume, reuse, maintain, and test.

* [Creating a business rule](https://github.com/peasy/Peasy.NET/wiki/Business-Rules/#creating-a-business-rule)
* [Configuring rules in ServiceBase](https://github.com/peasy/Peasy.NET/wiki/Business-Rules#configuring-rules-in-servicebase)
* [Retrieving data from a rule](https://github.com/peasy/Peasy.NET/wiki/Business-Rules#retrieving-data-from-a-rule)
* [Chaining business rules](https://github.com/peasy/Peasy.NET/wiki/Business-Rules#chaining-business-rules)
* [Executing code on failed validation of a business rule](https://github.com/peasy/Peasy.NET/wiki/Business-Rules#executing-code-on-failed-validation-of-a-business-rule)
* [Executing code on successful validation of a business rule](https://github.com/peasy/Peasy.NET/wiki/Business-Rules#executing-code-on-successful-validation-of-a-business-rule)
* [Testing rules](https://github.com/peasy/Peasy.NET/wiki/Business-Rules#testing-rules)
<!-- * [Configuring rules in a Command](https://github.com/peasy/Peasy.NET/wiki/Business-Rules#configuring-rules-in-a-command) -->

### Creating a business rule

To create a business rule, simply:
* Create a class that inherits from [RuleBase](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/RuleBase.cs)
* Override `OnValidateAsync`
* Invoke `Invalidate` if the rule does not pass

```c#
public class CustomerAgeVerificationRule : RuleBase
{
    private DateTime _birthDate;

    public CustomerAgeVerificationRule(DateTime birthDate)
    {
        _birthDate = birthDate;
    }

    protected override Task OnValidateAsync()
    {
        if ((DateTime.Now.Year - _birthDate.Year) < 18)
        {
            Invalidate("New users must be at least 18 years of age");
        }
        return Task.CompletedTask;
    }
}
```

The CustomerAgeVerificationRule simply checks that the supplied birth date is at least 18 years of age.

Here's an example writing the same rule using an alternate supported syntax:

```c#
public class CustomerAgeVerificationRule : RuleBase
{
    private DateTime _birthDate;

    public CustomerAgeVerificationRule(DateTime birthDate)
    {
        _birthDate = birthDate;
    }

    protected override Task OnValidateAsync()
    {
        return If(() => (DateTime.Now.Year - _birthDate.Year) < 18)
            .ThenInvalidateWith("New users must be at least 18 years of age");
    }
}
```

### Configuring rules in ServiceBase

Information regarding wiring up business rules in a ServiceBase implementation can be found below:

* [Configuring a single rule](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#wiring-up-business-rules)
* [Configuring multiple rules](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#wiring-up-multiple-business-rules)
* [Configuring rules that require data](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#wiring-up-business-rules-that-consume-data-proxy-data)

<!-- ### Configuring rules in a Command

Information regarding wiring up business rules in a ServiceBase implementation can be found below:

* [Configuring a single rule](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#wiring-up-business-rules)
* [Configuring multiple rules](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#wiring-up-multiple-business-rules)
* [Configuring rules that require data](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#wiring-up-business-rules-that-consume-data-proxy-data) -->

### Retrieving data from a rule

Rules can be passed any form of data from any data source imaginable.  Often times, you'll want the rule itself to be responsible for obtaining data that it will use to determine validity.

Here's an example:

```c#
public class CanDeleteOrderItemRule : RuleBase
{
    private int _itemId;
    private IDataProxy<OrderItem, int> _orderItemDataProxy;

    public CanDeleteOrderItemRule(int itemId, IDataProxy<OrderItem, int> orderItemDataProxy)
    {
        _itemId = itemId;
        _orderItemDataProxy = orderItemDataProxy;
    }

    protected override async Task OnValidateAsync()
    {
        var orderItem = await _orderItemDataProxy.GetByIDAsync(_itemId);
        if (orderItem.Status == STATUS.Shipped)
        {
            Invalidate("This item has been shipped and cannot be deleted");
        }
    }
}
```

### Chaining business rules

Business rule execution can be expensive, especially if a rule requires data from a data source which could result in a hit to a database or a call to a an external HTTP service.  To help circumvent potentially expensive data retrievals, `RuleBase` exposes `IfValidThenValidate`, which accepts a list of `IRule`, and will only be validated in the event that the parent rule's validation is successful.

Let's take a look at an example:

```c#
protected override Task<IEnumerable<IRule>> OnInsertCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
{
    return TheseRules
    (
        new SomeRule().IfValidThenValidate(new ExpensiveRule(_someDataProxy))
    );
}
```

In this example, we configure the parent rule `SomeRule` and specify that upon successful validation, it should validate ```ExpensiveRule```, who requires a data proxy and will most likely perform a method invocation to retrieve data for validation.  It's important to note that the error message of a parent rule will be set to it's child rule should it's child fail validation.

Let's look at another example and introduce another rule that's really expensive to validate, as it requires getting data from two data proxies.

```c#
protected override Task<IEnumerable<IRule>> OnInsertCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
{
    return TheseRules
    (
        new SomeRule().IfValidThenValidate
        (
            new ExpensiveRule(_someDataProxy),
            new TerriblyExpensiveRule(_anotherDataProxy, _yetAnotherDataProxy)
        )
    );
}
```

In this example, both ExpensiveRule and TerriblyExpensiveRule will only be validated upon successful validation of SomeRule.  But what if we only wanted each rule to be validated upon successful validation of its predecessor?

Here's how that might look:
```c#
protected override Task<IEnumerable<IRule>> OnInsertCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
{
    return TheseRules
    (
        new SomeRule().IfValidThenValidate(
            new ExpensiveRule(_someDataProxy).IfValidThenValidate(
                new TerriblyExpensiveRule(_anotherDataProxy, _yetAnotherDataProxy)));
    )
}
```

Finally, let's look at validating a set of rules based on the successful validation of another set of rules.

```c#
protected override async Task<IEnumerable<IRule>> OnInsertCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
{
    var baseRules = await base.OnInsertCommandGetRulesAsync(resource, context);
    baseRules.IfAllValidThenValidate
    (
        new ExpensiveRule(_someDataProxy),
        new TerriblyExpensiveRule(_anotherDataProxy, _yetAnotherDataProxy)
    );
    return baseRules;
}
```

In this scenario, we have overridden `OnInsertCommandGetRulesAsync` and want to ensure that all of the rules defined in the base implementation are executed successfully before validating our newly defined rules.

### Executing code on failed validation of a business rule

Sometimes you might want to execute some logic based on the failed validation of a business rule.

Here's how that might look:

```c#
protected override Task<IEnumerable<IRule>> OnInsertCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
{
    return TheseRules
    (
        new SomeRule().IfInvalidThenInvoke(async (rule) => await _logger.LogErrorAsync(rule.ErrorMessage))
    );
}
```

### Executing code on successful validation of a business rule

Sometimes you might want to execute some logic based on the successful validation of a business rule.

Here's how that might look:

```c#
protected override Task<IEnumerable<IRule>> OnInsertCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
{
    return TheseRules
    (
        new SomeRule().IfValidThenInvoke(async (rule) => await _logger.LogSuccessAsync("Your success details))
    );
}
````

### Testing rules

Here is how we can easily test the [CustomerAgeVerificationRule](https://github.com/peasy/Peasy.NET/wiki/Business-Rules/#creating-a-business-rule):

```c#
var rule = new CustomerAgeVerificationRule(DateTime.Now.AddYears(-17));
rule.Validate().IsValid.ShouldBe(false);
rule.Validate().ErrorMessage.ShouldBe("New users must be at least 18 years of age");
```
