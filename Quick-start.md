## Install

npm:

```sh
npm install vf-media-player --save
```

## Use
```javascript
//by script tag:
<script src='yourPath/VFMediaPlayer.js'></script>

//or import as a moudle
import VFMediaPlayer from 'vf-media-player';

```

## Initialization
```javascript
let videoContainer = document.getElementById('YOUR_CONTAINER_ID');
let myPlayer = new VFMediaPlayer({
        container: videoContainer
        src: YOUR_URL,
        definition: '480P',
        controls: false,
        autoplay: false,
        muted: false,
        loop: false,
        playbackRate: 1,
        isShowLog: true,
        ...
});

myPlayer.playerId = 'myPlayer';

myPlayer.on('PlayerMediaEvent', MEDIA_EVENT_HANDLER);
myPlayer.on('playerError', PLAYER_ERROR_HANDLER);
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