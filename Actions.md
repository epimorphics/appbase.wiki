In workbench type applications we often want to be able to fire off some long running piece of processing as a background task and return later to see the results, including any progress or error messages a long the way.  We also often need to be able configure such processing and create new configurations without writing new java code and restarting the application. 

The *Actions* subsystem provides support for this.

Key features are:

   * A uniform interface by which actions can report on progress and status and for that status to be later retrieved.
   * The ability to configure actions dynamically, allowing us to change action configuration parameters or create new actions as configured called to existing actions.
   * Ability to specify sequences of actions, in particular to invoke error reporting actions when an action fails (e.g. sending an email notification)
   * Primitive actions can be implemented as java code or shell script but actions can then wrap and chain calls to these primitives.
   * Assumes that there is a single non-distributed controller initiating the actions (although the work itself could be carried out by separate worker machines)

This is not a full blown workflow engine. 


