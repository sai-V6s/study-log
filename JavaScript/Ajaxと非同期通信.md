Ajaxと非同期通信について

Ajaxとは  
Webアプリの開発技術の一つ。  
Webページを更新することなく動的に必要な部分の更新を行うことができる。  
具体的な利用例としてはGooglemapがもっともよい例。  
GooglemapはWebページを更新しなくても、地図を拡大、縮小するだけで地図情報が更新される。  
[他の利用例]  
フォームの検証：メアドを入力する際に、@がない場合適切なメアドではないと弾いてくれる。  
リアルタイム検索：検索ボックスに値を入力すると、検索ボタンを押下せずに該当する候補を羅列してくれる。  
[特徴]  
非同期通信：Webページ全体をリロードせず必要なデータだけをサーバーから取得  
JS:クライアント側ではJSを使用してデータ交換の際はJSONなどのフォーマットが使われる  
DOM操作：JSを使用してDOMを動的に更新してページを即座に反映させる。  
(DOMとは、HTMLやXMLで書かれたWebページをJSなどのプログラム側で操作すること)  
[動作内容]  
リクエストの作成: JavaScriptを使用してXMLHttpRequestオブジェクトを作成し、サーバーに送信するデータを設定します。  
サーバーとの通信: XMLHttpRequestオブジェクトを通じてサーバーにデータを送信し、サーバーからの応答を待ちます。  
レスポンスの処理: サーバーからの応答を受け取った後、JavaScriptを使用してWebページの特定の部分を更新します。  
(XMLHttpRequestとはウェブブラウザがサーバーと非同期通信を行うためのAPIで、ウェブページ全体を再読み込みすることなく、クライアントとサーバー間でのデータの送受信等が可能になる。  
Ajaxが非同期通信を行えるのはこのAPIを使用しているからである。)  

【Ajaxの導入】  
Ajaxの導入方法は主に「XMLHttpRequest」「fetch API」の2つ  
「fetch API」は最新でPromiseベースのAPIであり、async/awaitと組み合わせて使用することでよりシンプルに記述できる。  

(fetchとAjaxの役割と違い)  
fetch	非同期HTTP通信によってリクエストを送る  
Ajax	非同期通信によってページ全体を再読み込みせずにデータを取得・送信する手法  
DOM操作	HTMLの要素や表示内容を変更する処理    
※Ajaxは非同期通信を利用した仕組み全体を指し、  
その通信を実際に行う手段としてfetchなどがある。  
Ajaxの方が概念的でfetchの方が手段的  

【同期通信と非同期通信】  
同期通信：リクエスト送信後、サーバーからのレスポンスを受け取りが完了するまで次の処理を開始しない  
非同期通信：処理の完了を待たずに次の処理を進める  
処理の読み込みが終わらないとユーザーに遷移後の画面が返却されない同期処理はストレスを与える場合がある。  
例えば下記コードの例では、  
コンソールには"処理開始"→"処理終了"→"非同期処理完了"の順で出力される。  
非同期通信は後続の処理を待たせないので、先に処理終了が実行される。

```
console.log("処理開始");

// setTimeout()を使った非同期処理（2秒後に実行）
setTimeout(() => {
  console.log("非同期処理完了");
}, 2000);

console.log("処理終了");
```

【Promiseについて】--------------------------------------  
Promiseは非同期通信を行う上で重要となるオブジェクト  
「約束」を意味しており。非同期通信が終えた際にその結果を通知する仕組み。  
Promiseの状態基本的に一方通行で保留から次の状態に移行した後保留に戻ることはない。  
・Pending(保留中)  
・Fulfilled(成功)  
・Rejected(失敗)  

【Promiseの流れ】  
非同期通信を行うとPromiseiオブジェクトが作成される(この時はまだPending)  
処理が成功または失敗すると状態も変化する。  
成功した場合then()メソッドが呼ばれ成功時の処理が実行される。  
失敗するとcatch()メソッドが呼び出される。  

【Promiseの連結】  
Promiseは複数の非同期処理を連結（チェーン）して実行することできる  
thenを繰り返しつなげていくことで次々処理できる  
下では上のthenが実行されたら、その結果を受け取って  
次のthen、またその次と結果を保持したまま次々に実行できる。  
```
doubleAfter1Second(5)
  .then((result) => {
    console.log("最初の結果:", result); // 10
    return doubleAfter1Second(result); // 次のPromiseを返す
  })
  .then((result) => {
    console.log("2回目の結果:", result); // 20
    return doubleAfter1Second(result); // さらに次のPromiseを返す
  })
  .then((result) => {
    console.log("3回目の結果:", result); // 40
  })
```  

【その他Promiseのメソッド】  
・Promise.allは複数のPromiseを並行して処理して、  
全てのPromiseが解決されたときに後続の処理を実行させるためのメソッド  
・Promise.raceは複数のPromiseのうち最初に解決されたPromiseだけを取得するためのメソッド


【async/await】-----------------------------------------  
async/awaitとはJavaScriptにおける非同期処理をシンプルに書くための構文  
・async：関数の前に記述することで、その関数が非同期関数であると宣言できる  
・await：asyncで宣言された関数の中でのみ使用できる。Promiseが解決されるまで関数の実行を一時停止する。  

【async関数の宣言】  
通常の関数と同じく宣言方法はいくつかある。  
・通常の宣言  
`async function myAsyncFunction() {非同期処理}`  
・アロー関数での宣言  
`const myAsyncArrowFunction = async () => {非同期処理};`  
・メソッドの宣言で使用する場合  
```
const obj = {
  async myAsyncMethod() {
    非同期処理
  }
};
```    

【async/awaitにおけるエラー操作】  
エラーが起きた場合の処理などを記述する場合、  
try-catch構文を使用する。  
tryはうまくいった場合、catchはエラーが発生した場合の処理を記述  
asyncもPromise(.all)のように複数の非同期処理を実行することができる。
下記のようにawaitを並べることで一つずつ処理していく。    
```
  // 1秒待つ
  await new Promise(resolve => setTimeout(resolve, 1000));
  console.log("1秒経過");

  // さらに2秒待つ
  await new Promise(resolve => setTimeout(resolve, 2000));
  console.log("さらに2秒経過");
  ```