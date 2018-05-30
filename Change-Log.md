# January 29, 2018
[Tasks](https://github.com/CrossLead/docs/wiki/Plans#tasks):
- `teamId` became `teamIds` to support multiple teams per task. This change is backwards compatible such that sending a single `teamId` will set `teamIds` to an array consisting of the single `teamId` value.

Teams and [Tasks](https://github.com/CrossLead/docs/wiki/Plans#tasks):
- `planLayerId` is deprecated due to change in meaning of layers. Formerly, entities were only associated with a single layer. Now, entities can be associated with several layers (many-to-many relationship) and must be associated in the UI. Setting `planLayerId` via API will result in a no-op, meaning that entities created via API will _not_ be created with a layer.

# May 30, 2018

[Plans](https://github.com/CrossLead/docs/wiki/Plans):
"Components" have been renamed to "Projects".

- `taskType` is no longer necessary and `planType` has been simplified to be `PROJECT`, `TASK`, or `EVENT`.