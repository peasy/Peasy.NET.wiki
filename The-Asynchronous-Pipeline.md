![peasy service async sequence](https://www.dropbox.com/s/53qqh7qxort0slc/peasyinsertasync.png?dl=0&raw=1)

This sequence diagram models the _asynchronous_ [command execution pipeline](https://github.com/peasy/Peasy.NET/wiki/commandbase#command-execution-pipeline) detailing the flow of calls between objects when the [command](https://github.com/peasy/Peasy.NET/wiki/commandbase) returned from the [ServiceBase.InsertCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#insertcommand) method is invoked.

### What's going on here?

1. A client application invokes [```ServiceBase.InsertCommand```](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#insertcommand), supplying a [DTO](https://github.com/peasy/Peasy.NET/wiki/Data-Transfer-Object-(DTO)).
2. ServiceBase creates an instance of [ExecutionContext](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#executioncontext).
3. ServiceBase creates an instance of [ServiceCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceCommand). Note that there are many constructor arguments left out for the sake of brevity.  You can learn more [here](https://github.com/peasy/Peasy.NET/wiki/ServiceCommand).
4. The client is returned an instance of the service command created in step 3.
5. The client invokes [```ServiceCommand.ExecuteAsync```](https://github.com/peasy/Peasy.NET/wiki/commandbase#executeasync).
6. ServiceCommand invokes [```ServiceBase.OnInsertCommandInitializationAsync```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L78), passing in the execution context created in step 2.
7. ServiceCommand invokes [```ServiceBase.GetBusinessRulesForInsertAsync```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L163), passing in the execution context created in step 2.
8. If any rules are returned from step 7, each one is validated, by invoking [```IRule.ValidateAsync```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/IRule.cs#L14).
9. If all rules are validated successfully:
   1. ServiceCommand invokes [```ServiceBase.InsertAsync```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L487), passing in the DTO supplied in step 1.
   2. ServiceBase invokes [```IDataProxy.InsertAsync```](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy#insertasync), passing in the DTO received from step i.
   3. ServiceBase receives a new instance of a DTO created by ```IDataProxy.InsertAsync```.
   4. ServiceBase returns the new instance of the DTO to ServiceCommand.
   5. ServiceCommand instantiates an instance of [ExecutionResult](https://github.com/peasy/Peasy.NET/wiki/ExecutionResult), passing in the new instance of the DTO, and returns it to the client application.
10. If validation of any of the rules fail:
   1. ServiceCommand instantiates an instance of [ExecutionResult](https://github.com/peasy/Peasy.NET/wiki/ExecutionResult), passing in errors from all failed rules, and returns it to the client application. 

By overriding methods of [ServiceBase](https://github.com/peasy/Peasy.NET/wiki/ServiceBase), namely [OnInsertCommandInitializationAsync](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L78), [GetBusinessRulesForInsertAsync](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L163), and [InsertAsync](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L487), you have the opportunity to inject initialization logic, business rules, and command logic into the command execution pipeline, respectively.  

With regard to business rule execution, notice that ```IRule.ValidateAsync``` is invoked.  When [creating business rules](https://github.com/peasy/Peasy.NET/wiki/Business-Rules#creating-a-business-rule) that derive from [RuleBase](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/RuleBase.cs), it is important to override [```OnValidateAsync```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/RuleBase.cs#L114) when you want them subjected to the asynchronous pipeline.

It is important to note that you must follow convention when wanting to partake in the asynchronous execution pipeline for a particular ServiceBase command method, being sure to override the correct methods.  For example, when wanting to manipulate the [ServiceBase.UpdateCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#updatecommand) pipeline, you must be sure to override the correct methods, namely [OnUpdateCommandInitializationAsync](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L97), [GetBusinessRulesForUpdateAsync](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L179), and [UpdateAsync](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L495).  The same convention follows for [ServiceBase.GetByAllCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#getallcommand), [ServiceBase.GetByIDCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#getbyidcommand), and [ServiceBase.DeleteCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#deletecommand).