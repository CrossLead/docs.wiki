# Streaming API
Most endpoints in the CrossLead API conform to [REST conventions](https://en.wikipedia.org/wiki/Representational_state_transfer). However, to ingest calendar events (such as those from your organization's G Suite or Exchange Server), you must use the special `/incomingEvents` streaming API endpoint. This is because CrossLead Platform needs to perform several processing steps during ingest, and thus the API does not allow for direct [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) manipulation of events.

# Usage
The `/incomingEvents` endpoint accepts POST requests that can either contain a **single event** for a single user, or **multiple events** for multiple users.

Request bodies have the following shape:
```js
[
  {
    "ownerEmail": "Email address of a CrossLead user",
    "events": [
      // Array of Events for the above user
      // (see below for Event definition)
    ]
  },
  {
    "ownerEmail": "A different user",
    "events": [
      // Array of Events for this different user
    ]
  },
  ...
]
```
Instead of providing `ownerEmail`, you may instead provide `ownerId`, where `ownerId` is the ID of a CrossLead user obtained via a call to the `/users` endpoint.

An Event has the following shape:
```js
{
   "startTime" : "2017-10-10T17:00:00.000Z",
   "endTime" : "2017-10-10T18:00:00.000Z",
   "name" : "Some Event Name",
   "location" : "Some Meeting Room",
   "description" : "Description of Some Event Name",
   "response" : "Accepted",
   "iCalUId" : "<some iCalUId>",
   "allDay" : false,
   "private" : false,
   "description" : "Event Description",
   "attendees" : [ /* Array of Attendees (see below) */ ]
}
```

An Attendee has the following shape:
```js
{
   "email": "Attendee email address"
   "response": "response string (specific to your calendar system)"
}
```

## Full Example Request
```js
[
  {
    "ownerEmail" : "nick.wormley@crosslead.com",
    "events" : [
      {
        "startTime" : "2017-10-10T17:00:00.000Z",
        "endTime" : "2017-10-10T18:00:00.000Z",
        "location" : "Some Meeting Room",
        "name" : "Some Event Name",
        "description" : "Description of Some Event Name",
        "response" : "Accepted",
        "iCalUId" : "<some iCalUId>",
        "response" : "Accepted",
        "allDay" : false,
        "private" : false,
        "description" : "Event Description",
        "attendees" : [
          {
            "email" : "nick.wormley@crosslead.com",
            "response" : "Accepted"
          }
        ]
      }
    ]
  }
]
```
# Example Field Mappings
As intimated by the the request formats above, you will need to map fields from your organization's calendar events to the CrossLead API fields. Below are example mappings for popular calendar systems.

## Microsoft Exchange Web Services
| Exchange Field       | CrossLead Field |
|----------------------|-----------------|
| Attendees            | attendees       |
| DateTimeCreated      | createTime      |
| ItemId.attributes.Id | iCalUId         |
| IsAllDayEvent        | allDay          |
| IsCancelled          | canceled        |
| Location             | location        |
| MyResponseType       | response        |
| SeriesMasterId       | seriesMasterId  |
| Start                | startTime       |
| End                  | endTime         |
| Subject              | name            |
| Sensitivity          | private         |

# See Also
- [API Technical Reference](https://platform.crosslead.com/v1/)