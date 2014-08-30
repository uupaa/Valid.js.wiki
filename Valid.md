JavaScript には静的な型チェックと Assertion がありません。  
(Assertion とは、プログラマーが「この場合はこうあるべき」と考えている内容をコードで表明したものです。プログラムの矛盾やバグを実行時に検出する目的で使われます)
  
Valid.js は JavaScript に不足している型チェックと、Assertion + α な便利機能( [Valid.type][], [Valid.keys][], [Valid.some][], [Valid.json][], [Valid.stack][] )を提供します。

## リリース環境への対応

Assertion コードは、デバッグ時には大変有効な機能ですが、十分にデバッグが終わっている前提のリリースビルドにおいては、ただのオーバーヘッドを生むだけの存在になります。

プログラマーは、なんとかしてリリースビルドからそれらを取り除く必要がありますが、  
[WebModule][] + [Minify.js][] な環境では以下のように半自動化されています。 

### リリースビルドしたコードから Assertion コードを取り除く

[Minify.js][] には、`{@dev ... }@dev`, `{@debug ... }@debug`, `{@assert ... }@assert` で囲われたコードブロックをビルド時に自動的に削除する機能(プリプロセス)があります。Valid.js でもこれを利用します。

```js
//{@assert
for (var i = 0; i < 10000000000; ++i) { console.log(i); }
//}@assert

//{@dev
alert("develop");
//}@dev

//{@debug
alert("debug");
//}@debug
```

上記のコードを [Minify.js][] でビルド(`$ npm run build-release`) すると全て消えます。

```js


```


## Valid.js の使い方

以下のように validate / assertions ブロックに {@dev ... }@dev コードブロックを埋め込みます。


```js
(function(global) {

// --- validate / assertions -------------------------------
//{@dev
function $valid(val, fn, hint) { if (global["Valid"]) { global["Valid"](val, fn, hint); } }
function $type(obj, type) { return global["Valid"] ? global["Valid"].type(obj, type) : true; }
//function $keys(obj, str) { return global["Valid"] ? global["Valid"].keys(obj, str) : true; }
function $some(val, str, ignore) { return global["Valid"] ? global["Valid"].some(val, str, ignore) : true; }
//function $args(fn, args) { if (global["Valid"]) { global["Valid"].args(fn, args); } }
//}@dev

// --- exports ---------------------------------------------

})((this || 0).self || global);
```

利用する場合は、 

```js
function foo(value) { // @arg Boolean = false  

//{@dev
    $valid($type(value, "Boolean|omit"), foo, "value");
//}@dev

}
```

のようにします。  

こうすることで、Valid.js が import されている場合に、Valid() と Valud.type() などの機能が有効化されます。

以下のように直接 import して使用すると、WebModule 以外の環境で動作させるのが面倒になるため、おすすめできません。

```js
(function(global) {

// --- dependency modules ----------------------------------
var Valid = global["Valid"] || require("uupaa.valid.js"); // お勧めしません

// --- implements ------------------------------------------
function foo(value) { // @arg Boolean = false  

//{@dev
    $valid($type(value, "Boolean|omit"), foo, "value");
//}@dev

}

// --- validate / assertions -------------------------------

// --- exports ---------------------------------------------

})((this || 0).self || global);
```



続いて、引数の型や値のチェックを行いたい関数の内側に、{@dev ... }@dev ブロックとともに、 $valid と $type を使ったコードを記述していきます。

以下の foo は引数(param, callback) をチェックせず、別の関数 bar にそのまま渡しています。  
foo は渡された引数に問題があるかどうかをチェックしていないため、より深い部分(bar)でエラーが発生した場合に、原因の特定に手間がかかるナイーブ(脆弱)なコードになっています。  

```js
// ナイーブなコード
function foo(param,      // @arg Object - { type, target }
                         // @param.type String - "DOM" or "SVG" or "CSS"
                         // @param.target String = ""
             callback) { // @arg Function = null - callback(param.type:String, param.target:String = ""):void
    bar(param, callback);
}

function bar(param, callback) {
    if (callback) {
        callback(param.type, param.target);
    }
}
```

このようなナイーブなコードを、より頑強でソリッドなコードにするのが Valid.js です。

以下のようにすることで、型のチェック, 値のチェック, param keys のバリデーションが行えます。

```js
// ソリッドなコード
function foo(param,      // @arg Object - { type, target }
                         // @param.type String - "DOM" or "SVG" or "CSS"
                         // @param.target String = ""
             callback) { // @arg Function = null - callback(param.type:String, param.target:String = ""):void
//{@dev
    // [1] param が Object型 な事を確認しています
    // [2] Object.keys(param) に含まれる key が "type" と "target" で、それ以外の不純物がない事を確認しています
    // [3] param.type が String型 で、 内容が "DOM", "SVG", "CSS" の何れかである事を確認しています
    // [4] param.target が String型 で省略可能な事をチェックしています
    // [5] callback が Function型で省略可能な事をチェックしています

    $valid($type(param, "Object"), foo, "param"); // [1]
    $valid($keys(param, "type|target"), foo, "param"); // [2]
    $valid($type(param.type, "String") && $some(param.type, "DOM|SVG|CSS"), foo, "param.type"); // [3]
    $valid($type(param.target, "String|omit"), foo, "param.target"); // [4]
    $valid($type(callback, "Function|omit"), foo, "callback"); // [5]
//}@dev

    bar(param, callback);
}

function bar(param, callback) {
    if (callback) {
        callback(param.type, param.target);
    }
}
```

```js
foo({ type: "Canvas", target: "..." }, function(type, target) { });
```

上記の誤った( type: "Canvas" )のコードを指定すると、Valid.js が機能する様子を確認することができます。  
Assertion が発動すると、DevTools のコンソールに foo の内容がダンプされ、
問題が param.type にあることをハイライトのヒントで表示しています。

![](http://gyazo.com/33872686391e379c1f010a799ae8af34.png)


## Valid.type

Valid.type(value:Any, types:String):Boolean は、value の型が types のいずれかと一致する場合に true を返します。

types には value が取りうる型名を複数指定可能です。複数指定する場合は "Object|Function" のように区切って指定します。型名は大文字小文字を区別しません。  
区切り文字に使用できる文字種は、カンマ(,), パイプ(|), スラッシュ(/) の何れかです。

```js
Valid.type(123, "String");          // -> false
Valid.type(null, "null|undefined"); // -> true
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


## Valid.keys

Valid.keys(value:Object|null|undefined, keys:String):Boolean は、Object.keys(value) が返す Array に想定外の key が含まれている場合に false を返します。  
keys に複数の key を指定する場合は、区切り文字で連結し "foo|bar|buz" のように指定します。

```js
var object = {
        "foo": 1,
        "bar": 2,
        "buz": 3,
    };

Valid.keys(object, "foo|bar"); // -> false (想定外のkey "buz" が存在するため false になる)
Valid.keys(object, "foo|bar|buz|pee"); // -> true ("pee" が省略されているものとして true になる)
```

## Valid.some

Valid.some(value:String|null|undefined, candidate:Object|String, ignoreCase:Boolean = false):Boolean は、value が candidate で指定された文字列のどれかである場合に true を返します。  
candidate が Object の場合は、事前に `candidate = Object.keys(candidate).join("|")` を行います。

value が null または undefined の場合は true を返します。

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
各要素の型の一致をチェックします。値が一致している必要はありません。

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