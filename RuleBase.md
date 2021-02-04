When a [command](https://github.com/peasy/Peasy.NET/wiki/commandbase) is invoked, its parameters can be subjected to business and [validation](https://github.com/peasy/Peasy.NET/wiki/Validation-Rules) rules. Business rules are generally considered to be rules that govern changing the state of data, or [DTOs](https://github.com/peasy/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) within the context of the Peasy framework.

Business rules cover a wide array of use cases.  For example, you may want a business rule that states that new customers have to be at least 18 years old, or you may want to ensure that an item can't be deleted from a data store if it has been shipped.

You may also want authorization rules to allow or prohibit access to particular service [commands](https://github.com/peasy/Peasy.NET/wiki/commandbase).  For example, administrators might be the only users that can insert or update product information.

The Peasy Business Rules Engine is at the heart of the Peasy framework, and offers an easy way to create rules that are flexible, thread-safe, and easy to consume, reuse, maintain, and test.

* [Public methods](https://github.com/peasy/Peasy.NET/wiki/ruleBase#public-methods)
* [Creating a business rule](https://github.com/peasy/Peasy.NET/wiki/ruleBase/#creating-a-business-rule)
* [Retrieving data from a rule](https://github.com/peasy/Peasy.NET/wiki/ruleBase#retrieving-data-from-a-rule)
* [Configuring rules](https://github.com/peasy/Peasy.NET/wiki/Business-Rule-configuration)
* [Testing rules](https://github.com/peasy/Peasy.NET/wiki/ruleBase#testing-rules)
<!-- * [Configuring rules in a Command](https://github.com/peasy/Peasy.NET/wiki/ruleBase#configuring-rules-in-a-command) -->

### Public methods

#### __ExecuteAsync__
Asynchronously executes the rule and sets the `IsValid` status based on success or failure of the rule execution.  If `IsValid` is `false`, the `ErrorMessage` property will contain the error that describes how the validation failed.

### Creating a business rule

To create a business rule, simply:
* Create a class that inherits from [RuleBase](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/RuleBase.cs)
* Override `OnValidateAsync`
* Invoke `Invalidate` if the rule does not pass and provide an error message.  Doing so will set the `IsValid` property to `false` and set the `ErrorMessage` property of the rule.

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

### Testing rules

Here is how we can easily test the [CustomerAgeVerificationRule](https://github.com/peasy/Peasy.NET/wiki/ruleBase/#creating-a-business-rule):

```c#
var invalidRule = await new CustomerAgeVerificationRule(DateTime.Now.AddYears(-17)).ExecuteAsync();
invalidRule.IsValid.ShouldBe(false);
invalidRule.ErrorMessage.ShouldBe("New users must be at least 18 years of age");

var validRule = await new CustomerAgeVerificationRule(DateTime.Now.AddYears(-30)).ExecuteAsync();
validRule.IsValid.ShouldBe(true);
validRule.ErrorMessage.ShouldBeNull();
```
