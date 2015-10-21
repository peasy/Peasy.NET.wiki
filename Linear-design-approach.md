Peasy was designed to free ourselves from complications we often face in [domain-driven](https://en.wikipedia.org/wiki/Domain-driven_design) designs, and favors a more _linear_ approach to design and development.

What do we mean by a _linear_ approach?  Basically we mean keeping 1-1 mappings between DTOs and data store entities (database tables, documents, etc.) because doing so greatly simplifies insert, update, and delete logic in the peasy framework.  This can be attributed to the fact that during one of these operations, you don't have to inspect a DTO for the existence of children (the case for inserts and deletes) or the existence of dirty children (the case for updates).

Let's take an in-depth look at this example.  Suppose your database contains tables to represent customers, orders, and order items.  Now let's suppose that we have DTOs to represent these tables and their relations to each other by exposing a Customer DTO that exposes a list of Order DTOs, and each Order DTO exposing a list of OrderItem DTOs.  

Here's a code sample:

```c#
public class Customer
{
    public int ID { get; set; }
    public string Name { get; set; }
    public List<Order> Orders { get; set; }
}

public class Order
{
    public int ID { get; set; }
    public decimal Amount { get; set; }
    public DateTime OrderDate { get; set; }
    public List<OrderItem> OrderItems { get; set; }
}

public class OrderItem
{
    public int ID { get; set; }
    public decimal Amount { get; set; }
    public int StatusID { get; set; }
}
```

Now let's suppose you have created a customer service, exposing an UpdateCommand method that accepts an instance of CustomerDTO as an argument.  To update it, you are now responsible for looping through each OrderDTO in the Customer.Orders list, checking for new orders (which would call for an insert operation), checking to see that orders haven't been removed (which would call for a delete operation), or checking to see that data has changed (which would call for an update operation).  This same logic then would have to be applied to OrderItem DTO instances stored in each Order DTO.

While you could just ignore children during an update operation against the customers service, you are still left with a customer DTO with dangling properties that have little to no context within an update operation, which [smells]().  You could also create different Customer DTOs that expose children of different nesting levels, but then you're left with many different Customer DTO implementations that leave a developer unsure when to use which one, etc.

An exception to all of this would be an implementation of [CQRS](), where nested DTOs would be fine as you would have specific handlers executing specific commands that accept specific DTOs as arguments.  While the peasy framework could easily support a CQRS implementation, we are really arguing from a more traditional CRUD style type of application.

When you keep your DTOs linear, your intentions about its usage are always clear.  Therefore, it is recommended that [DTOs](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)) map directly to a data store entity (database table, document, etc.).  While a DTO can map across multiple data store entities, it is encouraged to keep a 1-1 mapping between DTO and data store entity.  

So how do we get around this design issue with peasy?

Mention something about CQRS being an exception to this rule.



### Handling parent / child scenarios 