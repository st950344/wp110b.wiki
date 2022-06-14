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

![syntax](https://github.com/st950344/wp110b/raw/master/picture/week4/2_syntax.jpg)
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
可省略書寫。
```
選擇器{ background: 樣式; }
```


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
## Width
邊線寬度。
```
選擇器{ border-width: 數值px; }
```
+ thick 厚的寬度
## Color
```
選擇器{ border-color: 顏色或色碼; }
```
## Sides
每個方向的邊線可各自設定。
```
選擇器{ border-方向-style:值; }
```
## Shorthand
可省略書寫。
```
選擇器{ border: 樣式; }
```

# MARGINS
外部到邊框的距離。
```
選擇器{
margin:數值px;
margin:上 右 下 左;
margin:上下 左右;
}
```
> 會搭配```<div></div>```使用。

![margins](https://github.com/st950344/wp110b/raw/master/picture/week4/6_margins.jpg)
## Collapse
```
選擇器{ border-collapse:值; }
```
+ collapse 用同一個邊框(長度不會疊加)
+ separate 默认值。邊框各自獨立

# PADDING
內部到邊框的距離。
```
選擇器{ 
padding:數值px;
padding:上 左 下 右;
padding:上左 下右;
}
```
> 會搭配```<div></div>```使用。

![padding](https://github.com/st950344/wp110b/raw/master/picture/week4/7_padding.jpg)

# BOX MODEL
![margin/padding](https://github.com/st950344/wp110b/raw/master/picture/week1/w3school_border.jpg)  
> *圖片引用自W3School*