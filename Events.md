## Player events description

| event name            | description              |
|-----------------------|--------------------------|
| PlayerMediaEvent      | player media event       |
| PlayerDownloadSpeed   | player network speed     |
| PlayerMediaInfoParsed | player media info parsed |
| PlayerError           | player error             |

## Details of Events
##### PlayerMediaEvent: including MediaEvent provided by H5 and some custom events, the return object structure is:

| key  | value                  |
|------|------------------------|
| code | media event name       |
| data | return event data info |

- return object list:

| code           | description                                                       | data                    |
|----------------|-------------------------------------------------------------------|-------------------------|
| notready       | player is not ready                                               | -                       |
| ready          | player is ready now                                               | -                       |
| loadstart      | player load start                                                 | -                       |
| canplay        | player can play now                                               | -                       |
| canplaythrough | player can play, may not be interrupted                           | -                       |
| progress       | player downloading media data                                     | -                       |
| loadeddata     | the first frame that triggered the time media has been loaded     | -                       |
| seeking        | the player is jumping to a new playback position                  | -                       |
| seeked         | player ends to jump to new playback position                      | -                       |
| timeupdate     | the player's current playback time has changed                    | {currentTime, duration} |
| waiting        | play paused, waiting for other data to download                   | -                       |
| ended          | play to the end of the media file, playback stops if loop = false | -                       |
| play           | the player starts playing                                         | -                       |
| playing        | the player has started playing                                    | -                       |
| pause          | player pauses                                                     | -                       |
| ratechange     | player playback speed property changed                            | -                       |
| volumechange   | player volume property changes or mute property changes           | -                       |
| durationchange | player duration property changed                                  | -                       |

- example:
```javascript
player.on('PlayerMediaEvent', (e) => {
    switch (e.code) {
        case 'notready':
            console.log('===> the player is notready ');
            break;
        case 'ready':
            console.log('===> the player is ready: ', player);
            break;
        case 'timeupdate':
            let duration = e.data.duration;
            let currentTime = e.data.currentTime;
            let precent = currentTime / duration * 100;
            $(progressBar).css('width', precent + '%');
            break;
        ...
    }
}
```

---

##### PlayerDownloadSpeed: the player's download module triggers this event after each download task ends, the return object structure is:

| key      | description                                      |
|----------|--------------------------------------------------|
| speed    | current download speed(Rough estimate, unit m/s) |
| netState | player suggest playback resolution               |

- netState value range: ['240P', '360P','480P', '720P','1080P','4K']

---
##### PlayerMediaInfoParsed: the player triggers this event after the media information is parsed, the return object structure is:

| key           | description                 |
|---------------|-----------------------------|
| width         | video current width         |
| height        | video current height        |
| audioCodec    | audio format                |
| audioDuration | audio track length of time  |
| channelCount  | number of audio channels    |
| sampleRate    | audio sampling rate         |
| videoCodec    | video format                |
| videoDuration | video track length of time  |
| pixelRatio    | video pixel ratio           |
| frameRate     | average playback frame rate |
| createTime    | file creation time          |
| modifyTime    | file modification time      |
| duration      | Total file length of time   |

- example
```js
player.on('PlayerMediaInfoParsed', (e) => {
    let data = e;
    let _keys = Object.keys(data);
    _keys.forEach( (item) => {
        console.log(`name: ${item}, value: ${data[item]}`);
        ...
    })
})
```

---
##### PlayerError: This event is triggered when the player plays an exception, the return object structure is:

| key            | description                         |
|----------------|-------------------------------------|
| code           | code of error                       |
| data           | data of error(default value is nul) |
| level          | fixed value 'error'                 |
| message        | message of error                    |
| originEventObj | the origin error event object       |
| target         | The module where the error occurred |
| type           | fixed value 'PlayerError'           |

- error code description:

| error code | error description        |
|------------|--------------------------|
| 1xxxx      | module running exception |
| 2xxxx      | hold exception value     |
| 3xxxx      | hold exception value     |
| 4xxxx      | hold exception value     |
| 5xxxx      | hold exception value     |
| 00000      | unknow exception         |

See the specific error code at :[exception error code description](https://github.com/vipkid-edu/vf-media-player/wiki/Error)