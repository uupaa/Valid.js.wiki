JavaScript には静的な型チェックと Assertion がありません。  
(Assertion とは、プログラマーが「この場合はこうあるべき」と考えている内容をコードで表明したものです。プログラムの矛盾やバグを実行時に検出する目的で使われます)
  
Valid.js は JavaScript に不足している型チェックと、Assertion + α な便利機能( [Valid.type][], [Valid.keys][], [Valid.some][], [Valid.json][], [Valid.stack][] )を提供します。

## リリース環境への対応

Assertion コードは、デバッグ時には大変有効な機能ですが、十分にデバッグが終わっている前提のリリースビルドにおいては、ただのオーバーヘッドを生むだけの存在になります。

プログラマーは、なんとかしてリリースビルドからそれらを取り除く必要がありますが、  
[WebModule][] + [Minify.js][] な環境では以下のように半自動化されています。 

### リリースビルドしたコードから Assertion コードを取り除く

[Minify.js][] には、{@assert ... }@assert や {@debug ... }@debug で囲われたコードブロックをビルド時に自動的に削除する機能(プリプロセス)があります。これを利用します。

```js
//{@assert
for (var i = 0; i < 10000000000; ++i) { console.log(i); }
//}@assert
```

上記のコードを [Minify.js][] でビルド(`$ npm run build-release`) すると全て消えます。

```js


```


## Valid.js の使い方

以下のように variable ブロックで Valid.js を import (require) してください。  
(WebModule 以外の環境で利用する方は、ここは気にしないでください)

```js
(function(global) {

// --- variable --------------------------------------------
//{@assert
var Valid = global["Valid"] || require("uupaa.valid.js");
//}@assert

```

続いて、引数の型や値のチェックを行いたい関数に、{@assert ... }@assert ブロックとともに、[Valid.type][] を使ったコードを記述していきます。

以下の theFunction は引数(param, callback) をチェックせず、別の関数 theFunction2 にそのまま渡しています。  
theFunction は渡された引数に問題があるかどうかをチェックしていないため、より深い部分(theFunction2)でエラーが発生した場合に、原因特定に無駄な時間がかかる、脆弱でナイーブなコードになっています。  

```js
// 元のナイーブなコード
function theFunction(param,      // @arg Object: { type, target }
                                 //     param.type - String: "DOM" or "SVG" or "CSS"
                                 //     param.target - String(= ""):
                     callback) { // @arg Function(= null): callback(param.type:String, param.target:String = ""):void
    theFunction2(param, callback);
}
function theFunction2(param, callback) {
    if (callback) {
        callback(param.type, param.target);
    }
}
```

このような脆弱でナイーブなコードを、より頑強でソリッドなコードにするのが Valid.js です。

以下のようにすることで、型のチェック, 値のチェック, param keys のバリデーションが行えます。

```js
// ソリッドなコード
function theFunction(param,      // @arg Object: { type, target }
                                 //     param.type - String: "DOM" or "SVG" or "CSS"
                                 //     param.target - String(= ""):
                     callback) { // @arg Function(= null): callback(param.type:String, param.target:String = ""):void
//{@assert
    // param が Object型 で、param の key は source と target 以外にありえない事をチェックしています。
    // 問題がある場合は、_if(...) により、theFunction のコードをコンソールにダンプし、例外を上げます。
    _if(!Valid.type(param, "Object", "type,target"), theFunction, "param");
    
    // param.type が String型 で、 "DOM", "SVG", "CSS" のどれかな事をチェックしています
    _if(!Valid.type(param.type, "String") || !/^(DOM|SVG|CSS)$/.test(param.type), theFunction, "param.type");

    // param.target が String型または省略可能な事をチェックしています
    _if(!Valid.type(param.target, "String/omit"), theFunction, "param.target");

    // callback が Function型で省略可能な事をチェックしています
    _if(!Valid.type(callback, "Function/omit"), theFunction, "callback");
//}@assert

    theFunction2(param, callback);
}
function theFunction2(param, callback) {
    if (callback) {
        callback(param.type, param.target);
    }
}
//{@assert
function _if(value, fn, hint) {
    if (value) {
        var message = fn.name + "(" + hint + ")";

        console.error(Valid.stack(message));
        Help(fn, hint);
        throw new Error(message);
    }
}
//}@assert
```

```js
theFunction({ type: "Canvas", target: "..." }, function(type, target) { });
```

上記の誤った( type: "Canvas" )のコードを指定すると、Valid.js が機能する様子を確認することができます。  
Assertion が発動すると、DevTools のコンソールに theFunction の内容がダンプされ、
問題が param.type にあることをハイライトのヒントで表示しています。

![](http://gyazo.com/33872686391e379c1f010a799ae8af34.png)


## Valid.type

Valid.type(value:Any, types:String, validate:String/JSON = null):Boolean は、value の型が types のいずれかと一致する場合は true を返し、全て一致しない場合は false を返します。

types には value が取りうる型名を複数指定可能です。複数指定する場合は "Object/Function" のようにスラッシュ(/)区切りで指定します。型名は大文字小文字を区別しません。

```js
Valid.type(123, "String");          // -> false
Valid.type(null, "null/undefined"); // -> true
```

value が types のいずれかのベースクラスと型が一致するかどうかも比較できます。

```js
Valid.type(new TypeError(), "TypeError"); // -> true
Valid.type(new Error(), "TypeError"); // -> false
Valid.type(new TypeError(), "Error"); // -> true (TypeError は Error から派生しているため true になります)
```

ユーザ定義クラスとインスタンスも指定できます。

```js
function MyClass() { }

var myclass = new MyClass();

Valid.type(myclass, "MyClass"); // -> true
```

特別な機能をもった型名も存在します。

| types   |         |
|---------|---------|
| "omit"  | 引数が省略可能なことを明示します。<br />"null/undefined" と同じ結果になります |
| "integer" | 小数点以下を持たない数値なら true になります |
| "json"    | Valid.json で、JSON Scheme のバリデーションを行います |
| "typedarray" | value が TypedArray 型なら true になります |

Valid.type(object, "Object", "key1,key2") とすることで、 型と [Valid.keys] による key のチェックを同時に行うことができます。

```js
var object = {
        "foo": 1,
        "bar": 2,
        "buz": 3,
    };

Valid.type(object, "Object", "foo,bar"); // -> false (想定外のkey "buz" が存在するため false になる)
Valid.type(object, "Object", "foo,bar,buz,pee"); // -> true ("pee" が省略されているものとして true になる)
```

## Valid.keys

Valid.keys(value:Object, keys:String):Boolean は、value が 想定外の key を含んでいる場合に false を返します。  
複数の key を指定する場合は、カンマで連結し "foo,bar,buz" のように指定します。

```js
var object = {
        "foo": 1,
        "bar": 2,
        "buz": 3,
    };

Valid.keys(object, "foo,bar"); // -> false (想定外のkey "buz" が存在するため false になる)
Valid.keys(object, "foo,bar,buz,pee"); // -> true ("pee" が省略されているものとして true になる)
```

## Valid.some

Valid.some(value:String|null|undefined, candidate:Object|String, ignoreCase:Boolean = false):Boolean は、value が candidate で指定された文字列のどれかである場合に true を返します。

value が null または undefined の場合も true を返します。

candidate には、区切り文字で区切られた文字列を指定します。区切り文字はカンマ(,), パイプ(|), スラッシュ(/) の何れかです。  
ignoreCase が true なら大文字小文字を区別せずに比較します。

```js
function Valid_some(value,        // @arg String|null|undefined - "a"
                    candidate,    // @arg Object|String - "a|b|c"
                    ignoreCase) { // @arg Boolean = false
                                  // @ret Boolean - true -> has, false -> has not
    ignoreCase = ignoreCase || false;

    if (value === null || value === undefined) {
        return true; // [!]
    }
    var keys = typeof candidate === "string"              ? candidate.split(SPLITTER)
             : candidate.constructor === ({}).constructor ? Object.keys(candidate)
             : [];

    if (ignoreCase) {
        value = value.toLowerCase();
    }
    return keys.some(function(token) {
        if (ignoreCase) {
            return value === token.toLowerCase();
        }
        return value === token;
    });
}
```

```js
Valid.some("foo", "foo|bar"); // -> true
Valid.some(null, "foo|bar"); // -> true
```

## Valid.json

Valid.json(json:Object, scheme:Object):Boolean は、json と scheme を比較し一致する場合に true を返します。

json と同じ階層構造を持ち、各要素の型が一致する JSON Object を scheme に指定します。  
各要素の値は一致している必要はありません。

```js
var json = {
        "key1": "abc",
        "key2": 123
    };
var scheme = {
        "key1": "", // scheme.key1 は String 型
        "key2": 0   // scheme.key2 は Number 型
    };

Valid.json(json, scheme); // -> true
```

```js
var json = {
        "key1": "abc",
        "key2": [
            {
                "key3": [
                    1111111111,
                    false
                ]
            }
        ]
    };
var scheme = {
        "key1": "",        // scheme.key1 は String 型
        "key2": [          // scheme.key2 は Array 型
            {              // scheme.key2[0] は Object 型
                "key3": [  // scheme.key2[0].key3 は Array 型
                    0,     // scheme.key2[0].key3[0] は Number 型
                    true   // scheme.key2[0].key3[1] は Boolean 型
                ]
            }
        ]
    };

Valid.json(json, scheme); // -> true
```

## Valid.stack

Valid.stack(message:String = "", depth:Integer = 3):String は、スタックトレースを生成し、depth 分の行をカットした文字列を返します。
message を指定すると、文字列の先頭行に設定します。

```js
Valid.stack("Hello callstack");

"Hello callstack
    at FrameMirror.evaluate (native)
    at Object.evaluate (<anonymous>:354:28)
    at Object.InjectedScript._evaluateOn (<anonymous>:641:39)
    at Object.InjectedScript._evaluateAndWrap (<anonymous>:580:52)
    at Object.InjectedScript.evaluateOnCallFrame (<anonymous>:691:21)
    at testValidType (file://localhost/Users/obara.takao/oss/my/Valid.js/test/test.js:62:16)
    at _next (file://localhost/Users/obara.takao/oss/my/Valid.js/node_modules/uupaa.test.js/lib/Test.js:212:13)
    at _runTest (file://localhost/Users/obara.takao/oss/my/Valid.js/node_modules/uupaa.test.js/lib/Test.js:206:5)"
```



[WebModule]: https://github.com/uupaa/WebModule/wiki/WebModule
[Minify.js]: https://github.com/uupaa/Minify.js/wiki/Minify
[Valid.type]: #validtype
[Valid.some]: #validsome
[Valid.keys]: #validkeys
[Valid.json]: #validjson
[Valid.stack]: #validstack