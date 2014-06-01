Minify.js は結合したソースコードに対して

1. 改行コードを統一する
2. {@label ... }@lable コードブロックを[除去する](#label)

といったプリプロセス処理を施します。


## label で指定されたコードブロックを除去する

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
$ node bin/Minify.js --label @node --label @dev --source a.js --output a.out.js
```

結果はこうなります。a.out.js は空っぽの状態になります。

```js
// a.out.js


```
