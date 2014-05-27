In workbench type applications we often want to be able to fire off some long running piece of processing as a background task and return later to see the results, including any progress or error messages a long the way.  We also often need to be able configure such processing and create new configurations without writing new java code and restarting the application. 

The *Actions* subsystem provides support for this.

Key features are:

   * A uniform interface by which actions can report on progress and status and for that status to be later retrieved.
   * The ability to configure actions dynamically, allowing us to change action configuration parameters or create new actions as configured called to existing actions.
   * Ability to specify sequences of actions, in particular to invoke error reporting actions when an action fails (e.g. sending an email notification)
   * Primitive actions can be implemented as java code or shell script but actions can then wrap and chain calls to these primitives.
   * Assumes that there is a single non-distributed controller initiating the actions (although the work itself could be carried out by separate worker machines)

This is not a full blown workflow engine. 

## Action

The interface for actions is:

   JsonObject run(JsonObject parameters, ProgressMonitorReporter monitor)

This passes in general and run specific configuration as a JSON object, runs the action recording progress in the given monitor and can return information on the run as another JSON object.

In addition actions can have triggers, a timeout value (millisecond resolution) and an associated action to run in the event of an error.

## ActionManager

This is a appbase component that manages the set of known actions through which actions can be invoked.

Actions are normally defined using JSON configuration files and the ActionManager can be configured to dynamically monitor a directory for such configuration files. So a typically app.conf entry for an ActionManager is:

```
aman = com.epimorphics.appbase.tasks.ActionManager
aman.directory         = /opt/dms/conf/actions
aman.logFile           = /var/opt/dms/log/actions.log
aman.traceDir          = /var/opt/dms/traces
aman.scanInterval      = 4000
#aman.productionMode    = true
```

It is also possible to programmatically register actions with the ActionManager.

The primary interface for running actions is:

   ActionExecution runAction(Action action, JsonObject parameters)

The given runtime parameters will augment and override any action configuration parameters passed to the Action's `run` interface. It is possible to specify the action by name and have the ActionManager locate it. It is also possible to pass in an external progress monitor for the action to report to.

The ActionManager is able to retrieve all currently executing actions and recently completed actions. It can be (TBD) configured to keep records of historic actions as files.

The start and finish of each action (along with the associated parameters) can be logged to a configured log file (in addition to being logged in the main webapp log).

## Events and triggers

Mostly actions are run by some user interface affordance which eventually calls `runAction`.

However, we also need the option to trigger an action through some external event (e.g. a POST to some web service endpoint, a file appearing in some monitored directory, a timer). This is supported through the following ActionManager call:

    fireEvent(String event, JsonObject parameters)

The event comprises a name and an optional set of parameters (as a JSON object).

Actions optionally support an `ActionTrigger` which matches events and determines if the action should be fired.  The simplest default trigger is a regex match to the event name though the `ActionTrigger` interface allows for more sophisticated matching in the future.
   
## Specifying actions



