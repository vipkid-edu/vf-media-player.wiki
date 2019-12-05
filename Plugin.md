## Plugin develop description

```javascript
//custom plaugin class
class YOUR_PLUGIN{
    // on + mediaEvent name could trigger when media event trigge
    // example;
    onplay(){
        //..
    }

    onwaiting(){
        //..
    }
    ...

    // MP4 media information parsed trigger this hook
    onMediaInfoParsed(){
        
    }
    ...
}

//register your plugin instance
let yourPluginInstance = new YOUR_PLUGIN(...)
myPlayer.registerPlugin(yourPluginInstance);

```