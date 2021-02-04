[Rules](https://github.com/peasy/Peasy.NET/wiki/ruleBase) within the Peasy framework have been designed to allow you to configure them with maximum flexibility using an expressive syntax.

* [Configuring rules in ServiceBase](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#configuring-rules-in-servicebase)
    * [Configuring a single rule (ServiceBase)](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#configuring-a-single-rule-servicebase)
    * [Configuring multiple rules (ServiceBase)](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#configuring-multiple-rules-servicebase)
    * [Configuring rules that require data (ServiceBase)](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#configuring-rules-that-require-data-servicebase)
* [Configuring rules in CommandBase](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#configuring-rules-in-commandbase)
    * [Configuring a single rule (CommandBase)](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#configuring-a-single-rule-commandbase)
    * [Configuring multiple rules (CommandBase)](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#configuring-multiple-rules-commandbase)
    * [Configuring rules that require data (CommandBase)](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#configuring-rules-that-require-data-commandbase)
* [Chaining business rules](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#chaining-business-rules)
* [Executing code on failed validation of a rule](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#executing-code-on-failed-validation-of-a-rule)
* [Executing code on successful validation of a rule](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#executing-code-on-successful-validation-of-a-rule)
<!-- * [Testing rule configurations](https://github.com/peasy/Peasy.NET/wiki/business-rule-configuration#testing-rules) -->

## Configuring rules in ServiceBase

### Configuring a single rule (ServiceBase)

[ServiceBase](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs) exposes commands for invoking create, retrieve, update, and delete (CRUD) operations against the injected [data proxies](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy).  These operations ensure that all validation and business rules are valid before marshaling the call to their respective data proxy CRUD operations.

For example, we may want to ensure that new and existing customers are subjected to an age verification check before successfully persisting it into our data store.

Let's consume the [CustomerAgeVerificationRule](https://github.com/peasy/Peasy.NET/wiki/rulebase/#creating-a-business-rule), here's how that looks:

```c#
public class CustomerService : ServiceBase<Customer, int>
{
    public CustomerService(IDataProxy<Customer, int> customerDataProxy) : base(customerDataProxy)
    {
    }

    protected override Task<IEnumerable<IRule>> OnInsertCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
    {
        return TheseRules
        (
            new CustomerAgeVerificationRule(resource.BirthDate)
        );
    }

    protected override Task<IEnumerable<IRule>> OnUpdateCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
    {
        return TheseRules
        (
            new CustomerAgeVerificationRule(resource.BirthDate)
        );
    }
}
```

In the following example, we simply override the [`OnInsertCommandGetRulesAsync`](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#insertcommand) and [`OnUpdateCommandGetRulesAsync`](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#updatecommand) methods and provide the rule(s) that we want to pass validation before marshaling the call to the [data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy).

What we've essentially done is inject business rules into the [thread-safe](https://github.com/peasy/Peasy.NET/wiki/Thread-Safety) command [execution pipeline](https://github.com/peasy/Peasy.NET/wiki/The-command-execution-pipeline), providing clarity as to what business rules are executed for each type of CRUD operation.

Lastly, it should be noted that the use of `TheseRules` is a method for convenience and readiblity only.  You can return rules in any fashion you prefer.

### Configuring multiple rules (ServiceBase)

There's really not much difference between returning one or multiple business rules.

Here's an example of configuration multiple rules:

```c#
public class CustomerService : ServiceBase<Customer, int>
{
    public CustomerService(IDataProxy<Customer, int> customerDataProxy) : base(customerDataProxy)
    {
    }

    protected override Task<IEnumerable<IRule>> OnInsertCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
    {
        return TheseRules
        (
            new CustomerAgeVerificationRule(resource.BirthDate),
            new CustomerNameRule(resource.Name)
        );
    }

    protected override Task<IEnumerable<IRule>> OnUpdateCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
    {
        return TheseRules
        (
            new CustomerAgeVerificationRule(resource.BirthDate),
            new CustomerNameRule(resource.Name)
        );
    }
}
```

It should be noted that the use of `TheseRules` is a method for convenience and readiblity only.  You can return rules in any fashion you prefer.

### Configuring rules that require data (ServiceBase)

Sometimes business rules require data from data proxies for validation.

Here's how that might look:

```c#
public class CustomerService : ServiceBase<Customer, int>
{
    public CustomerService(IDataProxy<Customer, int> customerDataProxy) : base(customerDataProxy)
    {
    }

    protected override async Task<IEnumerable<IRule>> OnUpdateCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
    {
        var existingCustomer = await base.DataProxy.GetByIDAsync(resource.ID);
        return new IRule[] // standard syntax, you can also use `return await TheseRules(...)
        {
            new SomeCustomerRule(existingCustomer),
            new AnotherCustomerRule(existingCustomer)
        };
    }
}
```

In the following example, we simply override the `OnUpdateCommandGetRulesAsync` and await data from the data proxy.  The results are then supplied to the rules that need them.

## Configuring rules in CommandBase

### Configuring a single rule (CommandBase)

[CommandBase](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/CommandBase.cs) provides the `OnGetRulesAsync` method where you can configure your rules.

Let's consume the [CustomerAgeVerificationRule](https://github.com/peasy/Peasy.NET/wiki/ruleBase-configuration#creating-a-business-rule) in a command that is responsible for creating new customers.

Here's how that might look:

```c#
public class CreateCustomerCommand : CommandBase<Customer>
{
    private IDataProxy<Customer, int> _customerDataProxy;
    private Customer _newCustomer;

    public CreateCustomerCommand(Customer newCustomer, IDataProxy<Customer, int> customerDataProxy)
    {
        _customerDataProxy = customerDataProxy;
        _newCustomer = newCustomer;
    }

    protected override Task<IEnumerable<IRule>> OnGetRulesAsync()
    {
        return TheseRules
        (
            new CustomerAgeVerificationRule(_newCustomer.BirthDate)
        );
    }

    protected override Task<Customer> OnExecuteAsync()
    {
        return _customerDataProxy.InsertAsync(_newCustomer);
    }
}
```

In the following example, we simply override `OnGetRulesAsync` and provide a rule that we want to pass validation before allowing the code in `OnExecuteAsync` to execute.

What we've essentially done is inject business rules into the [thread-safe](https://github.com/peasy/Peasy.NET/wiki/Thread-Safety) command [execution pipeline](https://github.com/peasy/Peasy.NET/wiki/The-command-execution-pipeline), providing clarity as to what business rules are executed before the command performs any actual work.

Lastly, it should be noted that the use of `TheseRules` is a method for convenience and readiblity only.  You can return rules in any fashion you prefer.

### Configuring multiple rules (CommandBase)

There's really not much difference between returning one or multiple business rules.

Here's an example of configuration multiple rules:

```c#
public class CreateCustomerCommand : CommandBase<Customer>
{
    private IDataProxy<Customer, int> _customerDataProxy;
    private Customer _newCustomer;

    public CreateCustomerCommand(Customer newCustomer, IDataProxy<Customer, int> customerDataProxy)
    {
        _customerDataProxy = customerDataProxy;
        _newCustomer = newCustomer;
    }

    protected override Task<IEnumerable<IRule>> OnGetRulesAsync()
    {
        return TheseRules
        (
            new CustomerAgeVerificationRule(_newCustomer.BirthDate),
            new CustomerNameRule(resource.Name)
        );
    }

    protected override Task<Customer> OnExecuteAsync()
    {
        return _customerDataProxy.InsertAsync(_newCustomer);
    }
}
```

It should be noted that the use of `TheseRules` is a method for convenience and readiblity only.  You can return rules in any fashion you prefer.

### Configuring rules that require data (CommandBase)

Sometimes business rules require data from data proxies for validation.

Here's how that might look:

```c#
public class UpdateCustomerCommand : CommandBase<Customer>
{
    private IDataProxy<Customer, int> _customerDataProxy;
    private int _customerId;

    public UpdateCustomerCommand(int customerId, IDataProxy<Customer, int> customerDataProxy)
    {
        _customerDataProxy = customerDataProxy;
        _customerId = customerId;
    }

    protected override async Task<IEnumerable<IRule>> OnGetRulesAsync()
    {
        var existingCustomer = await _customerDataProxy.GetByIDAsync(_customerId);
        return new IRule[] // standard syntax, you can also use `return await TheseRules(...)
        {
            new SomeCustomerRule(existingCustomer),
            new AnotherCustomerRule(existingCustomer)
        };
    }

    protected override Task<Customer> OnExecuteAsync()
    {
        return _customerDataProxy.UpdateAsync(_newCustomer);
    }
}
```

In the following example, we simply override the `OnGetRulesAsync` and await data from the data proxy.  The results are then supplied to the rules that need them.

It should be noted that we also could have could have overridden `OnInitializationAsync` and load the existing customer there.  Doing so can lead to cleaner/more explicit code.  However, we left that out for the sake of brevity.  There is no _right_ way to do this.  As always, consistency is key.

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

In this example, we [configure a service](https://github.com/peasy/Peasy.NET/wiki/Business-Rule-Configuration#configuring-rules-in-servicebase) with the parent rule `SomeRule` and specify that upon successful validation, it should validate ```ExpensiveRule```, who requires a data proxy and will most likely perform a method invocation to retrieve data for validation.  It's important to note that the error message of a parent rule will be set to it's child rule should it's child fail validation.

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
        new SomeRule().IfValidThenValidate
        (
            new ExpensiveRule(_someDataProxy).IfValidThenValidate
            (
                new TerriblyExpensiveRule(_anotherDataProxy, _yetAnotherDataProxy)
            )
        );
    )
}
```

Next let's look at validating a set of rules based on the successful validation of another set of rules.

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

### Executing code on failed validation of a rule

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

### Executing code on successful validation of a rule

Sometimes you might want to execute some logic based on the successful validation of a business rule.

Here's how that might look:

```c#
protected override Task<IEnumerable<IRule>> OnInsertCommandGetRulesAsync(Customer resource, ExecutionContext<Customer> context)
{
    return TheseRules
    (
        new SomeRule().IfValidThenInvoke(async (rule) => await _logger.LogSuccessAsync("Your success details"))
    );
}
```

<!-- ### Testing rule configurations

Rules should be individually tested as standalone, reusable units.  However, you will also want to test that a sequence of rules have been configured properly and that successive rules execute based on previous rules' execution statuses.

Here is a sample of what rule configuration test coverage might look like for a more complicated configuration:

First lLet's consider the following command:

```c#
public class MyCommand : CommandBase
{
    protected override Task<IEnumerable<IRule>> OnGetRulesAsync()
    {
        return TheseRules
        (
            new TrueRule()
                .IfValidThenValidate(new TrueRule(), new TrueRule())
                .IfValidThenValidate
                (
                    new TrueRule().IfValidThenValidate(new FalseRule1()),
                    new FalseRule3()
                )
        );
    }
}
```

In the above code, we [configure a command](https://github.com/peasy/Peasy.NET/wiki/Business-Rule-Configuration#configuring-rules-in-commandbase) with a single rule `TrueRule` that is configured to execute a list of successors based on the success of it's execution.  In this example, `TrueRule` always successfully validates, while all `FalseRules` fail validation.

Now let's add some test coverage around the rule configuration for the command:

```c#
[Fact]
public void MyCommand_Rule_Is_Properly_Configured()
{
    var rulesContainer = new FooCommand() as IRulesContainer;
    var rules = await rulesContainer.GetRulesAsync();

    rules.Count().ShouldBe(1);
    var firstRule = rules.First();

    firstRule.GetSuccessors().Count().ShouldBe(2);

    var firstSuccessor = firstRule.GetSuccessors().First();
    firstSuccessor.Rules.Count().ShouldBe(2);
    firstSuccessor.Rules.First().ShouldBeOfType<TrueRule>();
    firstSuccessor.Rules.Second().ShouldBeOfType<FalseRule2>();

    var secondSuccessor = firstRule.GetSuccessors().Second();
    secondSuccessor.Rules.Count().ShouldBe(2);
    secondSuccessor.Rules.First().ShouldBeOfType<TrueRule>();
    secondSuccessor.Rules.First().GetSuccessors().Count().ShouldBe(1);
    secondSuccessor.Rules.First().GetSuccessors().First().Rules.First().ShouldBeOfType<FalseRule1>();
    secondSuccessor.Rules.Second().ShouldBeOfType<FalseRule3>();
}
```

In the above test, we ensure that one rule has been configured as the root rule.  Based on successful validation, it has been configured to execute two lists of rules, also known as `successors`.  Each successor is then tested to ensure that it has been configured with the appropriate rule types and in the correct order.

[CommandBase]() implements the `IRulesContainer` interface, which allows access to all configured rules via the `GetRulesAsync` method.  Through this interface, you can gain access to your configured rules and test that are configured correctly.

Within the context of peasy, rules are generally configured in services or commands.  Out of the box, [ServiceBase]() returns command instances that inherit from [CommandBase]().  Additionally, [ServiceCommand]() inherits `CommandBase`.

`Second` and `GetSuccessors` are extension methods that can be copied from the Peasy unit tests [project]();

To reiterate, each individual test should be [tested individually]() and then configuration tests independently as in the above configuration.  Because the configuration orchestrations have been thoroughly tested, you can trust that simply how the rules have been configured will be all you need to test rule configurations. -->