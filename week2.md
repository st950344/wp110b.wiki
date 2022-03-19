# LAYOUT
```
<body>
<header>
    標題
</header>
<nav>
    <a href="網頁">文字</a>
</nav>
<section>
    大綱
</section>
<article>
    內文
</article>
<aside>
    內文補充
</aside>
<footer>
    頁尾
</footer>
<details>
    <summary>標題</summary>
    細節補充
</details>
</body>
```
![layout](https://github.com/st950344/wp110b/raw/master/picture/week2/1_layout.jpg)

## Composition
![layout-2](https://github.com/st950344/wp110b/raw/master/picture/week2/w3school_layout.gif)
> 引用自W3School
### header
本文的標題。
### nav
菜單區，主要放置導航連結(錨點)。
### section
大綱、章節。  
文檔中的節，一般是具有標題的。
### article
內文區。本文的內容。
### aside
與本文無關的補充。  
主要的表現方式為側邊欄或標註框。
### footer
頁尾。  
常用來顯示作者、版權、聯絡方式等資訊。
### details
一個可展開的補充區。
### summary
details未展開時所顯示的標題名稱。
## Div vs Section vs Article
|名稱|div|section|article|
|:-:|:-:|:-:|:-:|
|語義|無|具有主題性|完整結構、獨立文本|
|用途|樣式化|大綱|文章|

# RESPONSIVE
頁面在不同裝置時顯示不同的版面。
## Viewport
```
<meta name="viewport" content="width=device-width,initial-scale=1.0">
```

# COMPUTERCODE
顯示程式碼。
```
<code>
    程式碼
</code>
```
![computercode](https://github.com/st950344/wp110b/raw/master/picture/week2/2_computercode.jpg)
> 可搭配```<pre></pre>```進行換行

# ENTITIES & SYMBOLS
特殊字元、符號、表情。
```
&代號;
&#符號的Unicode碼;
&#x符號的Unicode碼(16進位);
```
## 空白
```
&nbsp;
&#160;
```
## 大小於
```
&gt;
&#62;

&lt;
&#60;
```
## And
```
&amp;
&#38;
```
## 字串符號
```
&quot;
&#34;
```
## 字元符號
```
&apos;
&#39;
```
## 版權符號
```
&copy;
&#169;
```
## 歐元
```
&euro;
&#8364;
&#x20AC;
```
## For all
```
&forall;
&#8704;
```
## 空集合
```
&empty;
&#8709;
```
## Alpha
```
&Alpha;
&#913;
```
## Beta
```
&Beta;
&#914;
```
![entities](https://github.com/st950344/wp110b/raw/master/picture/week2/3_entities.jpg)

# FORMS
```
<form action="回傳輸入資訊的網頁(.php)">
    <label for="此label的id名稱">顯示文字</label>
    <input type="格式">
</form>
```
## 格式
### 文字方塊
```
<input type="text" id="對應label for" name="主題">
```
![form-text](https://github.com/st950344/wp110b/raw/master/picture/week2/4_form-text.jpg)
### 選項_圓點
常用於單選。
```
<input type="radio" id="對應label for" name="主題" value="對應顯示的的文字">
```
![form-radio](https://github.com/st950344/wp110b/raw/master/picture/week2/5_form-radio.jpg)
> name相同只能單選。
### 選項_勾選
常用於多選。
```
<input type="checkbox" id="對應label for" name="主題" value="對應顯示的的文字">
```
![form-checkbox](https://github.com/st950344/wp110b/raw/master/picture/week2/6_form-checkbox.jpg)
> name不同能多選。
### 提交按鈕
```
<input type="submit" value="方塊顯示名稱">
```
![form-submit](https://github.com/st950344/wp110b/raw/master/picture/week2/7_form-submit.jpg)
### 按鈕
```
<input type="button" value="方塊顯示名稱" onclink="要執行的function名稱">
```
> 通常與JavaScript一起用

