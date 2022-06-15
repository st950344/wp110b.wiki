# ES6
+ [入門](https://es6.ruanyifeng.com/#docs/class)  
+ [Babel](https://babeljs.io/)  新語法轉換成舊語法的工具。
+ js為以原型為基礎(prototype-based)的物件導向。  
+ ```let```為新語法，優於```var```。
## 解構性賦值
按照一定模式，从數組和對象中提取值，對變量進行賦值。
```
let [a,b,c] = [1,2,3]

/* 與 let a = 1; let b = 2; let c = 3; 相等*/
``` 

# CLASS
類別。  
用來決定物件如何使用，儲存算式的地方。
```
function Point(x, y) {
  this.x = x;
  this.y = y;
}
```
> 基礎類別

> 建構函式  
## Compare
||Object|Class|
|:-:|:-:|:-:|
|名稱|物件|類別|
|型態|動態，隨時會改變|靜態，屬於一個概念|
|意義|執行的物件|定義物件的屬性、使用的方法|
|比喻|廚師|食譜|