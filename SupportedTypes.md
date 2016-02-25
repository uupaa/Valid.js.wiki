WebModule に組み込まれている `$type` 関数や、`Valid.type` 関数の $type(**value**:Any, **types**:String):Boolean の **types** に指定できる型名の一覧です。

JavaScript が提供している Null や String などの 基本的な型名の他に、any, omit, integer などの特殊な型名やユーザが定義したクラス名を指定することがきます。

型名は大文字小文字を区別しますが、"Null" や "Undefined", "Any" などの型名は利便性のために小文字でも指定が可能です。



| type names                | ignore<br />case |            |
|---------------------------|------------------|------------|
| ---  基本型 ---           |                  |            |
| "Null"                    | YES              |            |
| "Undefined"               | YES              |            |
| "Array"                   |                  |            |
| "Object"                  |                  |            |
| "String"                  |                  |            |
| "Number"                  |                  | IEEE754, 整数,小数,NaN,Infinity |
| "Boolean"                 |                  |            |
| "RegExp"                  |                  |            |
| "Date"                    |                  |            |
| "Error" 及び派生型        |                  |            |
| --- TypedArray型 ---      |                  |            |
| "Uint8Array"              |                  |            |
| "Uint8ClampedArray"       |                  |            |
| "Uint16Array"             |                  |            |
| "Uint32Array"             |                  |            |
| "Int8Array"               |                  |            |
| "Int16Array"              |                  |            |
| "Int32Array"              |                  |            |
| "Float32Array"            |                  |            |
| "Float64Array"            |                  |            |
| --- 整数型 ---            |                  |            |
| "Int8"                    | YES              | -0x80 から 0x7f の整数             |
| "Int16"                   | YES              | -0x8000 から 0x7fff の整数         |
| "Int32"                   | YES              | -0x80000000 から 0x7fffffff の整数 |
| "Uint8"                   | YES              | 0x00 から 0xff の整数              |
| "Uint16"                  | YES              | 0x0000 から 0xffff の整数          |
| "Uint32"                  | YES              | 0x00000000 から 0xffffffff の整数  |
| --- 総称型 ---            |                  |             |
| "this"                    |                  | クラスのインスタンスを示す特殊な型 |
| "Any"                     | YES              | あらゆる型を示す特殊な型   |
| "Void"                    | YES              | "Undefined" の alias       |
| "Omit"                    | YES              | "Undefined|Null" の alias<br />省略可能を示す特殊な型 |
| "Integer"                 | YES              | 小数点を持たない数値を示す特殊な型 |
| "TypedArray"              |                  | TypedArray の何れかで有ることを示す特殊な型 |
| "Percent"                 | YES              | 0.0 から 1.0 までの数値 |
| --- Color 型 ---          |                  |             |
| "RRGGBB"                  |                  | 0x000000 から 0xffffff の整数      |
| "RRGGBBAA"                |                  | Uint32 の alias           |
| "AARRGGBB"                |                  | Uint32 の alias           |
| --- 特殊型 ---            |                  |             |
| "TransferableObject"      |                  | ArrayBuffer, CanvasProxy, MessagePort の何れか |
| "TransferableObjects", <br /> "TransferableObjectArray" |  | ArrayBuffer, CanvasProxy, MessagePort の何れかを要素に持つ配列 |                  |
| "FunctionArray"           |                  | 関数のみを要素にもつ配列           |
| --- ユーザ定義型 ---      |                  |             |
| ユーザ定義クラス          |                  | class MyClass などのユーザが定義したクラス名  |
| [DecoratedType(ユーザ定義型)](https://github.com/uupaa/WebModule/wiki/Validate#decorated-type) |                | "URLString" などのユーザが定義した型  |

