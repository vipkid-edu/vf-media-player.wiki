## Player API list

#### Properties
| name              | type      | description                                                  |
|-------------------|-----------|--------------------------------------------------------------|
| playerId          | string    | current player id, if not set at initialization, a UUID will be automatically generated|
| buffered          | TimeRange | (read only) player's Buffered range                          |
| currentTime       | number    | player's current playing time                                |
| duration          | number    | player's Total content playing time                          |
| poster            | string    | player's cover picture                                       |
| muted             | boolean   | whether the player is muted                                  |
| volume            | number    | player's volume, value range: 0 ~ 1                          |
| controls          | boolean   | whether to display the H5 default control interface          |
| playbackRate      | number    | player's playback rate, value range: 0 ~ 16                  |
| loop              | boolean   | whether the player to loop                                   |
| preload           | boolean   | whether the player to preload                                |
| autoplay          | boolean   | whether the player to autoplay                               |
| resolutions       | Array     | (read only) player's Currently available resolutions         |
| mediaPlayerState  | string    | player's Currently status, See status list below for details |
| mediaPlayerConfig | object    | player's Currently config                                    |

#### Status list
| name      | description             |
|-----------|-------------------------|
| NOT_READY | the player is not ready |

#### Functions
| name             | params           | description                                                              |
|------------------|------------------|--------------------------------------------------------------------------|
| init             | -                | Initialize player, need to be called after event registration            |
| changeSrc        | source::string   | switch playback video source                                             |
| changeResolution | source::string   | ['Auto', '240P', '480P', '720P', '1080P','4K'] see Functions description |
| play             | -                | media start play                                                         |
| pause            | -                | media play pause                                                         |
| replay           | -                | relay the media                                                          |
| registerPlugin   | instance::Object | plugin registration, see Functions description                           |
| dispose          | -                | dispose the vf-media-player instance                                     |

#### Functions description
- changeResolution: switch the current video resolution, this method does not work in the mode where only one link is passed in and will output a warning in the console, params value range: ['Auto', '240P', '480P', '720P', '1080P','4K']. If the video link of the corresponding resolution does not exist, switching the resolution fails.

- registerPlugin: plugin registration, the incoming parameters are instances of the plugin class developed in accordance with the rules, 
after registration, you can trigger the corresponding hook in the plugin instance to facilitate developers to make additional features, See plugin development rules for details: [plugin description](https://github.com/vipkid-edu/vf-media-player/blob/master/doc/plugin.md)