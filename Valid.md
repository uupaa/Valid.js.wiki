JavaScript には、静的な型のチェック機能と Assertion 機能がありません。  
(Assertion とは、プログラマーが「この場合はこうあるべき」と考えている内容をコードで表明したものです。プログラムの矛盾やバグを実行時に検出することができます)
  
Valid.js は [WebModule][] 用に、動的な型チェック機能と、Assertion + α な便利機能( [Valid.type][], [Valid.keys][], [Valid.json][], [Valid.stack][] )を提供します。

## リリース環境への対応

Assertion はデバッグ時には大変有効な機能ですが、十分にデバッグが終わっているであろうリリース環境においては、ただのオーバーヘッドを生むだけの不要な存在になります。

なんとかしてリリースビルドしたコードから Assertion 用の機能を取り除く必要があります。

[WebModule][] + [Minify.js][] では以下のようにします。 

### リリースビルドしたコードから Assertion 用の機能を取り除く方法

リリース環境で Assertion 関連のコードが自動的に削除されるようにするには、Valid.js に関係するコードを {@assert ... }@assert で囲っておきます。  

{@assert ... }@assert で囲った部分は、[Minify.js][] によるリリースビルドで自動的に削除され、コードの容量を削減できます。

```js
//{@assert
for (var i = 0; i < 10000000000; ++i) { console.log(i); }
//}@assert
```

上記のコードを [Minify.js][] でリリースビルド(`$ npm run build-release`) すると以下のように、全て無かった事になります。

```js


```


## Valid.js の使い方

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

Valid.type(value:Any, types:String, validate:String/JSON = null):Boolean は、value の型が types のいずれかと一致する場合は true を返し、全て一致しない場合は false を返します。

types には value が取りうる型名を複数指定可能です。その場合は "Object/Function" のようにスラッシュ(/)区切りで指定します。

```js
Valid.type(123, "String");          // -> false
Valid.type(null, "null/undefined"); // -> true
```

value が types のいずれかのベースクラスと型が一致するかどうかも比較できます。

```js
Valid.type(new TypeError(), "TypeError"); // -> true
Valid.type(new Error(), "TypeError"); // -> false (これは false になります)
Valid.type(new TypeError(), "Error"); // -> true (TypeError は Error から派生しているため true になります)
```

もちろん、ユーザが定義したクラスとインスタンスも指定できます。

```js
function MyClass() { }

var myclass = new MyClass();

Valid.type(myclass, "MyClass"); // -> true
```

types には、通常の型名の他に、特殊な型名も指定できます。

| types   |         |
|---------|---------|
| "omit"  | "null/undefined" と同じです。引数が省略可能な場合に指定します |
| "integer" | 小数点以下を持たない数値なら true になります |
| "json"    | value が JSON Object で、バリデーションを行う場合に指定します |
| "typedarray" | value が TypedArray 型なら true になります |
 

types に "Object" を指定し、第三引数の validate に key名を列挙すると、未知の key が指定されている場合に false を返すようになります。  
複数のkeyをチェックする場合はカンマ(,)で連結します。

```js
var object = {
        "foo": 1,
        "bar": 2,
        "buz": 3,
    };
Valid.type(object, "Object", "foo,bar"); // -> false (未知のkey "buz" が存在する)
Valid.type(object, "Object", "foo,bar,buz,pee"); // -> true ("pee" が省略されているものとして true になる)
```


```

types に "Object" または "JSON" を指定し、validate に key名や JSON を指定すると、Object の key をバリデーションします。

```js
var json = {
    
    };
Valid.type("JSON

```

[WebModule]: https://github.com/uupaa/WebModule/wiki/
[Minify.js]: https://github.com/uupaa/Minify.js/wiki/
[Valid.type]: #validtype
[Valid.keys]: #validkeys
[Valid.json]: #validjson
[Valid.stack]: #validstack