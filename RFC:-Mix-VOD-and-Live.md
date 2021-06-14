## Feature Description

#63: This feature gives the possibility to mix in a true live stream in a Channel Engine powered linear channel (VOD2Live).

## Implementation Design

The intention is to keep the current VOD2Live session and playhead as it is to limit the risk of regressions. This means that modifications to the current `engine/session` class to be kept to the minimum. In a future refactoring this might need to be evaluated. To achieve this we will add a `Stream Switcher` between the video player and current VOD2Live session. By default this switcher will only pass through the media playlist request to the VOD2Live session and everything is as is. The switcher will on a regular basis poll a `stream switch manager` which is similar to the `asset manager` a module that contains site specific business logic. The switch manager returns a schedule in JSON that contains:

![](https://github.com/Eyevinn/channel-engine/blob/feature/63/mix-live/rfc/channel_engine_vod_with_live.png)

```
[ { start: <unixTs>, estEnd: <unixTs>, type: "vod2live" },
  { start: <unixTs>, estEnd: <unixTs>, type: "live" },
  ...
]
```

The Stream Switcher acts upon this schedule and if the event type is `vod2live` it will fetch current manifest from the VOD2Live session, and if the type is `live` it will fetch the current manifest from a new component that handles live sessions. Similar to VOD2Live session it has an internal playhead that similar to a video player increments the media sequences on a given interval. Different to the VOD2Live session handler this one only needs to fetch the live HLS from the live source and only rewrite the media sequence counters. The stream switcher will provide the current media sequence offset in order for the Live Session handler to do the manifest rewrite.

Development of this feature is active in branch `feature/63/mix-live`