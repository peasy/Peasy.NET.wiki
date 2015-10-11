The service command is the actor responsible for orchestrating [initialization logic](), [validation]()/[business]() rule execution, and [data proxy]() invocation.  Service commands inherit from [Command]() and implement [ICommand], and are returned by the [public methods]() of [service base]().  You can also [create your own commands]() that implement [ICommand]() with execution orchestration as you see fit.

### Public methods

#### [Execute](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L16)

Executes initialization logic, validation and business rules, and the data proxy synchronously.

#### [ExecuteAsync](https://github.com/ahanusa/Peasy.NET/blob/master/Peasy.Core/Command.cs#L32)

Executes initialization logic, validation and business rules, and the data proxy asynchronously.

### Command execution pipeline

During command execution, initialization, validation and business rules, and data proxies are executed in a specific order (or sometimes not at all).  Through protected members of [ServiceBase](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase), you have the opportunity to manipulate the execution pipeline by adding initialization logic and wiring up business rules.  

This execution can occur synchronously or asynchronously.  Viewing the sequences for the [synchronous pipeline](https://github.com/ahanusa/Peasy.NET/wiki/The-synchronous-pipeline) and [asynchronous pipeline](https://github.com/ahanusa/Peasy.NET/wiki/The-asynchronous-pipeline) might help to visualize all of this.

### Creating your own command