This is the list of the schemas that [matrix-js-sdk](https://github.com/matrix-org/matrix-js-sdk/blob/master/lib/models) saves in the internal [inMemory Store](https://github.com/matrix-org/matrix-js-sdk/blob/master/lib/store/memory.js).

### Store Schema
This is the schema saved in the internal store of matrix-js-sdk, which you can access using `MatrixClient.client.store`.

```json
{
  rooms: { 'ROOM_ID': [Object], 'ROOM_ID': [Object] },
  users: { 'USER_ID': [Object], 'USER_ID': [Object] },
  syncToken: 's2881_2025_22_1_2_1_2',
  filters: { 'USER_ID': [Object] },
  accountData: { 'm.push_rules': [Object], 'm.direct': [Object] },
  localStorage: undefined }
}
```

### room
For what I checked this are the most important keys:

```json
{
 "roomId": "ROOM_ID",
 "name": "ROOM_NAME",
 "tags": {},
 "accountData": {},
 "summary": 
   "RoomSummary" {
     "roomId": "!edkNWZAtqvePouhlwe:zboxapp.dev",
     "info": { "title": "pato and @gustavo:zboxapp.dev" }
 },
 "timeline": [<Events_IDS>],
 "members": [<USERS_IDS>],
 "events": [<Events_IDS],
 "storageToken": null
}
```

```json
{
  "roomId": "!edkNWZAtqvePouhlwe:zboxapp.dev",
  "name": "Name of the room",
  "tags": {},
  "accountData": {},
  "summary":
   "RoomSummary" {
     "roomId": "!edkNWZAtqvePouhlwe:zboxapp.dev",
     "info": { "title": "pato and @gustavo:zboxapp.dev" } },
  "storageToken": null,
  "_opts":
   { "pendingEventOrdering": "chronological",
     "timelineSupport": false },
  "_txnToEvent": {},
  "_receipts": { "m.read": { "@pato:zboxapp.dev": "[Object]" } },
  "_receiptCacheByEventId": { "$1475684604226zCxBi:zboxapp.dev": [ "[Object]" ] },
  "_realReceipts": {},
  "_notificationCounts": { "total": null, "highlight": null },
  "_timelineSets":
   [ "EventTimelineSet" {
       "room": "[Circular]",
       "_timelineSupport": false,
       "_liveTimeline": "[Object]",
       "_timelines": "[Object]",
       "_eventIdToTimeline": "[Object]",
       "_filter": null,
       "_events": "[Object]",
       "_eventsCount": 2 } ],
  "timeline":
   [ { "event": "[Object]",
       "sender": "[Object]",
       "target": null,
       "status": null,
       "forwardLooking": true,
       "_clearEvent": {},
       "_pushActions": null,
       "_keysProved": {},
       "_keysClaimed": {} 
     },
   ],
  "oldState": "RoomState Object" ,
  "currentState":
   "RoomState" {
     "roomId": "!edkNWZAtqvePouhlwe:zboxapp.dev",
     "members":
      { "@test:zboxapp.dev": "[Object]",
        "@pato:zboxapp.dev": "[Object]",
        "@gustavo:zboxapp.dev": "[Object]" },
     "events":
      { "m.room.join_rules": "[Object]",
        "m.room.member": "[Object]",
        "m.room.history_visibility": "[Object]",
        "m.room.create": "[Object]",
        "m.room.power_levels": "[Object]" },
     "paginationToken": null,
     "_sentinels":
      { "@test:zboxapp.dev": "[Object]",
        "@pato:zboxapp.dev": "[Object]",
        "@gustavo:zboxapp.dev": "[Object]" },
     "_modified": 1475685955309,
     "_displayNameToUserIds": { "test": "[Object]", "pato": "[Object]", "null": "[Object]" },
     "_userIdsToDisplayNames":
      { "@test:zboxapp.dev": "test",
        "@pato:zboxapp.dev": "pato",
        "@gustavo:zboxapp.dev": null },
     "_tokenToInvite": {},
     "_events":
      { "RoomState.events": "[Function]",
        "RoomState.members": "[Function]",
        "RoomState.newMember": "[Object]" },
     "_eventsCount": 3 },
  "_filteredTimelineSets": {},
  "_events":
   { "Room.name": "[Function]",
     "Room.timeline": "[Function]",
     "Room.redaction": "[Function]",
     "Room.receipt": "[Function]",
     "Room.tags": "[Function]",
     "Room.timelineReset": "[Function]",
     "Room.localEchoUpdated": "[Function]",
     "Room.accountData": "[Function]" },
  "_eventsCount": 8
}
```