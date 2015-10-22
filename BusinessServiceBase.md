[BusinessServiceBase](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs) is a custom implementation of [ServiceBase](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase) which offers additional opinionated functionality.

* [Creating a business service](https://github.com/ahanusa/Peasy.NET/wiki/BusinessServiceBase#creating-a-business-service)
* [Concurrency handling](https://github.com/ahanusa/Peasy.NET/wiki/BusinessServiceBase#concurrency-handling)
* [Opt-out field update support](https://github.com/ahanusa/Peasy.NET/wiki/BusinessServiceBase#opt-out-field-update-support)
* [Reverting nullable foreign key properties from _0_ to NULL](https://github.com/ahanusa/Peasy.NET/wiki/BusinessServiceBase#reverting-nullable-foreign-key-properties-from-0-to-null)

#### Creating a business service

To create a business service, you must inherit from the abstract class [Peasy.BusinessServiceBase](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs).  There are 3 contractual obligations to fulfill when inheriting from this class:

1. Create a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) - your DTO will define an ID property which will need to be specified as the ```TKey``` generic parameter.  Optionally have your DTO implement [IVersionContainer](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/IVersionContainer.cs) to participate in [concurrency handling](https://github.com/ahanusa/Peasy.NET/wiki/BusinessServiceBase#concurrency-handling).
2. Create a [data proxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy) that implements [```IServiceDataProxy<T, TKey>```](https://github.com/ahanusa/Peasy.NET/wiki/IServiceDataProxy) or by creating a data proxy that inherits from one of [these](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy#available-concrete-implementations) classes.
3. Create a class that inherits BusinessServiceBase, specify the DTO (```T```) and ID (```TKey```) as the generic type arguments, respectively, and require the data proxy as a constructor argument, passing it to the base class constructor.

Here's an example:
```c#
public class CustomerService : Peasy.BusinessServiceBase<Customer, int>
{
    public CustomerService(Peasy.Core.IServiceDataProxy<Customer, int> dataProxy) : base(dataProxy)
    {
    }
}
```
The CustomerService class inherits from [Peasy.BusinessServiceBase](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs), specifying the ```Customer``` DTO as the ```T ``` argument and an ```int``` for the ```TKey``` argument.  Specifying these values creates strongly typed command method signatures.  In addition, a required constructor argument of ```IServiceDataProxy<Customer, int>``` must be passed to the constructor of BusinessServiceBase.

#### Concurrency Handling 

[Concurrency](https://en.wikipedia.org/wiki/Concurrency_control) handling ensures that updates to a data store don't clobber changes made by other users.  BusinessServiceBase supports concurrency handling via a first-write-wins scenario.

Concurrency handling can be easily achieved by [creating a concrete implementation of BusinessServiceBase](https://github.com/ahanusa/Peasy.NET/wiki/BusinessServiceBase#creating-a-business-service) and having the dependent [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) implement [IVersionContainer](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/IVersionContainer.cs).

BusinessServiceBase overrides [ServiceBase.Update](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L455) and [ServiceBase.UpdateAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L495) providing it's own implementations [here](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs#L46) and [here](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs#L75), respectively.  These methods check whether the supplied DTO implements the IVersionContainer interface.  If it does, they compare the [```Version```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/IVersionContainer.cs#L11) value against the value that is currently in the data store.  In the event that the versions are different, BusinessServiceBase throws a [ConcurrencyException](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/Exception/ConcurrencyException.cs), otherwise it allows execution flow to continue.

It is important to note that the [data proxy](https://github.com/ahanusa/Peasy.NET/wiki/Data-Proxy) that is injected into an instance of the BusinessServiceBase must handle the updating and retrieval of the DTO.```Version``` property for concurrency to work properly.

#### Opt-out field update support

When your service classes expose [DTOs](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)), they might be revealing a lot of data that shouldn't necessarily be updatable.  Take time stamp fields like created and updated dates for example.  These are fields that while potentially useful to clients, shouldn't necessarily be updatable by clients.  Statuses are another good example, as you probably don't want clients changing these values, but rather your own business logic in the form of a workflow or similar.

BusinessServiceBase provides opt-out support that prevents changes of certain fields of DTOs.  This can be easily achieved by applying the [System.ComponentModel.DataAnnotations.Editable](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.editableattribute(v=vs.110).aspx) attribute to any properties in your DTOs that you want to opt-out of during the update process.

BusinessServiceBase overrides [ServiceBase.Update](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L455) and [ServiceBase.UpdateAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L495) providing it's own implementations [here](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs#L46) and [here](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/BusinessServiceBase.cs#L75), respectively.  These methods first query the current DTO representation from the data store, scan the supplied DTO argument for any properties applied with the ```Editable(false)``` attribute, and reverts each property value back to its current state in the data store.

Here's an example of a DTO with the ```Editable(false)``` attribute applied:

```c#
public class InventoryItem : IDomainObject<long>, IVersionContainer
{
    public long InventoryItemID { get; set; }

    [Range(0, double.MaxValue, ErrorMessage = "Quantity on Hand must be a non-negative value")]
    [Display(Name = "Quantity on Hand")]
    public decimal QuantityOnHand { get; set; }

    public long ProductID { get; set; }

    public override long ID
    {
        get { return InventoryItemID; }
        set { InventoryItemID = value; }
    }

    [Editable(false)]
    public string Version
    {
        get; set;
    }
}
```

In this example, the ```Version``` property is applied with the ```Editable(false)``` attribute to prevent clients from updating it.

#### Reverting nullable foreign key properties from _0_ to NULL

In most databases, foreign key values cannot be zero due to foreign key constraints.  Because you sometimes can't control what the clients does to your [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) when it is in its their possession, its often a good idea to assume that clients will modify certain values your DTO with bad data unintentionally.

Without pointing fingers, there are many control toolkits out there that often don't do so well with null values.  These controls often times like to set null values to _0_.  When these modified DTOs reach your execution pipeline and it's time to persist the DTO in the data store, you only have foreign key exceptions to look forward to.

To prevent this from happening, you can apply your nullable foreign key properties on your DTOs with the [PeasyForeignKeyAttribute](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy/Attributes/PeasyForeignKeyAttribute.cs).  Applying this attribute to your nullable foreign key properties on your DTOs will ensure that they are always reverted to a _null_ value should they contain a _0_ value.

Here is an example:

```c#
public class OrderItem : IDomainObject<long>
{
    public long OrderItemID { get; set; }

    [PeasyForeignKey, PeasyRequired]
    public long? OrderID { get; set; }

    [PeasyForeignKey, PeasyRequired, Editable(false)]
    public long? ProductID { get; set; }

    [Range(1, double.MaxValue, ErrorMessage = "Quantity must be greater than 0")]
    public decimal Quantity { get; set; }

    public decimal Amount { get; set; }

    public decimal Price { get; set; }

    [Editable(false)]
    public DateTime? BackorderedDate { get; set; }

    [Editable(false)]
    public DateTime? ShippedDate { get; set; }

    [Editable(false)]
    public DateTime? SubmittedDate { get; set; }
    
    [Editable(false)]
    public long OrderStatusID { get; set; }

    public override long ID
    {
        get { return OrderItemID; }
        set { OrderItemID = value; }
    }
}
```

In this example, the nullable foreign key properties ```OrderID``` and ```ProductID``` are applied with PeasyForeignKey Attribute, and will therefore be set to ```null``` in the event that they contain ```0``` during an update.