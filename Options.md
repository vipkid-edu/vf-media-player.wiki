## Player options list

| name                           | default value                | type          | description                                                                                                  |
|--------------------------------|------------------------------|---------------|--------------------------------------------------------------------------------------------------------------|
| container                      | -                            | HTMLElement   | video container                                                                                              |
| id                             | -                            | string        | the id of player                                                                                             |
| src                            | -                            | string/object | video link address, see Field description                                                                    |
| classList                      | -                            | string[]      | css class name to add to the video tag                                                                       |
| definition                     | 'Auto'                       | string        | initial resolution, invalid when  single link                                                                |
| controls                       | false                        | boolean       | whether the player to display default control interface                                                      |
| autoplay                       | false                        | boolean       | whether the player to autoplay                                                                               |
| preload                        | false                        | boolean       | whether the player to preload                                                                                |
| muted                          | false                        | boolean       | whether the player is muted                                                                                  |
| loop                           | false                        | boolean       | whether the player to loop                                                                                   |
| playbackRate                   | 1                            | number        | player's playback rate, value range: 0 ~ 255                                                                 |
| poster                         | -                            | string        | player's cover picture                                                                                       |
| preLoadTime                    | 3 * 60s                      | number        | (generally does not need to be set) preload time setting                                                     |
| triggerNextLoadRangeTime       | 2 * 60s                      | number        | (generally does not need to be set) set time of trigger the next preload                                     |
| autoCleanupMaxDuration         | 3 * 60s                      | number        | (generally does not need to be set) set the buffered length to trigger MSE clean up                          |
| autoCleanupMinDuration         | 2 * 60s                      | number        | (generally does not need to be set) set the buffered length that MSE actually going to clean up              |
| playerAppendMinBufferLengthMap | see detail in field Function | object        | (generally does not need to be set) the map of MSE minimum added buffer length, see detail in field Function |
| playerPreSwitchTime            | 3s                           | number        | (generally does not need to be set) preset time of cut stream                                                |
| playerWaitingHandlerTime       | 3000ms                       | number        | (generally does not need to be set) preset time of re-seek media data handler when waiting event trigger     |
| playerEndGapTime               | 0.5s                         | number        | (generally does not need to be set) judge whether to play to the end of the discrepancy time                 |
| networkSpeedChangeReflectTime  | 5000ms                       | number        | (generally does not need to be set) preset time when network speed changes triggert switch resolution        |

## Field description
- src: when the type of src is string, the player is set to single video link mode, the switch resolution function is invalid at this time;
 when the type of src is object, the switch resolution function is valid, object need to conform to the following key-value form:
```js
    src: {
        '240P': VIDEO_240P_URL,
        '360P': VIDEO_360P_URL,
        '480P': VIDEO_480P_URL,
        '720P': VIDEO_720P_URL,
        '1080P': VIDEO_1080P_URL,
        '4K': VIDEO_4K_URL
    };
```

- playerAppendMinBufferLengthMap: minimum buffer length when appending a buffer to sourceBuffer, generally does not need to be set:
```js
{
        '240P': 1048576 * 0.25,
        '360P': 1048576 * 0.5,
        '480P': 1048576 * 0.75,
        '720P': 1048576,
        '1080P': 1048576 * 1.5,
        '4K': 1048576 * 3,
}
```