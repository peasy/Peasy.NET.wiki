The Peasy Framework considers the data transfer object (DTO) to be the currency of exchange.  The DTO flows from a service command (link here) to a data proxy (link here) and back.  During this flow, DTOs are subjected to [validation](https://github.com/ahanusa/Peasy.NET/wiki/Validation-Rules) and business rules (link here).  Successful execution of these rules allows invocation of data proxy methods.

DTOs should be simple property bags and should not contain any business logic directly in the class.  Business logic should be stored in business rules (link here) or in the form of extension methods.  This promotes clarity, testability, and reusability.

Here is a sample DTO:
```c#
    public class Person : Peasy.Core.IDomainObject<int>
    {
        public int ID { get; set; }
        public string Name { get; set; }
        public string City { get; set; }
    }
```

Notice that the Person DTO implements IDomainObject.  IDomainObject exposes and ID field which Peasy relies on.

DTOs should also map directly to a data store (database table, document, etc.).  While a DTO can map across multiple data stores, it is encouraged to keep the mapping between DTO and data store to 1-1 for clarity purposes.