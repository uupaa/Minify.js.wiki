## ビルド例

[Foo/lib/Foo.js](https://github.com/uupaa/Foo.js/blob/master/lib/Foo.js) を、`npm run build`, `npm run build-simple`, `npm run build-release` の三通りの方法でビルドしてみます。

```json
Foo.js/package.json

  "scripts": {
    "build":        "node node_modules/uupaa.minify.js --verbose --strict --keep --pretty",
    "build-simple": "node node_modules/uupaa.minify.js --verbose --strict --keep --pretty --nowrap --simple",
    "build-release":"node node_modules/uupaa.minify.js --verbose --strict --module"
  },
```

- `npm run build` は 単体テスト用にビルドします
- `npm run build-simple` は `SIMPLE_OPTIMIZATIONS` モードでビルドします
- `npm run build-release` は リリース用に依存関係を解決した状態でビルドします


```js
(function(global) {
"use strict";

// --- dependency modules ----------------------------------
// --- define / local variables ----------------------------
//var _runOnNode = "process" in global;
//var _runOnWorker = "WorkerLocation" in global;
//var _runOnBrowser = "document" in global;

// --- class / interfaces ----------------------------------
function Foo(value) { // @arg Number|Integer # the value.
//{@dev
    $args(Foo, arguments);
//}@dev

    this._value = value;
}

//{@dev
Foo["repository"] = "https://github.com/uupaa/Foo.js";
//}@dev

Foo["prototype"]["value"]     = Foo_value;     // Foo#value():Number/Integer
Foo["prototype"]["isNumber"]  = Foo_isNumber;  // Foo#isNumber():Boolean
Foo["prototype"]["isInteger"] = Foo_isInteger; // Foo#isInteger():Boolean

// --- implements ------------------------------------------
function Foo_value() { // @ret Number|Integer # get value.
    return this._value;
}

function Foo_isNumber() { // @ret Boolean # valie is Number
    return typeof this._value === "number";
}

function Foo_isInteger() { // @ret Boolean # valie is Integer
    return typeof this._value === "number" &&
           Math.ceil(this._value) === this._value;
}

// --- validate / assertions -------------------------------
//{@dev
//function $valid(val, fn, hint) { if (global["Valid"]) { global["Valid"](val, fn, hint); } }
//function $type(obj, type) { return global["Valid"] ? global["Valid"].type(obj, type) : true; }
//function $keys(obj, str) { return global["Valid"] ? global["Valid"].keys(obj, str) : true; }
//function $some(val, str, ignore) { return global["Valid"] ? global["Valid"].some(val, str, ignore) : true; }
function $args(fn, args) { if (global["Valid"]) { global["Valid"].args(fn, args); } }
//}@dev

// --- exports ---------------------------------------------
if ("process" in global) {
    module["exports"] = Foo;
}
global["Foo" in global ? "Foo_" : "Foo"] = Foo; // switch module. http://git.io/Minify

})((this || 0).self || global); // WebModule idiom ( http://git.io/WebModule )
```


### `npm run build` で単体テスト用にビルド

`npm run build` は、コードの可読性を維持しつつ、ADVANCED_OPTIMIZATIONS モードでビルドします

```sh
$ npm run build
> node node_modules/uupaa.minify.js --verbose --strict --keep --pretty

> Compile options:
>   --compilation_level ADVANCED_OPTIMIZATIONS --output_wrapper '(function(global){%output%})((this||0).self||global);' --language_in ECMASCRIPT5_STRICT --formatting pretty_print
```

```js
// release/Foo.min.js - 482 Byte

(function(global){
'use strict';(function(b) {
  function a(a) {
    this.a = a;
  }
  a.prototype.value = function() {
    return this.a;
  };
  a.prototype.isNumber = function() {
    return "number" === typeof this.a;
  };
  a.prototype.isInteger = function() {
    return "number" === typeof this.a && Math.ceil(this.a) === this.a;
  };
  "process" in b && (module.exports = a);
  b["Foo" in b ? "Foo_" : "Foo"] = a;
})((this || 0).self || global);

})((this||0).self||global);
```

### `npm run build-simple` で単体テスト用にビルド

`npm run build-simple` は、コードの可読性を維持しつつ、SIMPLE_OPTIMIZATIONS モードでビルドします。  
また、`--nowrap` オプションを指定しているため [WebModule idiom][] で全体をラップしていません

```sh
$ npm run build-simple
> node node_modules/uupaa.minify.js --verbose --strict --keep --pretty --nowrap --simple

> Compile options:
>   --compilation_level SIMPLE_OPTIMIZATIONS --language_in ECMASCRIPT5_STRICT --formatting pretty_print
```

```js
// release/Foo.min.js - 465 Byte

'use strict';(function(b) {
  function a(a) {
    this._value = a;
  }
  a.prototype.value = function() {
    return this._value;
  };
  a.prototype.isNumber = function() {
    return "number" === typeof this._value;
  };
  a.prototype.isInteger = function() {
    return "number" === typeof this._value && Math.ceil(this._value) === this._value;
  };
  "process" in b && (module.exports = a);
  b["Foo" in b ? "Foo_" : "Foo"] = a;
})((this || 0).self || global);
```



### `npm run build-release` でリリース用にビルド

`npm run build-release` は、依存関係を解決した状態で ADVANCED_OPTIMIZATIONS モードでリリースビルドを行います

```sh
$ npm run build-release
> node node_modules/uupaa.minify.js --verbose --strict --module

> Compile options:
>   --compilation_level ADVANCED_OPTIMIZATIONS --output_wrapper '(function(global){%output%})((this||0).self||global);' --language_in ECMASCRIPT5_STRICT
```

```js
// release/Foo.min.js - 386 Byte
// 説明のため、適当な位置に改行を追加しています

(function(global){
'use strict';(function(b){function a(a){this.a=a};
a.prototype.value=function(){return this.a};
a.prototype.isNumber=function(){return"number"===typeof this.a};
a.prototype.isInteger=function(){return"number"===typeof this.a&&Math.ceil(this.a)===this.a};
"process"in b&&(module.exports=a);
b["Foo"in b?"Foo_":"Foo"]=a})((this||0).self||global);
})((this||0).self||global);
```
