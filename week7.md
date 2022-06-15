# SET
## 簡易環境
1. [JavaScript](https://kinmen6.com/root/%E9%99%B3%E9%8D%BE%E8%AA%A0/%E6%9B%B8%E7%B1%8D/JavaScript/%E5%9F%BA%E7%A4%8E/syntax.md)
2. ... -> 更多工具 -> 開發人員工具
## 基礎環境
[Deno](https://deno.land/) + VScode *(以檔案管理員身分開啟)*  
將指令複製貼上到終端機。


# 宣告變數
```
var 變數名稱
```
> 無特定型態，全部類型通用。

# OUTPUT
輸出。
```
console.log("輸出內容",變數)
```
> 相當於C語言中的```printf```。

# IF
```
if(判斷式){ 內容 }
```

# LOOP
```
while(限制式){ 內容 }
```
```
for(起始;限制;遞增減){ 內容 }
```
> ```continue``` 跳過，並繼續執行迴圈。

> ```break``` 跳出迴圈。

# STRING
字串。
```
變數="字串"
```
## Add
不同字串相連。
```
變數1="字串1"
變數2="字串2"
變數1+變數2
```
```
字串名稱1.concat(字串名稱2)
```
## Length
字串長度。
```
字串名稱.length
```
## 子字元
由字串中取出特定字元。
```
字串名稱.charAt(位置)
```
> ```x.charAt(5)``` 從x中取出第五個字元
```
字串名稱.charCodeAt(位置)
```
> ```x.charCodeAt(5)``` 從x中取出第五個字元的unicode碼
## 子字串
由字串中取出特定子字串。
```
字串名稱.substr(起始[,長度])
```
> ```x.substr(3,2)``` x從第三個取出長度為2的字串
```
字串名稱.substring(起始點[,終止點])
```
> ```x.substr(3,9)``` x從第三個取到第九個**之前**的字串
```
字串名稱.slice(起始點)
```
> ```x.slice(3)``` 切出x第三個**之後**的內容
## Trim
消去字串前後空白。
```
字串名稱.trim()
```
## 大小寫轉換
```
字串名稱.toUpperCase()
```
將字串轉為大寫。
```
字串名稱.toLowerCase()
```
將字串轉為小寫。

# ARRAY
```
陣列名稱=[內容1,內容2...]
```
```
陣列名稱[位置個數]=[內容1,內容2...]
```
## Push
將值加入陣列尾端。
```
陣列名稱.push(值)
```
## Add
不同陣列相連。
```
陣列名稱.concat([陣列內容])
```
> ```a.concat([6,7,8])``` 把[6,7,8]添加到a陣列中

> **不改變原陣列a的值**，故常用另一陣列做儲存。
## Join
將陣列轉換為字串。
```
陣列名稱.join('符號')
```
> ```a.join(':')``` 陣列a以```:```連結成字串

> 預設值為```,```
## Pop
彈出陣列最後一個元素。
```
陣列名稱.pop()
```
> **改變原陣列值**
## Reverse
陣列反轉。
```
陣列名稱.reverse()
```
## Output
```
for(i=0;i<陣列.length;i++){
	console.log("陣列名稱[%內容型態]",i,陣列名稱[i]);
}
```
```
for(i in 陣列名稱){
	console.log("陣列名稱[%內容型態]",i,陣列名稱[i]);
}
```
```
for(o of 陣列名稱){
	console.log("o=%內容型態",o);
}
```
> o不斷等於陣列內容1,內容2...
## 二維陣列
```
var 陣列名稱[[內容1-1,內容1-2...],[內容2-1,內容2-2...]]
```

# FUNCTION
### 一般函式
```
function 函式名稱(變數1,變數2...){
	return 回傳值;
}
```
> 函式和變數都不須事先宣告型態。  
### 匿名函式
```
var 變數 = function 函式名稱(變數1,變數2...){
	return 回傳值給變數;
}
```
### 箭頭函式
```
(須帶入的變數名稱)=>函式內容
```
## Transport
+ 一般參數：call by value
+ 物件、陣列：call by address
## Note
![function](https://github.com/st950344/wp110b/raw/master/picture/week7/1_function.jpg)  

![function2](https://github.com/st950344/wp110b/raw/master/picture/week7/2_function2.jpg)  