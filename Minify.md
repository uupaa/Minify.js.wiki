Minify.js は、node.js 上で動作する Minifier です。

WebModule の [`node ../WebModule/clone GITHUB-USER-NAME`](https://github.com/uupaa/WebModule/wiki/WebModuleWorkflow#webmodule-%E3%81%8B%E3%82%89%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E3%82%B3%E3%83%94%E3%83%BC%E3%81%97%E3%81%BE%E3%81%99) コマンドで生成した package.json を読み込み、JavaScript で書かれたソースコード を [Closure Compiler][] でコンパイルします。

Minify.js を利用する前に、 [Closure Compiler][] を `$ brew install closure-compiler` または `$ npm install -g uupaa.compile.js` でインストールしてください。

## Minify の各フェーズについて

Minify.js は、以下のフェーズを経て、ソースコードの結合と Minify を行います。

1. --module が指定されている場合は、[NodeModule][]の機能を使って package.json の読み込みを行い、  
   コンパイル対象のコードの一覧を作成します。この配列をAとします
2. 引数で指定されたソースコードファイル名の配列をBとします。
3. A と B をマージします
    - ソースコードの読み込み順はこの段階で解決されています
    - ソースコードの重複はこの段階で除去します
2. コンパイル対象のコードの一覧を元に、ソースコードを文字列として読み込み、  
   一つの大きなソースコードに文字列として結合します
3. ソースコード文字列の前後に、  
    - --header で指定したファイルの内容と --footer で指定したファイルの内容を結合します
4. ヘッダとフッタを結合した状態のソースコード文字列に対して [プリプロセス処理][] を行います
    - 文字列中の改行コードを "\n" に統一します
5. Closure Compiler による minify を行い、--output で指定されたファイルに保存します


# Usage

`node bin/Minify.js 引数...` を実行するとコンパイルを行います。

```sh
  node bin/Minify.js [@ラベル ...]
                     [--help]
                     [--verbose]
                     [--nowrap]
                     [--nocompile]
                     [--header ヘッダファイル名]
                     [--footer フッタファイル名]
                     [--keep]
                     [--simple]
                     [--strict]
                     [--pretty]
                     [--option 'コンパイルオプション']
                     [--extern ファイル名]
                     [--output 出力ファイル名]
                     [--module]
                     [入力ファイル名...]
```

| パラメタ | 機能 |
|------------------------|-----------------------|
| --help                 | ヘルプを表示します       |
| --verbose              | verbose mode にします  |
| --nowrap               | コンパイル後のファイルを [WebModule idiom][] でラップしません。<br />デフォルトはラップします |
| --nocompile            | コンパイルしません。ファイルの結合だけを行います。<br />@ラベルの削除も行われます |
| --header ヘッダファイル名 | ヘッダファイルを指定します。<br />結合したファイルの先頭にファイルの内容が埋め込まれます |
| --footer フッタファイル名 | フッタファイルを指定します。<br />結合したファイルの末尾にファイルの内容が埋め込まれます |
| --keep                 | 作業中で生成する中間ファイル(.Minify.tmp.js)を消さずに残します。<br />コンパイルエラーの特定に利用できます |
| --simple               | [Closure Compiler][] の SIMPLE_OPTIMIZATIONS モードでビルドします。<br />デフォルトは ADVANCED_OPTIMIZATIONS モードでコンパイルします |
| --strict               | コンパイルしたコードの先頭に `'use strict';` を追加します |
| --pretty               | 人間が見やすい形で出力します |
| --option コンパイルオプション | コンパイルオプションを指定します。複数指定可能です |
| --extern ファイル名      | 難読化を除外する識別子を記載したファイル名を指定します。<br /><del>複数指定可能です</del> |
| --module               | 依存モジュールがある場合はそれらのファイルを読み込んだ状態でビルドします |
| --output ファイル名      | 出力先のファイル名を指定します。既に出力先のファイルが存在する場合は上書きします |
| 入力ファイル名            | コンパイル対象のソースコードを指定します。<br />複数指定可能です。 |
| --label           | プリプロセスで削除するコードブロックのデフォルト値を指定します。<br />省略した場合は "@dev,@develop,@debug,@asset" が設定されます |
| @ラベル        | Minify.js は、コンパイル前の段階(プリプロセス段階)でソースコードから削除するコードブロックのラベルを指定します。<br />ここで指定したラベルは、<br />{@ラベル ... }@ラベル のコードブロックを削除した状態でコンパイルします。 <br />複数指定可能です。<br />--nocompile を指定した場合も、 @ラベルの削除は行われます。<br />`--label` でデフォルト値を指定しなかった場合は @dev, @develop, @debug, @assert コードブロックを削除します |


カレントディレクトリに package.json がある場合は、`x-build.files` から入力ファイルの情報を取得し、`x-build.output` を出力ファイルとして自動的に設定します。   
`x-build.target` には、[モジュールのターゲット](https://github.com/uupaa/WebModule/wiki/package.json#x-buildtarget)を指定します。 `["all"]` または `["browser", "worker", "node"]` の配列で指定します。  
リリースビルド時やテストページ(test/index.html, test/index.node.js)を作成するときに、target 情報を参照します。

```js
{
  "x-build": {
    "files":  ["入力ファイル名", ...],
    "output": "出力ファイル名",
    "target": ["Browser", "Worker", "Node"]
  }
}
```

`x-build.output` と `--output 出力ファイル` が同時に指定されている場合は、 `--output` を優先します。



## ビルド例

[WebModule/lib/Zzz.js](https://github.com/uupaa/WebModule/blob/master/lib/Zzz.js) を、 `npm run build`, `npm run build-simple`, `npm run build-release` の三通りの方法でビルドしてみます。

```js
// @name: Zzz.js
// @require: Valid.js

(function(global) {
"use strict";

// --- variable --------------------------------------------
//{@assert
var Valid = global["Valid"] || require("uupaa.valid.js");
//}@assert

var _inNode = "process" in global;
var _inWorker = "WorkerLocation" in global;
var _inBrowser = "self" in global;

// --- define ----------------------------------------------
// --- interface -------------------------------------------
function Zzz(value) { // @arg Number/Integer: the value.
                      // @help: Zzz
//{@assert
    _if(!Valid.type(value, "Number/Integer"), "Zzz(value)");
//}@assert

    this._value = value;
}

Zzz["name"] = "Zzz";
Zzz["repository"] = "https://github.com/uupaa/Zzz.js";

Zzz.prototype["value"]     = Zzz_value;     // Zzz#value():Number/Integer
Zzz.prototype["isNumber"]  = Zzz_isNumber;  // Zzz#isNumber():Boolean
Zzz.prototype["isInteger"] = Zzz_isInteger; // Zzz#isInteger():Boolean
/* or
Zzz.prototype = {
    "constructor":  Zzz,
    "value":        Zzz_value,     // Zzz#value():Number/Integer
    "isNumber":     Zzz_isNumber,  // Zzz#isNumber():Boolean
    "isInteger":    Zzz_isInteger, // Zzz#isInteger():Boolean
};
 */

// --- implement -------------------------------------------
function Zzz_value() { // @ret Number/Integer: get value.
                       // @help: Zzz#value
    return this._value;
}

function Zzz_isNumber() { // @ret Boolean: valie is Number
                          // @help: Zzz#isNumber
    return typeof this._value === "number";
}

function Zzz_isInteger() { // @ret Boolean: valie is Integer
                           // @help: Zzz#isInteger
    return typeof this._value === "number" &&
           Math.ceil(this._value) === this._value;
}

//{@assert
function _if(value, msg) {
    if (value) {
        console.error(Valid.stack(msg));
        throw new Error(msg);
    }
}
//}@assert

// --- export ----------------------------------------------
//{@node
if (_inNode) {
    module["exports"] = Zzz;
}
//}@node
if (global["Zzz"]) {
    global["Zzz_"] = Zzz; // already exsists
} else {
    global["Zzz"]  = Zzz;
}

})((this || 0).self || global);
```

- 通常ビルド(コードの可読性を維持しつつ、ADVANCEDモードでビルド)
    ```sh
    $ npm run build

    > node node_modules/uupaa.minify.js --output ./lib/Zzz.min.js --verbose --keep --pretty ./lib/Zzz.js
    ```
    ```js
    (function(global){
    var a = (this || 0).self || global;
    function b(c) {
      this.a = c
    }
    var d = "process" in a;
    b.name = "Zzz";
    b.repository = "https://github.com/uupaa/Zzz.js";
    b.prototype.value = function() {
      return this.a
    };
    b.prototype.isNumber = function() {
      return"number" === typeof this.a
    };
    b.prototype.isInteger = function() {
      return"number" === typeof this.a && Math.ceil(this.a) === this.a
    };
    d && (module.exports = b);
    a.Zzz ? a.Zzz_ = b : a.Zzz = b;

    })((this || 0).self || global)
    ```

- デバッグビルド(コードの可読性を維持しつつ、SIMPLEモードでビルド)
    ```sh
    $ npm run build-simple

    > node node_modules/uupaa.minify.js --output ./lib/Zzz.min.js --verbose --keep --pretty --nowrap --simple ./lib/Zzz.js
    ```
    ```js
    (function(b) {
      function a(a) {
        this._value = a
      }
      a.name = "Zzz";
      a.repository = "https://github.com/uupaa/Zzz.js";
      a.prototype.value = function() {
        return this._value
      };
      a.prototype.isNumber = function() {
        return"number" === typeof this._value
      };
      a.prototype.isInteger = function() {
        return"number" === typeof this._value && Math.ceil(this._value) === this._value
      };
      "process" in b && (module.exports = a);
      b.Zzz ? b.Zzz_ = a : b.Zzz = a
    })((this || 0).self || global);
    ```

- リリースビルド(コードからホワイトスペースを除去し、ADVANCEDモードでビルド)
    ```sh
    $ npm run build-release

    > node node_modules/uupaa.minify.js --output ./lib/Zzz.min.js --verbose --build all
    ```
    ```js
    (function(global){
    var a=(this||0).self||global;function b(c){this.a=c}var d="process"in a;b.name="Zzz";b.repository="https://github.com/uupaa/Zzz.js";b.prototype.value=function(){return this.a};b.prototype.isNumber=function(){return"number"===typeof this.a};b.prototype.isInteger=function(){return"number"===typeof this.a&&Math.ceil(this.a)===this.a};d&&(module.exports=b);a.Zzz?a.Zzz_=b:a.Zzz=b;
})((this || 0).self || global)
    ```

## --nowrap

コンパイル後のファイルを [WebModule idiom][] でラップしません。

デフォルトでは、以下のようにラップします

```js
(function(global) { // 上下を WebModule idiom でラップします

// ここにコンパイルしたソースコードが入ります。

})(this.self || global) // 上下を WebModule idiom でラップします
```

## --option

`--option コンパイルオプション` を指定すると、コンパイル時の動作を指定できます。


- 人間が見やすい形にフォーマットを整えます(`--pretty` オプションと同じ結果になります)
    ```sh
    $ node bin/Minify.js --option 'formatting pretty_print'
    ```

- [Closure Compiler][] を使う事により、[AMD や CommonJS で書かれたモジュールも展開した状態でコンパイルが可能](http://stackoverflow.com/questions/11422821/can-closure-compiler-build-commonjs-modules)です
    ```sh
    $ node bin/Minify.js --option 'transform_amd_modules' --option 'process_common_js_modules' --option 'common_js_entry_module=Foo.js/lib/Foo.js' --option 'common_js_module_path_prefix=Foo' --output ./lib/Foo.min.js
    ```

- ソースマップを出力します
    ```sh
    $ node bin/Minify.js --option 'create_source_map 出力先のファイル名'
    ```


## --module

外部モジュールの package.json を再帰的に読み込み、モジュールが必要としているモジュールやファイルの一覧を取得し、依存関係を解決したうえでビルドします。

```sh
$ node bin/Minify.js --module --output a.js
```

- package.json の dependencies に、そのモジュールが必要としている外部モジュール(コンパイルに先立ち、読み込んでおく必要のあるファイル)の一覧を設定しておく必要があります
    - dependencies に書かれたモジュール名がさらにサブモジュールを必要としている場合はそれらを再帰的にたどり、コンパイルに必要なファイルを列挙します
    - Minify.js は、設定ファイルに書かれた情報を元に、依存関係を自動的に解決します
- `x-build.inputs` には、node, worker, browser の全ての環境で必要となるファイルの一覧を、モジュールからの相対パスで指定します

```json
{
    "dependencies": {
        "外部モジュール名1": ...,
        "外部モジュール名2": ...
    },
    "x-build": {
        "output": "./lib/Foo.min.js",
        "inputs": [
            "./lib/Foo.js",
            "./lib/FooComponent1.js",
            "./lib/FooComponent2.js",
               :
        ]
    }
}
```

## @ラベル で指定されたコードブロックを削除する

Minify.js に @node や @assert を指定すると、それらのコードブロックを削除した状態でコンパイルします。 
デフォルトでは、 @assert と @debug を指定した状態です。


`//{@node ... //}@node` と `//{@assert ... //}@assert` のコードブロックを持った source.js を

```js
// source.js

//{@assert
function _if(booleanValue, errorMessageString) {
    if (booleanValue) {
        throw new Error(errorMessageString);
    }
}
//}@assert

//{@node
if (_inNode) {
    module["exports"] = Device;
}
//}@node
```

以下のコマンドでコンパイルすると、これらのコードブロックを削除した状態でコンパイルを行います。

```sh
$ node bin/Minify.js @node @assert --output a.out source.js
```

コンパイル結果はこうなります。out.js は空っぽの状態になります。

```js
// out.js


```


## --extern

`--extern ファイル名` を使うと、リネームされたくない識別子やプロパティを保護できます。

以下のような [Closure Compiler]が理解できるフォーマットのファイルを用意し、 `--extern ファイル名` で指定します。

```js
var Task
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