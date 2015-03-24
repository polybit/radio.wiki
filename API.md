# Polybit radio API

## Track object

A track object contains information about a single track.

|Name|Type|Description|
|---|---|---|
|duration|float|Duration of the track in seconds|
|meta|Meta object|Meta information about the track (May be unique to plugin)|
|plugin|string|Name of plugin e.g. soundcloud|
|type|string|Url resource type e.g. audio/mp3|
|url|string|Url for the track (may not be streamable)|

## Meta object

A meta object contains meta information about a single track.

|Name|Type|Description|
|---|---|---|
|TBD|||

## /player

The player resource allows you to get the current state of the player, showing a summary of what is playing and whether the track has been updated.

|Method|Resource|Description|
|---|---|---|
|GET|/player|Get summary
|GET, POST|/player/paused|Get or set pause|
|GET, POST|/player/position|Get or set track position|
|GET, POST, PUT|[/player/queue](#playerqueue)|Get, set or modify queue|
|GET, POST, PUT|/player/track|Get or set current track, or skip track (to next in queue)|
|GET, POST|/player/volume|Get or set volume|


####Example
GET /player

    {
        "paused": true,
        "position": 5.749484062194824,
        "track": {
            "duration": 252.935,
            "meta": {},
            "type": "audio/mp3",
            "url": "https://……"
        },
        "version": "0b1bac195343d84304b3ca0a58acee53",
        "volume": 40,
    }

|Name|Type|Description|
|---|---|---|
|paused|boolean|True if paused else false|
|position|float|Current position of the track playing in seconds|
|track|Track object|Current track playing|
|version|32 char string|Random hash which updates when the track status changes|
|volume|int|Volume of player between 0 and 100|

## /player/queue
The queue determines which songs will be played next and in which order. To reorder, change or delete the queue, a PUT request should be made with the updated queue.

|Method|Resource|Description|
|---|---|---|
|GET|/player/queue|View queue list (list of tracks)|
|POST|/player/queue|Add track to end of queue|
|PUT|/player/queue|Apply changes to queue (get, change, put)

## /plugins/\<plugin\>
The plugin resource allows requests to the installed plugins. For example GET /plugins/soundcloud/stream?url=https://... will return a streamable url from SoundCloud.

####Example
GET /plugins/soundcloud/stream?url=https://soundcloud.com/alt-j/left-hand-free-lido-remix

    {
        "stream": "https://ec-media.sndcdn.com/..."
    }