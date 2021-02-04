![peasy service async sequence](./CommandExecutionPipeline.svg)
<!-- ![peasy service async sequence](https://www.dropbox.com/s/53qqh7qxort0slc/peasyinsertasync.png?dl=0&raw=1) -->

This sequence diagram models the _asynchronous_ [command execution pipeline](https://github.com/peasy/Peasy.NET/wiki/commandbase#command-execution-pipeline) detailing the flow of calls between objects when the [command](https://github.com/peasy/Peasy.NET/wiki/commandbase) returned from the [ServiceBase.InsertCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#insertcommand) method is invoked.

### What's going on here?

1. A client application invokes [```ServiceBase.InsertCommand```](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#insertcommand), supplying a [DTO](https://github.com/peasy/Peasy.NET/wiki/Data-Transfer-Object-(DTO)).
2. ServiceBase creates an instance of [ExecutionContext](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#executioncontext).
3. ServiceBase creates an instance of [ServiceCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceCommand). Note that there are many constructor arguments left out for the sake of brevity.
4. The client is returned an instance of the service command created in step 3.
5. The client invokes [```ServiceCommand.ExecuteAsync```](https://github.com/peasy/Peasy.NET/wiki/commandbase#executeasync).
6. ServiceCommand invokes [```ServiceBase.OnInsertCommandInitializationAsync```](https://github.com/peasy/Peasy.NET/wiki/ServiceCommand#OnInsertCommandInitializationAsync), passing in the execution context created in step 2 and the DTO from step 1.
7. ServiceCommand invokes [```ServiceBase.OnInsertCommandGetRulesAsync```](https://github.com/peasy/Peasy.NET/wiki/ServiceCommand#OnInsertCommandGetRulesAsync), passing in the execution context created in step 2 and the DTO from step 1.
8. If any rules are returned from step 7, each one is validated, by invoking [```IRule.ExecuteAsync```](https://github.com/peasy/Peasy.NET/wiki/businessrules#executeasync).
9. If all rules are validated successfully:
   1. ServiceCommand invokes [```ServiceBase.OnInsertCommandValidationSuccessAsync```](https://github.com/peasy/Peasy.NET/wiki/ServiceCommand#OnInsertCommandValidationSuccessAsync), passing in the execution context create in step 2 and the DTO from step 1.
   2. ServiceBase invokes [```IDataProxy.InsertAsync```](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy#insertasync), passing in the DTO received from step 1.
   3. ServiceBase receives a new DTO instance created by ```IDataProxy.InsertAsync```.
   4. ServiceBase returns the new instance of the DTO to ServiceCommand.
   5. ServiceCommand instantiates an instance of [ExecutionResult](https://github.com/peasy/Peasy.NET/wiki/ExecutionResult), passing in the new DTO instance, and returns it to the client application.
10. If validation of any of the rules fail:
   1. ServiceCommand instantiates an instance of [ExecutionResult](https://github.com/peasy/Peasy.NET/wiki/ExecutionResult), passing in errors from all failed rules, and returns it to the client application.

By overriding methods of [ServiceBase](https://github.com/peasy/Peasy.NET/wiki/ServiceBase), namely `OnInsertCommandInitializationAsync`, `OnInsertCommandGetRulesAsync`, and `OnInsertCommandValidationSuccessAsync`, you have the opportunity to inject initialization logic, business rules, and command logic into the command execution pipeline, respectively.
