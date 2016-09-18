When a [service command](https://github.com/peasy/Peasy.NET/wiki/ServiceCommand) method accepting parameters (ids or [DTOs](https://github.com/peasy/Peasy.NET/wiki/Data-Transfer-Object-(DTO))) is invoked, those parameters are subjected to validation via the [command execution pipeline](https://github.com/peasy/Peasy.NET/wiki/command#command-execution-pipeline).  Validation rules are generally considered to be general rules about the data itself, such as field required rules, field length rules, etc.

Peasy supports easy validation integrity checks by applying your DTO properties with validation attributes.  You can apply your properties with any of the validation rules exposed in the [System.ComponentModel.DataAnnotations](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations(v=vs.110).aspx) assembly, or create your own validation attributes, as long as they inherit from [System.ComponentModel.DataAnnotations.ValidationAttribute](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.validationattribute(v=vs.110).aspx).  

More information on creating custom validation attributes can be found [here](https://msdn.microsoft.com/en-us/library/cc668224(v=vs.110).aspx).

Also, be sure to check out [business rules](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) if you aren't into data annotations.

Here's a sample DTO with validation attributes applied:
```c#
using System.ComponentModel.DataAnnotations;
   
public class Customer : Peasy.Core.IDomainObject<int>
{
    public int ID { get; set; }
    [Required]
    [StringLength(20)]
    public string Name { get; set; }
    [Required]
    public int Age { get; set; }
    public string City { get; set; }
}
```

In this example, any Customer DTO passed to the [InsertCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#insertcommand) or [UpdateCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#updatecommand) methods of a [service class](https://github.com/peasy/Peasy.NET/wiki/ServiceBase) will pass validation only if the value for Customer.Name is supplied and the length is less than or equal to 20 characters.  

Unfortunately in the above example, not supplying ```Name``` with a value will still allow validation to pass, even though it is applied with the [Required](https://msdn.microsoft.com/en-us/library/vstudio/system.componentmodel.dataannotations.requiredattribute(v=vs.100).aspx) attribute.  

This is due to a limitation of the Required Attribute itself.  Validation will also pass when the Required attribute is applied to non-generic numeric properties (Int, Decimal, etc.) and DateTime properties whose values are not set.   

To address this limitation, Peasy offers the [PeasyRequiredAttribute](https://github.com/peasy/Peasy.NET/wiki/Validation-Rules#peasyrequiredattribute).  

### Peasy Validation Attributes

#### [PeasyRequiredAttribute](https://github.com/peasy/Peasy.NET/blob/master/Peasy/Attributes/PeasyRequiredAttribute.cs)
Peasy offers the PeasyRequiredAttribute which when applied to string, DateTime, and non-generic numeric properties (Int, Decimal, etc.), validation will fail when these values are not set.

Here's an example:

```c#
public class Customer : Peasy.Core.IDomainObject<int>
{
    public int ID { get; set; }
    [PeasyRequired]
    public string Name { get; set; }
    [PeasyRequired]
    public int Age { get; set; }
    [PeasyRequired]
    public DateTime BirthDate { get; set; }
}
```

In this example, any Customer DTO passed to an [InsertCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#insertcommand) or [UpdateCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#updatecommand) method of a [service class](https://github.com/peasy/Peasy.NET/wiki/ServiceBase) will pass validation only if Customer.Name, Customer.Age, and Customer.BirthDate are set with non-empty string, non-zero, and non-default date values, respectively.