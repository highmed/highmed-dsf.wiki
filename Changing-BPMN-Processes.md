A service task of a deployed process can be overwritten using the plugin interface. An example can be found in the module `dsf-bpe > dsf-bpe-process-plugin-example > dsf-bpe-process-service-overwrite`.

A plugin has as its only dependency the process module which contains the service task to be overwritten.

For a plugin replacing one service task, two new files must be generated:
- A new service task extending the task it overwrites. The method to be overwritten is `doExecute(DelegateExecution execution)`.
- A new configuration file containing a method with return type of the service task to be overwritten and returning a bean of the new service task. This method has the be annotated with `@Primary`.

