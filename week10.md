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
`${字串}`
```
![console2](https://github.com/st950344/wp110b/raw/master/picture/week10/3_console2.jpg) 
> 可添加變數

> 可換行

> 可遷入運算式、函數等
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
### 特例
![compare](https://github.com/st950344/wp110b/raw/master/picture/week10/9_compare.jpg)
> 由於雙精度浮點數的關係，所以不能隨意使用等號。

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
### slice
取出從起點到終點的字串。
```
字串.slice(起點,終點)
```
![slice](https://github.com/st950344/wp110b/raw/master/picture/week10/4_slice.jpg)
> 可為負，即可倒數。
### substring
取出從起點到終點的字串。
```
字串.substring(起點,終點)
```
![substring](https://github.com/st950344/wp110b/raw/master/picture/week10/5_substring.jpg)
> 不可為負。
### substr
取出從起點開始算長度為所設值的字串。
```
字串.substr(起點,長度)
```
![substr](https://github.com/st950344/wp110b/raw/master/picture/week10/6_substr.jpg)
### replace
將原字串取代為新字串。
```
字串.replace("原字串","新字串")
```
### concat
連接兩字串。
```
字串1.concat("連接方式",字串2)
```
```
字串1 + 字串2+ 字串2
```
### trim
去除頭尾空白。
```
字串.trim()()
```
### padstart
在左邊補滿特定字元。
```
字串.padStart(補滿到此長度,"字元")
```
![padstart](https://github.com/st950344/wp110b/raw/master/picture/week10/7_padstart.jpg)
### charat
取得第n個的字母。
```
字串.charAt(n)
```
> 取出字元。
### charcodeat
取得第n個的字母的代碼。
```
字串.charCodeAt(n)
```
> 取出數字。
### split
利用將字串轉為陣列。
```
字串.split("分割的符號")
```
![split](https://github.com/st950344/wp110b/raw/master/picture/week10/8_split.jpg)
### indexof
尋找字串，並印出其第一個字元所在的位置 (數字) 。
```
字串.indexOf("欲尋找字串",從第幾位開始找)
```
> 無法做正規表達式的搜尋。
```
字串.search("欲尋找字串")
```
> 無法指定位置搜尋。

# NUMBERS
### 數字判斷
判斷是否為數字。
```
isNaN(需判斷的變數)
```
+ NaN 錯誤，非數字
### Infinity
正負無窮大。  
大於2的1000次方 或 小於負2的1000次方。
### hex
十六進位寫法。
```
0x數值
```
> ```0xFF``` 即為255。
### tostring
進位轉換。
```
字串.toString(進位值)
```
### exponent
次方。
```
數字e次方數
```
> 次方數可為負
### toexponential
轉為科學記號的樣式。
```
字串.toExponential(小數點後位數)
```
> 輸出：```_.小數點後位數e+0```
### precision
**js內僅有浮點數沒有整數。**  
使用64位元雙精度浮點數。相當於```double```。
### tofixed
將浮點數的位數固定。
```
字串.toFixed(小數點後位數)
```
> 不滿則補0。
### toprecision
將浮點數的位數固定。
```
字串.toPrecision(小數點後位數)
```
> 就算不滿也不補0。
### valueof
取得值。
```
字串.valueOf()
```
```
(計算式).valueOf()
```
### number
轉為數字。
```
Number(值)
```
+ ```Number(true)``` 1
+ ```Number(false)``` 0
+ ```Number(new Date("1970-01-01"))``` 0，西元起始日
+ ```Number(new Date("1970-01-02"))``` 86400000 (毫秒)
### parseint
將字串轉為數字。
```
parseInt(字串)
```
> 實際上仍為浮點數儲存。
### parsefloat
將字串轉為浮點數。
```
parseFloat(字串)
```

# ARRAY
陣列。  
內容可更動，但名稱不可變。
```
const 陣列名稱 = { "內容1","內容2",... }
```
```
const 陣列名稱 = []
陣列名稱[0] = "內容1"
陣列名稱[1] = "內容2"
...
```
```
const 陣列名稱 = new Array("內容1","內容2",...)
```
## Sort
排序。
```
陣列.sort()
```
> 順序：數字->字母 *(比較第一個字母大小做排序)*
## Keys
陣列索引值。
```
陣列.keys()
```
### 印出索引值
```
Array.from(陣列.keys())
```
## Value
陣列(內容)值。

# TYPEOF
回傳型態。  
```
typeod 需判斷變數
```
> 基本型態：number、string、brigint(大整數)、boolean、function

> 陣列：object

> 正規表達式：object

# MATH
### euler
尤拉數。2.71828...。
```
Math.E
```
### pi
圓周率。
```
Math.PI
```
### sqrt
平方根。
```
Math.SQRT數值
```
> ```Math.SQRT1_2``` 1/2的平方根
```
Math.sqrt(數值)
```
### round
四捨五入。
```
Math.round(數值)
```
### ceil
天花板函數。
```
Math.ceil(數值)
```
### floor
地板函數。
```
Math.floor(數值)
```
### pow
次方。
```
Math.pow(數值,次方數)
```
### abs
絕對值。
```
Math.abs(數值,次方數)
```
### random
產生亂數。
```
Math.random();
```
> 介於0~1之間。

# NOTE
### 物件欄位名稱
```
Objects.keys(陣列)
```