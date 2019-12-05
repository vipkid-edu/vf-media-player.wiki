## 插件开发说明

```javascript
//自定义插件类
class YOUR_PLUGIN{
    // on + mediaEvent名称可添加对应事件的钩子 当H5媒体事件触发时会触发响应的钩子函数
    // 例如;
    onplay(){
        //..
    }

    onwaiting(){
        //..
    }
    ...

    // MP4视频头文件解析完毕钩子函数
    onMediaInfoParsed(){
        
    }
    ...
}

//注册插件, 注册函数中传入自定义插件类的实例
let yourPluginInstance = new YOUR_PLUGIN(...)
myPlayer.registerPlugin(yourPluginInstance);

```