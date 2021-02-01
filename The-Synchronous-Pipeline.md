![peasy service sync sequence](https://www.dropbox.com/s/yun8d57cz6sr89b/peasyinsertsync.png?dl=0&raw=1)

This sequence diagram models the synchronous [command execution pipeline](https://github.com/peasy/Peasy.NET/wiki/commandbase#command-execution-pipeline) detailing the flow of calls between objects when the [command](https://github.com/peasy/Peasy.NET/wiki/commandbase) returned from the [ServiceBase.InsertCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#insertcommand) method is invoked.

### What's going on here?

1. A client application invokes [```ServiceBase.InsertCommand```](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#insertcommand), supplying a [DTO](https://github.com/peasy/Peasy.NET/wiki/Data-Transfer-Object-(DTO)).
2. ServiceBase creates an instance of [ExecutionContext](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#executioncontext).
3. ServiceBase creates an instance of [ServiceCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceCommand). Note that there are many constructor arguments left out for the sake of brevity.  You can learn more [here](https://github.com/peasy/Peasy.NET/wiki/ServiceCommand).
4. The client is returned an instance of the service command created in step 3.
5. The client invokes [```ServiceCommand.Execute```](https://github.com/peasy/Peasy.NET/wiki/commandbase#execute).
6. ServiceCommand invokes [```ServiceBase.OnInsertCommandInitialization```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L68), passing in the execution context created in step 2.
7. ServiceCommand invokes [```ServiceBase.GetBusinessRulesForInsert```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L155), passing in the execution context created in step 2.
8. If any rules are returned from step 7, each one is validated, by invoking [```IRule.Validate```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/IRule.cs#L13).
9. If all rules are validated successfully:
   1. ServiceCommand invokes [```ServiceBase.Insert```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L447), passing in the DTO supplied in step 1.
   2. ServiceBase invokes [```IDataProxy.Insert```](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy#insert), passing in the DTO received from step i.
   3. ServiceBase receives a new instance of a DTO created by ```IDataProxy.Insert```.
   4. ServiceBase returns the new instance of the DTO to ServiceCommand.
   5. ServiceCommand instantiates an instance of [ExecutionResult](https://github.com/peasy/Peasy.NET/wiki/ExecutionResult), passing in the new instance of the DTO, and returns it to the client application.
10. If validation of any of the rules fail:
   1. ServiceCommand instantiates an instance of [ExecutionResult](https://github.com/peasy/Peasy.NET/wiki/ExecutionResult), passing in errors from all failed rules, and returns it to the client application. 

By overriding methods of [ServiceBase](https://github.com/peasy/Peasy.NET/wiki/ServiceBase), namely [OnInsertCommandInitialization](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L68), [GetBusinessRulesForInsert](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L155), and [Insert](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L447), you have the opportunity to inject initialization logic, business rules, and command logic into the command execution pipeline, respectively.  

With regard to business rule execution, notice that ```IRule.Validate``` is invoked.  When [creating business rules](https://github.com/peasy/Peasy.NET/wiki/Business-Rules#creating-a-business-rule) that derive from [RuleBase](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/RuleBase.cs), it is important to override [```OnValidate```](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/RuleBase.cs#L112) when you want them subjected to the synchronous pipeline.

It is important to note that you must follow convention when wanting to partake in the synchronous execution pipeline for a particular ServiceBase command method, being sure to override the correct methods.  For example, when wanting to manipulate the [ServiceBase.UpdateCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#updatecommand) pipeline, you must be sure to override the correct methods, namely [OnUpdateCommandInitialization](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L87), [GetBusinessRulesForUpdate](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L171), and [Update](https://github.com/peasy/Peasy.NET/blob/master/src/Peasy/Peasy/ServiceBase.cs#L455).  The same convention follows for [ServiceBase.GetByAllCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#getallcommand), [ServiceBase.GetByIDCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#getbyidcommand), and [ServiceBase.DeleteCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#deletecommand).