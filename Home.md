JavaScript には静的な型チェックと Assertion がありません。  
(Assertion とは、プログラマーが「この場合はこうあるべき」と考えている内容をコードで表明したものです。プログラムの矛盾やバグをコンパイル時や実行時に検出する目的で使われます)
  
Valid.js は JavaScript に不足している型チェック機能( [Valid.type](Valid#validtype) )や、データの中身を検証する機能( [Valid.keys](Valid#validkeys), [Valid.values](Valid#validvalues) ), JSON の型チェックを行う機能( [Valid.json](Valid#validjson) ), スタックトレースをダンプする機能( [Valid.stack](Valid#validstack) )を提供します。

[サポートしている型の一覧](./SupportTypes) も参照してください。

## リリース環境への対応

Assertion は、デバッグ中は大変有効な機能ですが、十分にデバッグが終わっている前提のリリースビルドにおいては、オーバーヘッドを生む不要な存在です。

WebModule を使うと、リリースビルドから Assertion を取り除くことができます。

### to remove the assertion code from release builds.

リリースビルドから Assertion コードを取り除くには以下のようにします。

WebModule には、`{@dev ... }@dev`, `{@debug ... }@debug`, `{@assert ... }@assert` で囲われたコードブロックをビルド時に自動的に削除する機能(プリプロセス)があります。Valid.js でもこれを使ってコードを取り除きます。

```js
// このコードは残ります
console.log("hello")

//{@assert
for (var i = 0; i < 10000000000; ++i) {
    console.log(i);
}
//}@assert

//{@dev
alert("develop");
//}@dev

//{@debug
alert("debug");
//}@debug
```

上記のコードを `npm run min` でビルドすると、  
`{@assert ... }@asset`,  
`{@debug ... }@debug`,  
`{@dev ... }@dev`,  
部分は全て消えます。

```js
// このコードは残ります
console.log("hello")


```