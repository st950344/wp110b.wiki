# INTRODUCTION
```
<html>
<head>
<style>
body {
整體外觀
}
h1 {
標題外觀
}
p {
內文外觀
}
</style>
</head>
```
![introduction](https://github.com/st950344/wp110b/raw/master/picture/week4/1_introduction.jpg)
### style
css的基本設置區域。
> 若重複設置樣式，以最後被設定的為主。

# SYNTAX
語法。
```
標記 { 屬性:值; }
標記,標記 { 屬性:值; }
```
標記種類：```p``` ```h1```等。
```
#id名稱 { 屬性:值; }
```
id：鎖定特定元素，名稱不可重複。
```
.class名稱 { 屬性:值; }
```
class：將不同元素綁定同類別，可重複。
```
標記.class名稱 { 屬性:值; }
```
限定標記且限定類別名稱。
```
* { 屬性:值; }
```
全部元素都套用。  

![syntax](https://github.com/st950344/wp110b/raw/master/picture/week4/2_syntax.jpg)

# LINK
使用外部檔案來美化HTML。
```
<link rel="當前文檔和超連結文檔之間的關係" href="引入css的檔案名稱">
```
> ```rel="stylesheet"```
帶入文檔放在同一層資料夾底下。

# COMMENTS
註解。
```
/* css註解 */
<!-- html註解 -->
```
> 勿用 ```//註解//``` 來表示。

# BACKGROUND
## Color
```
選擇器{ background-color: 顏色或色碼; }
```
## Image
```
選擇器{ background-image: url("檔案名稱"); }
```
> 所選圖片邊緣需切割方正。

![background-image](https://github.com/st950344/wp110b/raw/master/picture/week4/3_background-image.jpg)
## Repeat
限制圖形重複樣式。
```
選擇器{ background-repeat: 值; }
```
+ repeat-x 只重複x軸
+ repeat-y 只重複y軸
+ no-repeat 不重複  

![background-repeat](https://github.com/st950344/wp110b/raw/master/picture/week4/4_background-repeat.jpg)
## Attachment
背景是否跟著頁面移動。
```
選擇器{ background-attachment: 值; }
```
+ fixed 背景不因為滑鼠滾動而改變
+ local 背景跟著滑鼠滾動而改變
## Shorthand
所有樣式可全部統整成一行。

# BORDERS
邊線。
## Style
```
選擇器{ border-style: 值; }
```
+ dotted 點線
+ dashed 短線
+ solid 實線
+ double 雙線
+ groove 浮雕線1
+ ridge 浮雕線2

![border-style](https://github.com/st950344/wp110b/raw/master/picture/week4/5_border-style.jpg)
