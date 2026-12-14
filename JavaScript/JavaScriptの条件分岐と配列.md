条件分岐(制御構文)  

【if文】  
if (条件) {処理}  
```
let age = 18;
if (age >= 18) {
    console.log("You are an adult."); // ageが18以上なら、このコードが実行されます。
} else {
    console.log("You are a minor."); // ageが18未満なら、このコードが実行されます。
}
```

【switch文】  
switch (変数) {条件1:処理 条件2:処理 default:処理}

```  
let color = "red";
switch (color) {
    case "red":
        console.log("Color is red."); // colorが"red"なら、このコードが実行されます。
        break;
    case "blue":
        console.log("Color is blue."); // colorが"blue"なら、このコードが実行されます。
        break;
    default:
        console.log("Color is not red or blue."); // どの条件にも当てはまらない場合、このコードが実行されます。
        break;
}
```

【for文】    
for (条件) {処理}  
```  
for (let i = 0; i < 5; i++) {
    console.log(i); // 0から4までの数値を順に出力します。
}
```

【while文】  
while (条件) {処理}  
```
let count = 0;
while (count < 5) {
    console.log(count); // 0から4までの数値を順に出力します。
    count++; // countを1ずつ増やします。
}
```  

配列：服須のデータを一つにまとめて管理する仕組み  

【宣言方法】  
1.配列の変数と要素を一つ一つ背減して格納する  
2.変数を一つ宣言して、格納する際に配列であると明記して格納する  
3.配列の枠だけ宣言して、要素を一つずつ追加していく
```
// 配列を宣言する方法1
const array1 = [1, 2, 3, 4, 5];
// 配列を宣言する方法2
const array2 = new Array(1, 2, 3, 4, 5);
// 配列を宣言する方法3
const array3 = [];
array3.push(1);
array3.push(2);
array3.push(3);
array3.push(4);
array3.push(5);
```  

