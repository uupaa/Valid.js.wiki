JavaScript には、静的な型のチェック機能と Assertion 機能が不足しています。  
Valid.js は、動的な型チェック機能と、Assertion 機能を提供します。  
Valid.js は [WebModule][] に適合したモジュールとして書かれていますが、一般的な JavaScript でも利用可能です。

Assertion とは、プログラマーが「この場合はこうあるべき」と考えている内容をコードで表明したものです。  
値のチェックを行い、問題が発生している場合は、プログラムの実行を中断する目的で利用します。  

Assertion を使うと、プログラムの矛盾やバグを実行時に検出することができます。

Valid.js は、Assertion 機能として利用できる [Valid.type][], [Valid.keys][], [Valid.json][], [Valid.stack][] を提供しています。

## リリース環境への対応
Assertion 機能は、デバッグ時には有効ですが、リリース環境では不要になります。

リリース環境で Assertion 関連のコードが自動的に削除されるようにするには、Valid.js に関係するコードを {@assert ... }@assert で囲っておきます。  

{@assert ... }@assert で囲った部分は、[Minify.js][] によるリリースビルドで自動的に削除され、コードの容量を削減できます。  


## 使い方

以下のように variable ブロックで Valid.js を import (require) してください。  

```js
(function(global) {

// --- variable --------------------------------------------
//{@assert
var Valid = global["Valid"] || require("uupaa.valid.js");
//}@assert

```

続いて、引数の型や値のチェックを行いたい関数に、{@assert ... }@assert ブロックとともに、Valid.test を使ったコードを記述していきます。

以下の theFunction は引数(param, callback) のチェックをせずに、別の関数 theFunction2 に渡しています。
theFunction は渡された引数に問題があることをチェックしていないため、深い部分でエラーが発生した場合に問題の特定に無駄な時間が必要になるナイーブなコードになっています。  

```js
// 元のナイーブなコード
function theFunction(param,      // @arg Object: { source, target }
                                 //     param.source - String:
                                 //     param.target - String(= ""):
                     callback) { // @arg Function(= null): callback(param.source:String, param.target:String = ""):void
    theFunction2(para, callback);
}
function theFunction2(param, callback) {
    callback(param.source, param.target); // callback が null な場合はここで例外が発生します
}
```

ソリッドなコードにするために、Valid.js の機能を導入し、型のチェック, 値のチェック, Object の key をバリデーションしましょう。

```js
// ソリッドなコード
function theFunction(param,      // @arg Object: { source, target }
                                 //     param.source - String:
                                 //     param.target - String(= ""):
                     callback) { // @arg Function(= null): callback(param.source:String, param.target:String = ""):void
//{@assert
    // param が Object型 で, param の key は source と target 以外にありえない事をチェックしています。
    // 問題がある場合は、_if(...) により、theFunction のコードをコンソールにダンプし、例外を上げます。
    _if(!Valid.type(param, "Object", "source,target"), theFunction, "param");
    
    // callback が Function型で省略可能な事をチェックしています
    _if(!Valid.type(callback, "Function/omit"), theFunction, "callback");
//}@assert

    theFunction2(para, callback);
}
```

_if(...) 関数の実装です

```js
//{@assert
function _if(value, fn, hint) {
    if (value) {
        var message = fn.name + "(" + hint + ")";

        console.error(Valid.stack(message));
        if (global["Help"]) {
            global["Help"](fn, hint);
        }
        throw new Error(message);
    }
}
//}@assert
```

## Valid.type

Valid.type(value:Any, types:String, validate:String/JSON = null):Boolean は、value の型が types な事を確認します。



[Minify.js]: https://github.com/uupaa/Minify.js/wiki/