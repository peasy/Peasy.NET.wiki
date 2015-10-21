The Peasy Framework considers the data transfer object (DTO) to be the currency of exchange.  The DTO flows from a [service command method](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#public-methods) to a [data proxy](https://github.com/ahanusa/Peasy.NET/wiki/data-proxy) and back.  During this flow, DTOs are subjected to [validation](https://github.com/ahanusa/Peasy.NET/wiki/Validation-Rules) and [business rules](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules) via the [command execution pipeline](https://github.com/ahanusa/Peasy.NET/wiki/command#command-execution-pipeline).  Successful execution of these rules allows [command](https://github.com/ahanusa/Peasy.NET/wiki/Command) execution to succeed.

DTOs should be simple property bags and should not contain any business logic directly in the class.  Business logic should be stored in [business rules](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules), commands, or exposed in the form of extension methods.  This promotes clarity and a clearer separation of concerns.

Here is a sample DTO:
```c#
    public class Customer: Peasy.Core.IDomainObject<int>
    {
        public int ID { get; set; }
        public string Name { get; set; }
        public string City { get; set; }
    }
```

Notice that the Customer DTO implements [```IDomainObject<TKey>```](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/IDomainObject.cs).  This interface exposes an ID field which Peasy relies on and becomes the type specified in ```TKey```.

DTOs should also map directly to a data store entity (database table, document, etc.).  While a DTO can map across multiple data store entities, it is encouraged to keep a 1-1 mapping between DTO and data store entity for clarity purposes.  

Also note that the Customer DTO does not expose lists of children (or aggregates).  Peasy was designed to free ourselves from complications we often face in [domain-driven](https://en.wikipedia.org/wiki/Domain-driven_design) designs, and favors a more [linear approach](https://github.com/ahanusa/Peasy.NET/wiki/Linear-design-approach) to design and development.

### What if my DTO.ID property isn't named "ID"?

In this scenario, all that needs to be done is to create an ID property on your DTO with a name of your choosing and marshal that call to IDomainObject.ID.

Here's an example: 

```c#
    public class Customer: Peasy.Core.IDomainObject<int>
    {
        public int ID { get; set; }
        public string Name { get; set; }
        public string City { get; set; }
        public int CustomerID
        {
            get { return ID; }
            set { ID = value; }
        }
    }
```