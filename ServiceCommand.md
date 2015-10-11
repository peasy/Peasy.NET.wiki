The service command is the actor responsible for orchestrating [initialization logic](), [validation]()/[business]() rule execution, and [data proxy]() invocation.  Service commands inherit from [Command]() and implement [ICommand], and are returned by the [public methods]() of [service base]().  You can also [create your own commands]() that implement [ICommand]() with execution orchestration as you see fit.

The service command is meant to serve as an easy way to serve up command functionality without the hassle of having to [create custom command classes].

The service command offers many contructor overloads, each requiring different variations of arguments of type ```Func``` and ```Action```.  This functional design pattern is used to support thread-safety.

