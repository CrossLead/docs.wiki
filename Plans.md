
# Plans

Plans are grouped into _Components_, _Tasks_, and _Events_.

## Components
* `planType: undefined`

Components are identified by having an empty `planType`.  Components represent higher-level plans -- things like projects, strategies, initiatives, and so on.


## Tasks
* `planType: 'TASKS', taskType: 'TASK'`

Tasks are identified by having their `planType` set to `TASK` and their `taskType` set to `TASK`.  Tasks can be thought of as the "details" of a component, or as the work needed to implement a component.  All tasks are in support of a component.

The people involved on a task are stored in the `assignments` property.  All users should be marked as a `participant` unless they are the overall task owner.

Tasks can be in various states as indicated by `taskStatus` -- i.e. whether it is in progress, completed, not-yet-started, and so on.  Additionally, if there are multiple users involved in a task (i.e., a "collaborative task"), then each user also has their own `taskStatus` under the `assignments` property.


## Events
* `planType: 'TASKS', taskType: 'EVENT'`

Events are identified by having their `planType` set to `TASK` and their `taskType` set to `EVENT`.  Events are used to represent things like imported calendar events and meetings.

