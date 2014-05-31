Minify.js は、node.js 上で動作する Minifier です。

WebModule の [`node ../WebModule/clone GITHUB-USER-NAME`](https://github.com/uupaa/WebModule/wiki/WebModuleWorkflow#webmodule-%E3%81%8B%E3%82%89%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E3%82%B3%E3%83%94%E3%83%BC%E3%81%97%E3%81%BE%E3%81%99) コマンドで生成した package.json を読み込み、JavaScript で書かれたソースコードを [Closure Compiler][] でコンパイルします。

Minify.js を利用する前に、 [Closure Compiler][] を  
`$ brew install closure-compiler` または  
`$ npm install -g uupaa.compile.js` でインストールしてください。

## Minify のビルドフェーズについて

Minify.js は、ソースコードの結合と Minify を以下の段階に分けて処理しています。

1. package.json の [`x-build`](https://github.com/uupaa/WebModule/wiki/package.json#build) から、ビルドに必要なファイルの情報を収集します
    - `x-build.files` から、ビルド対象のファイル名を取得します
    - `x-build.output` から、ビルド結果の出力先を取得します
    - `x-build.labels` から、[プリプロセス](#preprocess)で処理する @label の情報を取得します
    - `x-build.module` から、依存関係にあるモジュールの情報を取得します
    - `x-build.module.develop` から、モジュールの単体テストに必要なモジュールのリストを取得します
    - `--release` オプションが指定されている場合は `x-build.module.release` から、リリースビルドに必要なモジュールのリストを取得します
2. `--extra file` オプションが指定されている場合は、ビルド対象に加えます
3. ビルド対象のファイルを結合します
4. 結合した状態のソースコードに対して [プリプロセス](#preprocess) を行います
    - 改行コードを "\n" に統一します
    - {@label ... }@label コードブロックを除去します
5. Closure Compiler によるコンパイルを行い、コンパイル結果の通知を行います
6. `x-build.output` で指定されたファイルにコンパイル結果を保存します
    - `--output` が指定されている場合は、そちらにコンパイル結果を保存します


# Usage

`node bin/Minify.js 引数...` でコードの結合と Minify を行います。

```sh
  node bin/Minify.js [--help]
                     [--verbose]
                     [--nowrap]
                     [--nocompile]
                     [--header file]
                     [--footer file]
                     [--keep]
                     [--simple]
                     [--strict]
                     [--pretty]
                     [--option 'compile-option']
                     [--extern file]
                     [--output file]
                     [--extra file]
                     [--label @label]
                     [--release]
```

| パラメタ              | 機能                  |
|-----------------------|-----------------------|
| --help                | ヘルプを表示します    |
| --verbose             | verbose mode にします |
| --nowrap              | コンパイル後のファイルを [WebModule idiom][] でラップしません。<br />デフォルトはラップします |
| --nocompile           | Closure Compiler によるコンパイルを行いません。ファイルの結合とプリプロセスを行い、結果をファイルに保存します |
| --header file         | ヘッダファイルを指定します。<br />結合したファイルの先頭にファイルの内容が埋め込まれます |
| --footer file         | フッタファイルを指定します。<br />結合したファイルの末尾にファイルの内容が埋め込まれます |
| --keep                | 作業中に生成する中間ファイル(.Minify.tmp.js)を消さずに残します。<br />コンパイルエラーの特定に利用できます |
| --simple              | [Closure Compiler][] の SIMPLE_OPTIMIZATIONS モードでビルドします。<br />デフォルトは ADVANCED_OPTIMIZATIONS モードでコンパイルします |
| --strict              | コンパイルしたコードの先頭に `'use strict';` を追加します |
| --pretty              | ビルド結果を人間が見やすい形で出力します |
| --option 'compile-option' | コンパイルオプションを指定します。複数指定可能です |
| --extern file         | リネームを禁止する識別子の一覧が記載されているファイルを指定します。<br /><del>複数指定可能です</del> |
| --output file         | 出力先のファイルを指定します。既に出力先のファイルが存在する場合は上書きします。<br />省略した場合は `x-build.output` で指定したファイルに出力します |
| --extra file          | ビルド対象に追加するファイルを指定します。<br />複数指定可能です。 |
| --label @label        | [プリプロセス](#preprocess)で処理する @label を追加指定します。<br />複数指定可能です |
| --module              | `--release` の別名です。[deprecated] |
| --release             | リリース用に依存関係を解決した状態でビルドし、<br />ファイル単体で動作するコードを出力します。<br />`--release` オプションを指定しない場合は、単体テスト用のビルドを行います |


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

// --- dependency module -----------------------------------
//{@dev
//  This code block will be removed in `$ npm run build-release`. http://git.io/Minify
var Valid = global["Valid"] || require("uupaa.valid.js"); // http://git.io/Valid
//}@dev

// --- local variable --------------------------------------
//var _runOnNode = "process" in global;
//var _runOnWorker = "WorkerLocation" in global;
//var _runOnBrowser = "document" in global;

// --- define ----------------------------------------------
// --- interface -------------------------------------------
function Foo(value) { // @arg Number|Integer # the value.
//{@dev
    Valid.args(Foo, arguments);
//}@dev

    this._value = value;
}

Foo["repository"] = "https://github.com/uupaa/Foo.js";

Foo["prototype"]["value"]     = Foo_value;     // Foo#value():Number/Integer
Foo["prototype"]["isNumber"]  = Foo_isNumber;  // Foo#isNumber():Boolean
Foo["prototype"]["isInteger"] = Foo_isInteger; // Foo#isInteger():Boolean

// --- implement -------------------------------------------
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

// --- export ----------------------------------------------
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
// release/Foo.min.js - 534 Byte

(function(global){
'use strict';(function(b) {
  function a(a) {
    this.a = a;
  }
  a.repository = "https://github.com/uupaa/Foo.js";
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
// release/Foo.min.js - 517Byte

'use strict';(function(b) {
  function a(a) {
    this._value = a;
  }
  a.repository = "https://github.com/uupaa/Foo.js";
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
// release/Foo.min.js - 433 Byte
// 説明のため、適当な位置に改行を追加しています

(function(global){
'use strict';(function(b){function a(a){this.a=a}a.repository="https://github.com/uupaa/Foo.js";
a.prototype.value=function(){return this.a};
a.prototype.isNumber=function(){return"number"===typeof this.a};
a.prototype.isInteger=function(){return"number"===typeof this.a&&Math.ceil(this.a)===this.a};
"process"in b&&(module.exports=a);
b["Foo"in b?"Foo_":"Foo"]=a})((this||0).self||global);
})((this||0).self||global);
```

## --nowrap

コンパイル後のファイルを [WebModule idiom][] でラップしません。

デフォルトでは、以下のようにラップします

```js
(function(global) { // 上下を WebModule idiom でラップします

// ここにコンパイルしたソースコードが入ります。

})((this || 0).self || global) // 上下を WebModule idiom でラップします
```

## --option

`--option コンパイルオプション` を指定すると、コンパイル時の動作を指定できます。


- 人間が見やすい形にフォーマットを整えます(`--pretty` オプションと同じ結果になります)

    ```sh
    $ node bin/Minify.js --option 'formatting pretty_print'
    ```

- [AMD や CommonJS で書かれたモジュールも展開した状態でコンパイルが可能](http://stackoverflow.com/questions/11422821/can-closure-compiler-build-commonjs-modules)です

    ```sh
    $ node bin/Minify.js --option 'transform_amd_modules' --option 'process_common_js_modules' --option 'common_js_entry_module=Foo.js/lib/Foo.js' --option 'common_js_module_path_prefix=Foo' --output ./lib/Foo.min.js
    ```

- ソースマップの出力が可能です

    ```sh
    $ node bin/Minify.js --option 'create_source_map file'
    ```


## --release

リリースビルドを行うオプションです。

依存関係を解決したうえでビルドします。単体で動作するファイルを生成します。

```sh
$ node bin/Minify.js --release --output a.js
```

[`x-build`](https://github.com/uupaa/WebModule/wiki/package.json#build) を参照してください。


## preprocess

Minify.js は結合したソースコードに対して

1. 改行コードを統一する
2. {@label ... }@lable コードブロックを[除去する](#label)

といったプリプロセス処理を施します。


### label で指定されたコードブロックを除去する

Minify.js は、結合した状態のファイルに対してプリプロセスを行い、`--label @label` オプションで指定された @label と一致するコードブロック( `{@label ... }@lable` )を除去します。


以下は、`{@node ... }@node` と `{@dec ... }@dec` で囲まれたコードブロックが埋め込まれた a.js から、これらのコードブロックを除去する例です。

```js
// a.js

//{@dev
function _if(booleanValue, errorMessageString) {
    if (booleanValue) {
        throw new Error(errorMessageString);
    }
}
//}@dev

//{@node
if (_inNode) {
    module["exports"] = Device;
}
//}@node
```

以下のコマンドでコンパイルすると、@node と @dev で囲まれたコードブロックが除去されたファイルが生成されます

```sh
$ node bin/Minify.js --label @node --label @dev --extra a.js --output a.out.js
```

結果はこうなります。a.out.js は空っぽの状態になります。

```js
// a.out.js


```


## --extern

`--extern file` オプションを使うと、リネームされたくない識別子やプロパティを保護できます。

以下のような [Closure Compiler]が理解できるフォーマットのファイルを用意し、 `--extern ファイル名` で指定します。

```js
var Task;
Task.name;
Task.repository;
Task.prototype.push = function(value) {};
Task.prototype.set = function(key, value) {};
Task.prototype.done = function(err) {};
Task.prototype.pass = function() {};
Task prototype.miss = function() {};
Task.prototype.exit = function() {};
Task.prototype.buffer = function() {};
Task.prototype.extend = function(count) {};
Task.prototype.message = function(msg) {};
Task.prototype.missable = function(count) {};
Task.prototype.isFinished = function() {};
Task.dump = function(filter) {};
Task.drop = function() {};
Task.flatten = function(source) {};
Task.arraynize = function(source) {};
Task.objectize = function(source) {};
Task.run = function(taskRoute, taskMap, callback, options) {};
```

## 参考情報

こちらも参考にしてください

- http://closure-compiler.appspot.com/home - Closure Compiler Service
- http://www37.atwiki.jp/aias-closurecompiler/ - Closure Compilerを使う 
- http://developer.cybozu.co.jp/tech/?p=502 JavaScriptをClosure CompilerのADVANCEDモードに完全対応させるその方法

[WebModuleCodePattern]: https://github.com/uupaa/WebModule/wiki/WebModuleCodePattern
[WebModule idiom]: https://github.com/uupaa/WebModule/wiki/WebModuleCodePattern#WebModuleIdiom
[Closure Compiler]: https://code.google.com/p/closure-compiler/
[Closure Compiler Service API]: https://developers.google.com/closure/compiler/docs/api-ref?hl=ja
