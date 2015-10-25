Peasy was designed from the ground up following the [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)) design principles.  As a result, testing your classes that derive from and implement peasy classes and interfaces is easy.

This document provides guidance and examples of how to test your concrete implementations of peasy actors that should be tested.  Note that these tests use a handy assertion framework called [shouldly](https://github.com/shouldly/shouldly).

### Testing Rules

Given the following business rule ...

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

And testing it out...

```c#
var rule = new CustomerAgeVerificationRule(DateTime.Now.AddYears(-19));
rule.Validate().IsValid.ShouldBe(false);
rule.Validate().ErrorMessage.ShouldBe("New users must be at least 18 years of age");

var rule = new CustomerAgeVerificationRule(DateTime.Now.AddYears(-18));
rule.Validate().IsValid.ShouldBe(true);
rule.Validate().ErrorMessage.ShouldBeEmpty();
```

### Testing Commands

Given the following command

### Testing Service Commands