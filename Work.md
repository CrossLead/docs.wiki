
# Work

The work collection contains various types of things that need to be done.  Work instances are grouped into _Projects_, _Tasks_, and _Events_.

## Projects
* `workType: 'PROJECT'`

Tasks are identified by having their `workType` set to `PROJECT`.  Projects represent higher-level plans -- things like projects, strategies, initiatives, and so on.


## Tasks
* `workType: 'TASK'`

Tasks are identified by having their `workType` set to `TASK`.  Tasks can be thought of as the "details" of a project, or as the work needed to implement a project.  All tasks are in support of a project.

The people involved on a task are stored in the `assignments` property.  All users should be marked as a `participant` unless they are the overall task owner.

Tasks can be in various states as indicated by `taskStatus` -- i.e. whether it is in progress, completed, not-yet-started, and so on.  Additionally, if there are multiple users involved in a task (i.e., a "collaborative task"), then each user also has their own `taskStatus` under the `assignments` property.


## Events
* `workType: 'EVENT'`
Please see the [Streaming Calendar Events API](Calendar-Events) endpoint documentation.

## Historical Note

Work used to be called Plan since Projects, Events, and Tasks are all types of plans.  However, we now also have a [Plan](Plans) collection which is a collection of plan-like items which are now called Work.

