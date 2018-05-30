
# Plans

Plans are grouped into _Projects_, _Tasks_, and _Events_.

## Projects
* `planType: 'PROJECT'`

Tasks are identified by having their `planType` set to `PROJECT`.  Projects represent higher-level plans -- things like projects, strategies, initiatives, and so on.


## Tasks
* `planType: 'TASK'`

Tasks are identified by having their `planType` set to `TASK`.  Tasks can be thought of as the "details" of a component, or as the work needed to implement a component.  All tasks are in support of a component.

The people involved on a task are stored in the `assignments` property.  All users should be marked as a `participant` unless they are the overall task owner.

Tasks can be in various states as indicated by `taskStatus` -- i.e. whether it is in progress, completed, not-yet-started, and so on.  Additionally, if there are multiple users involved in a task (i.e., a "collaborative task"), then each user also has their own `taskStatus` under the `assignments` property.


## Events
Please see the [Streaming Calendar Events API](Calendar-Events) endpoint documentation.

