# SUPER
呼叫上一層的建構函式。
```
super()
```
> 輸入建構函式前，需先呼叫```super```。

# 建構函式
在js中相當於class。因為js為原型物件導向。  
### 特徵
+ 通常無回傳值
+ 內部含```this```

# THIS
物件導向的專屬變數。
### 判別指向
1. 函式呼叫：通常指向window (全域) 物件
2. 建構式：透過```new```建立物件實體，故指向新建立的物件。
3. 指向```.```前的物件

# INSTANCEOF
判斷物件是否為陣列。
```
物件 instanceof ARRAY
```
判斷物件是否為字串。
```
物件 instanceof STRING
```
> ```true``` ```false```

# ERROR
顯示錯誤訊息。
```
if(判別式) throw Error('錯誤訊息')
```
> 相當於偵錯錯誤時的顯示。
### 掩蓋錯誤
```
try{ 程式碼 }
catch(error){ 錯誤時顯示 }
```
> 善用以穩固程式。

# NOTE
1. ```for( let 陣列 of this.變數 )``` 取得陣列內容。
1. ```for( let 陣列 in this.變數 )``` 取得陣列索引值。
1. [科學計算套件](https://colab.research.google.com/?utm_source=scs-index)：使用python

# 參考資料
https://ithelp.ithome.com.tw/articles/10185583