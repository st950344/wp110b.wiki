# BOX MODEL
![margin/padding](https://github.com/st950344/wp110b/raw/master/picture/week1/w3school_border.jpg)  
> *圖片引用自W3School*

# BOTTON
按鈕。
```
<botton>按鈕內容</botton>
```
![button](https://github.com/st950344/wp110b/raw/master/picture/week6/1_button.jpg)

# OUTLINE
border外的線。  

![outline](https://github.com/st950344/wp110b/raw/master/picture/week6/2_outline.jpg)
# TEXT
## Alignment
對列方式。
```
選擇器{ text-align: 值; }
```
+ center 置中
+ left 靠左
+ right 靠右  

![alignment](https://github.com/st950344/wp110b/raw/master/picture/week6/3_alignment.jpg)
> 可利用div將全部物件包起來，再利用此來全置中。
## Decoration
```
選擇器{ text-decoration: 值; }
```
+ overline 上標線
+ line-through 刪除線
+ underline 底線
+ none 無線  

![decoration](https://github.com/st950344/wp110b/raw/master/picture/week6/4_decoration.jpg)
## Transformation
大小寫轉換。
```
選擇器{ text-transform: 值; }
```
+ uppercase 全部大寫
+ lowercase 全部小寫
+ capitalize 全部單字的首位字母大寫
## Spacing
字寬。  

![spacing](https://github.com/st950344/wp110b/raw/master/picture/week6/5_spacing.jpg)
```
選擇器{ text-indent: 數值px; }
```
字串與字串之間的寬度。
```
選擇器{ letter-spacing: 數值px; }
```
字元和字元之間的寬度。
```
選擇器{ line-height: 數值px; }
```
字高。兩句子之間的上下間隔。
## Shadow
陰影。
```
選擇器{ text-shadow: 右 下 顏色; }
```

# FONT
字體。  
> 若要使用外部字體，需引入link。
## Family
字型。
```
選擇器{ font-family: 字體; }
```
> 可設一整組，可作為替換。
## Style
樣式。
```
選擇器{ font-style: 值; }
```
+ normal 正常
+ italic 斜體
+ bold 粗體
## Size
字體大小。
```
選擇器{ font-size: 值; }
```
+ px 
+ em m字母的幾倍大小
+ % 比預設大小大多少%
## Shorthand
```
選擇器{ font: 樣式; }
```

# ICON
```
<html>
<head>
<script src="網址" crossorigin="憑證設定"></script>
</head>
<body>
<i class="對應名稱"></i>
</body>
</html>
```
> fontawesone為常用網站。

> 用第四版較優，第五版有授權問題。

# LINK
```
a:link{ 沒被點擊; }
a:visit{ 被點擊後; }
a:hover{ 滑鼠放在上方; }
a:link{ 正被選著; }
```

# LIST
![list](https://github.com/st950344/wp110b/raw/master/picture/week6/6_list.jpg)
```
ul{ list-style-type: 值: }
```
+ circle 圓形
+ square 方形
```
ol{ list-style-type: 值: }
```
+ upper-roman 羅馬數字
+ lower-alpha 英文小寫

# TABLE
```
table,th,td{ 樣式; }
```
![table](https://github.com/st950344/wp110b/raw/master/picture/week6/7_table.jpg)
> 常與border配合。
## Responsive
使表格能跟頁面一起伸縮。
```
<div style="overflow-x:auto;">
<table>
...
</table>
</div>
```

# DISPLAY
```
選擇器{ display: 值; }
```
+ none 不顯示
+ block 區塊顯示，會換行。
+ inline 不會換行。

# MAXWIDTH
最大寬度。
```
選擇器{ max-width: 數值px; }
```
||width|max-width|
|:-:|:-:|:-:|
|簡介|絕對寬度|最大寬度|
|是否會超出頁面|Y|N|

# POSITION
定位方式。
```
選擇器{ position: 值; }
```
+ static 默認值
+ relative 相對位置
+ absolute 絕對定位，會被拉動
+ fixed 固定於頁面某處不再更動，無論怎麼滑動頁面皆不動  

![position](https://github.com/st950344/wp110b/raw/master/picture/week6/position.png)
> 引用至 https://www.csssolid.com/css-position.html

# INDEX
圖層。
```
選擇器{ z-index: 數值; }
```
> 數字越大越前面。

# OVERFLOW
字超過頁面的處理方式。
```
選擇器{ overflow: 值; }
```
![overflow](https://github.com/st950344/wp110b/raw/master/picture/week6/8_overflow.jpg)
+ visible 仍可見
+ hidden 刪去
+ scroll 卷軸
+ auto 不希望永遠都有卷軸時使用