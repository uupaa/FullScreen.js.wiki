## Namespace

Entity of FullScreen module is located in the global.WebModule.FullScreen.  
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> FullScreen モジュールの実体は、global.WebModule.FullScreen にあります。  
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.FullScreen でもアクセス可能になります。

## API

- [FullScreen.enable](#enable) はフルスクリーン機能が有効なら true になります
- [FullScreen.on](#on)(), [FullScreen.off](#off)() で、 `fullscreenchange`, `fullscreenerror` イベントをハンドリングできます
- [FullScreen.request](#request)(node) で指定した node をフルスクリーン表示します
- [FullScreen.toggle](#toggle)(node) で指定した node のフルスクリーン表示状態を切り替えます
- [FullScreen.exit](#exit)() でフルスクリーン表示を終了します
- [FullScreen.isActive](#isActive)() はフルスクリーン表示中に true になります
- [FullScreen.getActiveNode](#getActiveNode)() はフルスクリーン表示している node を返します
- [FullScreen.release](#release)() は内部で抱えているリソースを解放します

## FullScreen.enable

FullScreen.enable:Boolean は、フルスクリーン機能が有効なら true になります。

```js
if (FullScreen.enable) {
}
```

## FullScreen.on

FullScreen.on(**eventType**:String, **callback**:Function):void は、 `fullscreenchange` イベントまたは `fullscreenerror` イベントをハンドリングする関数を登録します。

**callback**は、 イベント発生のタイミングで、 callback(**eventType**:String, **event**:Event):void の形でコールバックします。

**callback** は二重登録できません。既に登録されている場合は無視します。

```js
if (FullScreen.enable) {
    FullScreen.on("fullscreenchange", _onfullscreenchange);
    FullScreen.on("fullscreenerror",  _onfullscreenerror);
}

function _onfullscreenchange(eventType, event) {
    console.info(eventType);
}
function _onfullscreenerror(eventType, event) {
    console.info(eventType);
}
```


## FullScreen.off

FullScreen.off(**eventType**:String, **callback**:Function):void は、登録済みの回転イベントをハンドリングする関数を削除します。

```js
FullScreen.off("fullscreenchange", _onfullscreenchange);
FullScreen.off("fullscreenerror",  _onfullscreenerror);


function _onfullscreenchange(eventType, event) {
    console.info(eventType);
}
function _onfullscreenerror(eventType, event) {
    console.info(eventType);
}
```

## FullScreen.release

FullScreen.release():void は、リソースを解放します。

- FullScreen.on と off で登録されている関数の登録を全て解除します
- FullScreen.enable を false にします
- FullScreen.release() 実行後は FullScreen.on() は機能しません

```js
if (FullScreen.enable) {
    FullScreen.release();
    FullScreen.enable // -> false
}
```

## FullScreen.isActive

FullScreen.isActive():Boolean は
