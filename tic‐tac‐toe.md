## 環境構築時のトラブル対応

[チュートリアル：三目並べ – React](https://ja.react.dev/learn/tutorial-tic-tac-toe)

チュートリアルのコードがローカルで上手く動かなかったので、以下の手順を参考に再構築した

[GitHub - facebook/create-react-app: Set up a modern web app by running one command.](https://github.com/facebook/create-react-app/tree/main) 

```
npx create-react-app my-app
```
チュートリアルからダウンロードしたプロジェクトファイルの`src`をすべて消して、上記コマンドでアプリを作って、そこのsrcフォルダを入れ替える方式にした

## Props

Propsという引数的な機能を使ってみた

引数的なもの？
どうやら、const的な引数らしい
・値を変えられない
・親から渡される
・渡ってきた値の検証、設定が可能

変数の値を表示したい場合は、{}で囲む必要がある

囲まないと通常の文字列として扱われる

## React Dev Tools

React Dev ToolsというChrome拡張を使うことを推奨しているっぽい
開発者ウィンドウと何が違うのかは謎
https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi/related?hl=ja
開発者モードを開いて要素、コンソール、ソース…当欄にComponentsというタブが増えている

## State

useStateを使うとReactのレンダリングと変数の連携ができるらしい？

## クロージャ

関数の内部の関数がその1レイヤー上の関数内の変数にアクセスできる仕組みをクロージャという
[Closures - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)

## Javascriptの文法

Javascriptでは、Test()のように関数の後に()をつけるとその場で実行されてしまう
例えば、次のような場合、再描画するたびに実行されてしまう

<Square value={onSquareClick={handleClick(0)} />
これを避けるために、アロー関数で関数をラップする
こうすることで、ボタンがクリックされたときだけ実行させることができる

<Square value={onSquareClick={()=>handleClick(0)} />

## Reactの命名規則っぽいやつ

React では、イベントを表す props には onSomething という名前を使い、それらのイベントを処理するハンドラ関数の定義には handleSomething という名前を使うことが一般的です。

## イミュータビリティについて

イミュータビリティを確保することで、過去の操作履歴などを保存しやすくする

イミュータビリティとは不変性をという意味でデータを変更するのではなく、新しくデータを作って変更するということ

既存のデータは古いデータとして残しておき、変更する場合は、新しいデータを既存データからコピーしたものを変更するようにする

## C#のタプルみたいなやつ

const [a, b, c] = lines[i];

上記のコードは、C#のタプルのように、指定した文字に要素を入れていく機能らしい

Javascriptでは分割代入というらしい

## slice()について

test.slice()は何も引数を指定しない場合、testの配列をシャローコピーする
シャローコピーなので、参照は共通してしまうので注意

## スプレッド構文

…historyのような構文をスプレッド構文という

historyのすべての項目を列挙するときに使う

## 後からプロジェクト名を変更する
### 注意
プロジェクト名は、小文字 + ハイフン(-)で構成する必要があるらしい

### 手順
プロジェクトのフォルダ名の変更
プロジェクトルートにあるpackage.jsonの一番上の"name": "プロジェクト名"を変更
プロジェクトルートにあるpackage-lock.jsonの"name": "プロジェクト名"となっている部分を2箇所変更

