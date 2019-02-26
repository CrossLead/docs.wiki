# February 25, 2019
New V2 API:
- Due to the breaking changes described below, we have sunsetted the previous V1 version of the API
- Please use the new V2 endpoint in the format of `https://{yourdomain}.crosslead.com/v2`, e.g. https://platform.crosslead.com/v2
  - Technical documentation also available in above link

[Work](https://github.com/CrossLead/docs/wiki/Work):
- The previous [Plans endpoint](https://github.com/CrossLead/docs/wiki/Plans) was renamed to [Work](https://github.com/CrossLead/docs/wiki/Work) to better reflect individual units of work (e.g. projects, tasks, and events)
- Plans were re-envisioned to reflect a collection of Work items. To that end, there is a new Plans (plural "s") endpoint

# January 29, 2018
[Tasks](https://github.com/CrossLead/docs/wiki/Plans#tasks):
- `teamId` became `teamIds` to support multiple teams per task. This change is backwards compatible such that sending a single `teamId` will set `teamIds` to an array consisting of the single `teamId` value.

Teams and [Tasks](https://github.com/CrossLead/docs/wiki/Plans#tasks):
- `planLayerId` is deprecated due to change in meaning of layers. Formerly, entities were only associated with a single layer. Now, entities can be associated with several layers (many-to-many relationship) and must be associated in the UI. Setting `planLayerId` via API will result in a no-op, meaning that entities created via API will _not_ be created with a layer.

# May 30, 2018

[Plans](https://github.com/CrossLead/docs/wiki/Plans):
"Components" have been renamed to "Projects".

- `taskType` is no longer necessary and `planType` has been simplified to be `PROJECT`, `TASK`, or `EVENT`.