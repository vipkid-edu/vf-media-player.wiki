## Install

npm:

```sh
npm install vf-media-player --save
```

## Use
```javascript
//by script tag:
<link rel="stylesheet" href="yourPath/VKDVideoSDK.css"/>
<script src='yourPath/VFMediaPlayer.js'></script>

//or import as a moudle, remember import .css file 
import 'vf-media-player/dist/VFMediaPlayer.css'
import VFMediaPlayer from 'vf-media-player';

```

## Initialization
```javascript
let myPlayer = new VFMediaPlayer(videoContainer, {
        id: YOUR_ID,
        src: YOUR_URL,
        definition: 'Auto',
        controls: false,
        autoplay: false,
        muted: false,
        loop: false,
        playbackRate: 1,
        isShowLog: true,
        ...
});

myPlayer.on('PlayerMediaEvent', MEDIA_EVENT_HANDLER);
myPlayer.on('playerError', PLAYER_ERROR_HANDLER);
myPlayer.init();
```

## Plugin registration
```javascript
// plugin class:
class YOUR_PLUGIN{
    // Plug-in development specifications, please refer to the plugin description page 
    // for details
    // on + mediaEvent name as hook function name
    // example:
    onplay(){
        
    }

    onpause(){
        
    }

    onwaiting(){
        
    }
    ...

    // MP4 media info parsed hook:
    onMediaInfoParsed(){
        
    }
    ...
}

// regist your plugin instance into the player:
let yourPlugin = new YOUR_PLUGIN(...)
myPlayer.registerPlugin(yourPlugin);

```