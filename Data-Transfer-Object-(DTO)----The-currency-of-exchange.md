The Peasy Framework considers the data transfer object (DTO) to be the currency of exchange.  The DTO flows from a service command (link here) to a data proxy (link here) and back.  During this flow, DTOs are subjected to [validation](https://github.com/ahanusa/Peasy.NET/wiki/Validation-Rules) and business rules (link here).  Successful execution of these rules allows the invocation of data proxy methods.

DTOs should be simple property bags and should not contain any business logic directly in the class.  Business logic should be stored in business rules (link here) or exposed in the form of extension methods.  This promotes clarity and a clearer separation of concerns.

Here is a sample DTO:
```c#
    public class Person : Peasy.Core.IDomainObject<int>
    {
        public int ID { get; set; }
        public string Name { get; set; }
        public string City { get; set; }
    }
```

Notice that the Person DTO implements IDomainObject.  IDomainObject exposes an ID field which Peasy relies on.

DTOs should also map directly to a data store entity (database table, document, etc.).  While a DTO can map across multiple data store entities, it is encouraged to keep a 1-1 mapping between DTO and data store entity for clarity purposes.

# What if my DTO doesn't have an ID property that maps to a data store entity ID?

In this scenario, all that needs to be done is to create an ID property on your DTO with a name of your choosing and marshal that call to IDomainObject.ID.

Here's an example: 

```c#
    public class Person : Peasy.Core.IDomainObject<int>
    {
        public int ID { get; set; }
        public string Name { get; set; }
        public string City { get; set; }
        public int PersonID
        {
            get { return ID; }
            set { ID = value; }
        }
    }
```