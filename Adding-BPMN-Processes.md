This wiki entry walks through the steps to add a new BPMN2 process to the server.

## Maven Submodule
To add a new process you have top add a new maven submodule to the folder `dsf-bpe` following the naming schema `dsf-bpe-process-<name>`. You can use the existing module `dsf-bpe-process-ping` as an example.

The only dependency needed is:
```
<dependency>
  <groupId>org.highmed.dsf</groupId>
  <artifactId>dsf-bpe-process-base</artifactId>
</dependency>
```

Create a source code package `org.highmed.dsf.bpe` and the following subpackages:
* `spring.config`
* `plugin`
* `service`
* `message` (only needed if your processes send messages)

## Spring Configuration
* Create a spring configuration class according to `PingConfig` in the package `spring.config`

## BPMN2 Processes & FHIR Task Resources
* Processes can only be initiated by using a message start event (the message has to be a FHIR task resource and is pushed from the FHIR endpoint to the BPE using a websocket connection)
* Create a FHIR profile which is derived from the profile `dsf-fhir > dsf-fhir-server > resources > fhir > StructureDefinition > highmed-task-base-0.1.0.xml`
* Create in the test resources folder an example fhir task resource to start the process (following `start-process-task.example.json`):
  * The element `instantiatesUri` should follow the naming schema `http://highmed.org/bpe/Process/<process-id>/<process-version>`
  * The element `input.valueString` of the input with code `message-name` should match the message name of the BPMN2 start event

## Plugin
* Add the BPMN2 processes you want to execute to the main resources folder of your maven submodule
* Copy/paste the `PingPlugin` to the `plugin`package and adapt it according to the new BPMN files in the resources folder
* Add the plugin as bean to the spring configuration class created before

## Services
* To execute a service task, copy/paste the class `LogPing` and adapt accordingly
* Each service task class has to inherit from `AbstractServiceDelegate`
* Add the service class as bean to the spring configuration class created before
* The framework sets before starting a process the following process variables (to be retrieved and modified):
  * `VARIABLE_TASK`: holds the task which started this process
  * `VARIABLE_LEADING_TASK`: if the currently running process is a subprocess, this variable holds the task which started the parent process
  * `VARIABLE_PROCESS_OUTPUTS`: holds the outputs that are written to the output elements of process initiating task (only if the process finishes successfully)
* The framework takes care of setting the state of the fhir task resource as `IN_PROGRESS`, `COMPLETED` or `FAILED`.

## Messages

