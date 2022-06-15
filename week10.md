# INTRODUCTION
```
<button onclick="document.getElementById('節點').動作 = '值'"> </button>
```
```
<script> 內建函式.動作 </scaipt>
<script> document.getElementById('節點').動作 = '值' </scaipt>
```
### onclick
當按下按鈕時所發生的動作。
### script
專門用來儲存js的區域。
> 無限制區域。

> 利用**函式**來儲存，再代入onclick。

> 利用```<script scr="位址"><script>```來代入儲存在別處的js檔。
### document
整個網頁。
### getElementById()
希望從網頁內取得節點。
> ```getElementById('demo')``` 取得```id="demo"```的節點。
## 顯示文字
```
document.getElementById("節點").innerHTML=值
```
### innerHTML
放入HTML到節點內部。
### 值
+ ``` " " ``` 字串
+ ```Date()``` 現在時間
## 顯示圖片
```
document.getElementById("節點").src='圖片位置'
```
## css更動
```
document.getElementById("節點").style.css樣式='值'
```
+ ```background-color='顏色'``` 改變背景顏色
+ ```display='值'``` 顯示設定 (none/block)

# OUTPUT
計算算式並輸出、印出文字。
### innerHTML
印在網頁上。
```
document.getElementById("節點").innerHTML=值
```
### write
計算算式。 
```
document.write(計算式);
```
> **不建議使用**
### alert
彈出式警告式窗。
```
windows.alert(值);
```
![alert](https://github.com/st950344/wp110b/raw/master/picture/week10/1_alert.jpg)  
### console
出現在console視窗。用於VScode。
```
console.log(值)
```
![console](https://github.com/st950344/wp110b/raw/master/picture/week10/2_console.jpg) 

# VARIABLE
變數宣告。
```
var 變數;
```
下方宣告亦可以使用。
```
let 變數;
```
宣告開始後才可使用。
```
const 變數;
```
唯讀變數，不可更改。
```
變數;
```
全域變數。
> 以逗號分隔多變數。

> 最後一個分號可省略。

# COMMENTS
```
// 整行註解
/* 整段註解 */
```

# EVENT
```
<元件 活動="jscode"></元件>
```
> ```<button onclick=""> </button>```

+ onclick 當滑鼠按下時
+ onmouseover 當滑鼠移到元件上時
+ onmouseover 當滑鼠離開元件時
+ onkeydown 當按下鍵盤時
+ onload 當網頁載入完畢時

# STRING
可用``` " " ``` 亦可用``` ' ' ```。
## 特殊
字串模板。
```
`字串`
```
![console2](https://github.com/st950344/wp110b/raw/master/picture/week10/3_console2.jpg) 
## Compare
判斷字串是否相等。
```
==
```
可成立條件：型態不相等，但值相等。
```
===
```
可成立條件：型態相等，且值亦相等。

# SYMBOL
### 單雙引號
```
\"
\'
```
印出 ```"``` 與 ```'``` 。
### 空白
```
\b
```
### 換行
```
\n
```
### 跳格
```
\t
```
水平跳格。
```
\v
```
垂直跳格。
### 回到行首
```
\r
```

# FUNCTION
## Slice
取出從起點到終點的字串。
```
字串.slice(起點,終點)
```
![slice](https://github.com/st950344/wp110b/raw/master/picture/week10/4_slice.jpg)
> 可為負，即可倒數。
## Substring
取出從起點到終點的字串。
```
字串.substring(起點,終點)
```
![substring](https://github.com/st950344/wp110b/raw/master/picture/week10/5_substring.jpg)
> 不可為負。
## Substr
取出從起點開始算長度為所設值的字串。
```
字串.substr(起點,長度)
```
![substr](https://github.com/st950344/wp110b/raw/master/picture/week10/6_substr.jpg)
## Replace
將原字串取代為新字串。
```
字串.replace("原字串","新字串")
```
## Concat
連接兩字串。
```
字串1.concat("連接方式",字串2)
```
```
字串1 + 字串2+ 字串2
```
## Trim
去除頭尾空白。
```
字串.trim()()
```
## Padstart
在左邊補滿特定字元。
```
字串.padStart(補滿到此長度,"字元")
```
![padstart](https://github.com/st950344/wp110b/raw/master/picture/week10/7_padstart.jpg)
## Charat
取得第n個的字母。
```
字串.charAt(n)
```
> 取出字元。
## Charcodeat
取得第n個的字母的代碼。
```
字串.charCodeAt(n)
```
> 取出數字。
## Split
利用將字串轉為陣列。
```
字串.split("分割的符號")
```
![split](https://github.com/st950344/wp110b/raw/master/picture/week10/8_split.jpg)

