![peasy service async sequence](https://www.dropbox.com/s/53qqh7qxort0slc/peasyinsertasync.png?dl=0&raw=1)

This sequence diagram models the asynchronous [command execution pipeline](https://github.com/ahanusa/Peasy.NET/wiki/Command#command-execution-pipeline) of [ServiceBase.InsertCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#insertcommand).  This particular diagram models the flow of calls between classes when [Command.ExecuteAsync]() is invoked.

### What's going on here?

1. A client application invokes [```ServiceBase.InsertCommand```](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#insertcommand), supplying a [DTO](https://github.com/ahanusa/Peasy.NET/wiki/Data-Transfer-Object-(DTO)).
2. ServiceBase creates an instance of [ExecutionContext](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#executioncontext).
3. ServiceBase creates an instance of [ServiceCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceCommand). Note that there are many constructor arguments left out for the sake of brevity.  You can learn more [here](https://github.com/ahanusa/Peasy.NET/wiki/ServiceCommand).
4. The client is returned an instance of the service command created in step 3.
5. The client invokes ```ServiceCommand.ExecuteAsync```.
6. ServiceCommand invokes ```ServiceBase.OnInsertCommandInitializationAsync```, passing in the execution context created in step 2.
7. ServiceCommand invokes ```ServiceBase.GetBusinessRulesForInsertAsync```, passing in the execution context created in step 2.
8. If any rules are returned from step 7, each one is validated, by invoking ```IRule.ValidateAsync```.
9. If all rules are validated successfully:
   1. ServiceCommand invokes ```ServiceBase.InsertAsync```, passing in the DTO supplied in step 1.
   2. ServiceBase invokes ```IDataProxy.InsertAsync```, passing in the DTO received from step i.
   3. ServiceBase receives a new instance of a DTO created by ```IDataProxy.InsertAsync```.
   4. ServiceBase returns the new instance of the DTO to ServiceCommand.
   5. ServiceCommand instantiates an instance of [ExecutionResult](), passing in the new instance of the DTO, and returns it to the client application.
10. If validation of any of the rules fail:
   1. ServiceCommand instantiates an instance of [ExecutionResult](), passing in errors from all failed rules, and returns it to the client application. 

By overriding methods of [ServiceBase](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase), namely [OnInsertCommandInitializationAsync](), [GetBusinessRulesForInsertAsync](), and [InsertAsync](), you have the opportunity to inject initialization logic, business rules, and command logic into the command execution pipeline, respectively.  

With regard to business rule execution, notice that ```IRule.ValidateAsync``` is invoked.  When [creating business rules](https://github.com/ahanusa/Peasy.NET/wiki/Business-Rules#creating-a-business-rule) that you want subjected to the asynchronous pipeline, it is important to override ```OnValidateAsync``` as this method is invoked by ```ValidateAsync```.

It is important to note that you must follow convention when wanting to partake in the asynchronous execution pipeline for a particular ServiceBase command method, being sure to override the correct methods.  For example, when wanting to manipulate the [ServiceBase.UpdateCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#updatecommand) pipeline, you must be sure to override the correct methods, namely [OnUpdateCommandInitializationAsync](), [GetBusinessRulesForUpdateAsync](), and [UpdateAsync]().  The same convention follows for [ServiceBase.GetByAllCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#getallcommand), [ServiceBase.GetByIDCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#getbyidcommand), and [ServiceBase.DeleteCommand](https://github.com/ahanusa/Peasy.NET/wiki/ServiceBase#deletecommand).