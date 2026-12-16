JavaScriptとは


【JavaScriptとは】  
Webページに動的な機能を提供するためのプログラミング言語のこと。  
画面に動きを持たせたり、データを非同期で取得したりできる。  
ユーザーの操作などに反応してい何かを表示したり隠したりできる。  

【JavaScriptをWebページに組み込む方法】  
下記の3つが代表的  
1.HTMLファイル内に記述する  
小規模なスクリプトを記述する際に適している。  

2.外部ファイルとして読み込む  
JavaScriptのスクリプトを外部ファイルで管理してそれを読み込み使用する。  

3.インラインスクリプトとして記述する  
1.と一部重複するが、HTML内にJavaScriptを記述して、特定のユーザーの操作に反応した際に実行させる方法のこと。  

【JavaScript基本文法】  
基本的なプログラミング言語と同じ  

【変数宣言】  
var/let/constを使用する  
var:古い記述方法で現在はあまり使用されていないため割愛  
let:再代入ができる変数宣言  
const:再代入ができない値を宣言する際に使用。定数などに使用する。  

【データ型】  
基本的なものは他言語と同じ  
Number:整数や少数を扱う数値の型  
String:テキストデータを扱う  
Boolean:真偽値を扱う型  
Object:複数のデータをまとめて扱うためのもの  
例)  
`person = { name: "Alice", age: 25 }; // オブジェクト`  
Array:配列を扱う  
Undefined:値が設定されていないというこを示す  
例)  
`notDefined; // 未定義`  
Null:意図的にからであることを示す。  
例)  
`emptyValue = null; // Null`  

【演算子】  
[算術]  
```
console.log(a + b); // 足し算: 7
console.log(a - b); // 引き算: 3
console.log(a * b); // 掛け算: 10
console.log(a / b); // 割り算: 2.5
console.log(a % b); // 剰余: 1（割った後の余り）
console.log(a ** b); // 累乗: 25（5の2乗）  
```
[比較]  
```  
console.log(x == y); // 等しいか: false
console.log(x === y); // 厳密に等しいか: false
console.log(x != y); // 等しくないか: true
console.log(x !== y); // 厳密に等しくないか: true
console.log(x < y); // より小さいか: true
console.log(x > y); // より大きいか: false
console.log(x <= y); // 以下か: true
console.log(x >= y); // 以上か: false  
```  
[論理]  
```  
console.log(isTrue && isFalse); // AND: 両方がtrueの場合のみtrue。結果はfalse
console.log(isTrue || isFalse); // OR: どちらかがtrueならtrue。結果はtrue
console.log(!isTrue); // NOT: trueをfalseに、falseをtrueに反転。結果はfalse  
```  

【JavaScriptにおけるデバック】  

→ブラウザの開発者ツールの使用  
・console.log()による値の確認  
・Sources/Debuggerパネル：コードの実行を一時停止し、変数の状態を確認できる  
ブレークポイントを設定して、一つ一つ処理を実行して流れを見ることができる。  
・エラーコンソール：JavaScriptエラーの内容と発生箇所を確認できる  