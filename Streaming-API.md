### Streaming API

##### [Proxy pass location: /streamer](https://github.com/best-coloc-ever/twitch-cast/blob/master/frontend%2Fnginx.conf#L25-L28)

 - [`GET /streams`](https://github.com/best-coloc-ever/twitch-cast/blob/master/streamer%2Fapi.py#L38-L47)  
List of currently monitored streams  
Example response:

  ```json
  [
    {
      "url": "twitch.tv/sodapoppin",
      "quality": "best",
      "id": 3,
      "channel": "sodapoppin",
      "proxy": {
        "ready": false,
        "indexUrl": "http://192.168.1.21/video/sodapoppin/best/stream.m3u8"
      }
    },
    {
      "url": "twitch.tv/Syndicate",
      "quality": "low",
      "id": 4,
      "channel": "Syndicate",
      "proxy": null
    }
  ]
```
 - [`GET /streams/{id}`](https://github.com/best-coloc-ever/twitch-cast/blob/master/streamer%2Fapi.py#L49-L56)  
Get information on a stream  
Example response:

  ```json
  {
    "url": "twitch.tv/sodapoppin",
    "quality": "best",
    "id": 3,
    "channel": "sodapoppin",
    "proxy": {
      "ready": true,
      "indexUrl": "http://192.168.1.21/video/sodapoppin/best/stream.m3u8"
    }
  }
```
 - [`POST /streams`](https://github.com/best-coloc-ever/twitch-cast/blob/master/streamer%2Fapi.py#L91-L116)  
Send a monitoring request  
The request must be JSON that validates [this schema](https://github.com/best-coloc-ever/twitch-cast/blob/master/streamer%2Fschemas%2Fmonitor.schema.json)  
Responds with a stream resource

 - [`DELETE /streams/{id}`](https://github.com/best-coloc-ever/twitch-cast/blob/master/streamer%2Fapi.py#L58-L67)  
Send an unmonitoring request  
response:

  ```json
  {
    "status": "OK"
  }
```

 - [`POST /streams/{id}/watch`](https://github.com/best-coloc-ever/twitch-cast/blob/master/streamer%2Fapi.py#L69-L78)  
Send a watching request  
Responds with a stream resource

 - [`POST /streams/{id}/unwatch`](https://github.com/best-coloc-ever/twitch-cast/blob/master/streamer%2Fapi.py#L80-L89)  
Send a unwatching request  
Responds with a stream resource