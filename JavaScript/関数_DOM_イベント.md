関数----------------------------------------------------  

【関数の宣言】  
function 関数名(引数) {処理}  
```
function greet(name) {
    return "Hello, " + name + "!";
}
```  

【関数の呼び出し】  
関数名(引数);
`console.log(greet("Alice")); // "Hello, Alice!" と出力されます。`  

【関数式】  
関数を宣言して置いた変数に代入して定義する方法  
const 変数(関数)名 = funcion(引数) {処理}  
```
const greet = function(name) {
    return "Hello, " + name + "!";
};

console.log(greet("Bob")); // "Hello, Bob!" と出力されます。
```

【アロー関数】  
簡素化した関数の定義方法  
const 関数名 = (引数) => 処理  
```
const greet = (name) => "Hello, " + name + "!";
console.log(greet("Charlie")); // "Hello, Charlie!" と出力されます。
```

【引数と戻り値について】  
引数：関数に渡す値。複数渡す場合はカンマで区切る  
`function multiply(x, y) {}`  
戻り値：関数が処理を終えて返す値↓の場合は25    
```
function square(num) {
    return num * num;
}

console.log(square(5)); // 25 と出力されます。
```  

DOM-------------------------------------------------------

【DOM（Document Object Model）とは】  
DOMとはHTMLと連携してJavaScript側でもHTMLの内容や構造を編集できるようにする機能のこと。  
これによってHTMLの要素を取得して動きを持たせることができる。  
HTMLをオブジェクトと解釈してツリー状の構造を持つ。  

【DOMツリーの構成】  
DOMツリーは下記のような構成になっている  
```
DOMツリーの基本構成

ドキュメントノード：ツリーのルートで、HTML全体を表します
要素ノード：HTMLタグを表し、子ノードを持つことができます
テキストノード：要素ノード内のテキストを表します
属性ノード：HTMLタグの属性（id、classなど）を表します
例)
- Document
  - <!DOCTYPE html>
  - <html>
    - <head>
      - <title>
        - テキストノード "DOMサンプル"
    - <body>
      - <h1 id="header">
        - テキストノード "Hello, World!"
      - <p class="myClass">
        - テキストノード "DOMの文章です"
      - <a href="https://runteq.jp">
        - テキストノード "RUNTEQのページへ"
```  

【DOM操作】  
JavaScriptでHTMLを操作するDOM操作の紹介  

●要素の取得：HTMLの要素をJSで取得する  
・getElementById：IDを指定して要素を取得  
`let header = document.getElementById('header');`
・getElementsByClassName：クラス名を指定して要素を取得  
`let paragraphs = document.getElementsByClassName('myClass');`
・getElementsByTagName：タグ名を指定して要素を取得  
`let links = document.getElementsByTagName('a');`
・querySelector：CSSセレクタを使って要素を取得  
`let header = document.querySelector('#header');`  

●取得後の要素を操作  
・textContent：要素取得後にテキスト変更  
```
let header = document.getElementById('header');
// ヘッダーのテキストを変更
header.textContent = 'Welcome!';
```
・setAttribute：要素取得後に属性を変更  
```
let link = document.querySelector('a');
// リンクをRUNTEQのYouTubeチャンネルに変更
link.setAttribute('href', 'https://www.youtube.com/channel/UCwjx6ZG4pwCvAPSozYEWymA');  
```  
・.style.color：要素のスタイルを変更(カラー)  
```
let header = document.getElementById('header');
// ヘッダーの文字色を青に変更
header.style.color = 'blue';
```

●要素の追加と削除  
・要素を追加してみる  
```  
let newParagraph = document.createElement('p');
newParagraph.textContent = 'これは新しい段落です';
// 新しい段落をbody要素に追加
document.body.appendChild(newParagraph);
```  

・removeで要素を削除  
```
let oldParagraph = document.querySelector('p');
// 既存の段落を削除
oldParagraph.remove();
```  
【DOMで使える技術】  
・ポップアップウィンドウ(モーダルダイアログ)  
・プルダウンメニュー(ドロップダウンメニュー)  
・タブ切り替え 複数のコンテンツをタブ形式で分割して表示  


イベント--------------------------------------------------

【イベントとは】  
ユーザーのある操作(クリックなど)をトリガーに特定のコード(イベントハンドラという)を実行できる仕組み  

【よく使われるイベント】  
click：ユーザーが要素をクリックしたときに発生します。  
mouseover：ユーザーが要素にマウスを乗せたときに発生します。  
mouseout：ユーザーが要素からマウスを離したときに発生します。  
keydown：ユーザーがキーを押したときに発生します。  
load：ページや画像が読み込まれたときに発生します。  
change：フォームの値が変更されたときに発生します。  

【イベントハンドラの設定】  
設定方法はいくつかある。  
●HTMLに直接記述する  
`<button onclick="alert('Button clicked!')">Click me</button>`  
●JavaScriptの関数内に設定する  
```
<script>
  let button = document.getElementById('myButton');
  button.onclick = function() {
    alert('Button clicked!');
  };
</script>
```  
●addEventListenerメソッドで設定  
最も推奨される方法。複数イベントハンドラを設定できる。  
addEventListenerメソッドの第1引数にはイベント名、第2引数にはイベントハンドラとなる準備していた関数を指定  
```
<script>
  // alertを呼び出す関数
  function showAlert() {
    alert('Button clicked!');
  }
  let button = document.getElementById('myButton');
  button.addEventListener('click', showAlert);
</script>
```  

(補足、イベントのトリガーとなる操作例)  
マウスが重なったとき  
`button.addEventListener('mouseover', function() {`  
キーボードが入力された時  
`inputField.addEventListener('keydown', function(event) {`

