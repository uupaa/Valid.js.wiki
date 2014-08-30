### old style

初期の WebModule では直接 Valis.js を import するスタイルが使われていましたが、このスタイルは古く、既に利用されていません。

以下の古いスタイルは、WebModule 以外の環境で動作させるのが面倒になるため、可能ならば現在の[新しいスタイル](Valid#validjs-%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)に書き換えを行ってください。

```js
(function(global) {

// --- dependency modules ----------------------------------
var Valid = global["Valid"] || require("uupaa.valid.js"); // お勧めしません

// --- implements ------------------------------------------
function foo(value) { // @arg Boolean = false  

//{@dev
    Valid(Valid.type(value, "Boolean|omit"), foo, "value");
//}@dev

}

// --- validate / assertions -------------------------------

// --- exports ---------------------------------------------

})((this || 0).self || global);
```
