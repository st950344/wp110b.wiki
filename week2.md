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
![entities](https://github.com/st950344/wp110b/raw/master/picture/week2/3_entities.jpg)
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

# FORMS
```
<form action="回傳輸入資訊的網頁(.php)" method="表單發送方式">
    <label for="此label的id名稱">顯示文字</label>
    <input type="格式">
</form>
```
## Input type
### text
文字方塊。
```
<input type="text" id="對應label for" name="主題" maxlength="最大輸入數" size="顯示寬度">
```
![form-text](https://github.com/st950344/wp110b/raw/master/picture/week2/4_form-text.jpg)
### password
密碼，以圓點來隱藏輸入內容。
```
<input type="password" id="對應label for" name="主題">
```
![password](https://github.com/st950344/wp110b/raw/master/picture/week2/16_password.jpg)
### radio
選項(圓點)，常用於單選。
```
<input type="radio" id="對應label for" name="主題" value="傳出值">
```
![form-radio](https://github.com/st950344/wp110b/raw/master/picture/week2/5_form-radio.jpg)
> name相同只能單選。
### checkbox
選項(勾選)，常用於多選。
```
<input type="checkbox" id="對應label for" name="主題" value="傳出值">
```
![form-checkbox](https://github.com/st950344/wp110b/raw/master/picture/week2/6_form-checkbox.jpg)
> name不同能多選。
### submit
+ 提交按鈕
```
<input type="submit" value="傳出值(按鈕顯示名稱)">
```
![form-submit](https://github.com/st950344/wp110b/raw/master/picture/week2/7_form-submit.jpg)
+ 改變提交圖片
```
<input type="image" src="圖片地址" alt="錯誤時顯示文字" width="?" height="?">
```
![submit-image](https://github.com/st950344/wp110b/raw/master/picture/week2/23_img.jpg)

### reset
回到原來input中設定的value。
```
<input type="reset" value="傳出值(按鈕顯示名稱)">
```
![reset](https://github.com/st950344/wp110b/raw/master/picture/week2/17_reset.jpg)
### range
(數字)拉條。
```
<input type="range" id="名稱" name="名稱" value="預設值">
```
![range](https://github.com/st950344/wp110b/raw/master/picture/week2/14_range.jpg)
### number
(數字)上下鍵。
```
<input type="number" id="名稱" name="名稱" min="最小值" max="最大值" step="增減一次的數值" value="預設值">
```
![number](https://github.com/st950344/wp110b/raw/master/picture/week2/15_number.jpg)
### color
顏色選擇方塊。
```
<input type="color" id="名稱" name="主題" value="預設值">
```
![color](https://github.com/st950344/wp110b/raw/master/picture/week2/18_color.jpg)
> RGB、HSL、16進位皆可以設定。
### date
+ 一般選擇日期
```
<input type="date" id="對應label for" name="主題">
```
+ 預設最小/大值
```
<input type="date" id="對應label for" name="主題" min="年-月-日">
<input type="date" id="對應label for" name="主題" max="年-月-日">
```
+ 輸入日期和時間
```
<input type="datetime-local" id="對應label for" name="主題">
```
![date](https://github.com/st950344/wp110b/raw/master/picture/week2/19_date.jpg)
### email
輸入區僅能輸入郵件地址。
```
<input type="email" id="對應label for" name="主題">
```
![email](https://github.com/st950344/wp110b/raw/master/picture/week2/20_email.jpg)
### tel
輸入區僅能輸入電話。不可輸入文字。
```
<input type="tel" id="對應label for" name="主題" placeholder="(顯示)預設值" pattern="(格式設定)[數字範圍]{數字個數}">
```
![telephone](https://github.com/st950344/wp110b/raw/master/picture/week2/22_tel.jpg)
> 若數字個數有多種可能，則用逗號隔開。```pattern="[0-9]{2,3}-[0-9]{4}-[0-9]{2,4}"```
### url
輸入區僅能輸入網址。
```
<input type="email" id="對應label for" name="主題">
```
### file
出現選擇檔案的按鈕。
```
<input type="file" id="對應label for" name="主題">
```
![file](https://github.com/st950344/wp110b/raw/master/picture/week2/21_file.jpg)
### hidden
隱藏想要回傳給伺服器但不想顯示出來的物件。
```
<input type="file" id="對應label for" name="主題" value="值">
```
## Element
### select
+ 單選
```
<select id="對應label for" name="主題">
    <option value="傳出值">選擇名稱</option>
</select>
```
![select](https://github.com/st950344/wp110b/raw/master/picture/week2/8_select.jpg)
+ 多選
```
<select id="對應label for" name="主題" size="選格數量" multiple>
    <option value="傳出值">選擇名稱</option>
</select>
```
![select-2](https://github.com/st950344/wp110b/raw/master/picture/week2/9_select-2.jpg)
### textarea
大文字框。
```
<textarea name="主題" rows="列" cols="欄">預設文字</textarea>
<textarea name="主題" style="width:?px; height=:?px;">預設文字</textarea>
```
![textarea](https://github.com/st950344/wp110b/raw/master/picture/week2/10_textarea.jpg)
### button
按鈕。
```
<button type="button" onclick="alert('顯示文字')">按鈕顯示名稱</button>
```
![button](https://github.com/st950344/wp110b/raw/master/picture/week2/11_button.jpg)
```
<input type="button" value="傳出值(按鈕顯示名稱)" onclink="點選後執行的function名稱">
```
> 通常與JavaScript一起用
### fieldset
欄位集合。
```
<fieldset>
<legend>標題</legend>
</fieldset>
```
![fieldset](https://github.com/st950344/wp110b/raw/master/picture/week2/12_fieldset.jpg)
### datalist
選擇框可輸入(搜尋)亦可選擇。
```
<form>
<input list="名稱" name="主題">
<datalist id="對應input list的名稱">
    <option value="傳出值(列表顯示名稱)">
</datalist>
</form>
```
![datalist](https://github.com/st950344/wp110b/raw/master/picture/week2/13_datalist.jpg)
### output
輸出，常與JavaScript結合。
```
<改變地點 oninput="function">
<output name="未知數(結果)" for="id名稱(與哪些欄位的id有關)"></output>
```
> for中若有多個id，用空白隔開。
## Attribute
### maxlength
輸入數值最大長度。  (text)
### step
遞增/減數值。  (number)
### max & min
最大最小值。  (deta、number)
###  pattern
正規表達式。  
```
<改變區域 pattern="[限制字元]{字元個數}">
```
常用表示方式
+ ```*``` 任意次數
+ ```+``` 至少一個
+ ```\.``` ```[.]``` 任何字
### placeorder
顯示提示字樣。
### list
和datalist的id搭配，成為可選擇亦可輸入的選單。  
### require
此區域一定要輸入才能送出。
### autofocus
游標初始顯示位置(在哪個輸入區)。
### autocomplete
on/off來控制。  
是否顯示過去曾經輸入過的資訊。  

# VIDEO
嵌入影片。
```
<video width="?" height="?" 播放控制>
<source src="影音網址" type="影音的MIME格式、編碼方式">
</video>
```
![video](https://github.com/st950344/wp110b/raw/master/picture/week2/24_video.jpg)
> 藉由多source來提供瀏覽器無法播放時的替用方案。
## 播放控制
### controls
添加則可給用戶控制播放、進度條、幀數等。
### autoplay
自動播放。
### autoplay muted
自動播放但靜音。

# AUDIO
嵌入音檔。
```
<audio 播放控制>
<source src="音檔網址" type="音檔的MIME格式、編碼方式">
</video>
```
![audio](https://github.com/st950344/wp110b/raw/master/picture/week2/25_audio.jpg)

# PLUG-IN
插件。
```
<object width="?" height="?" date="網址"></object>
```

# YOUTUBE
```
<iframe width="?" height="?" src="網址和播放控制"></iframe>
```
![YouTube](https://github.com/st950344/wp110b/raw/master/picture/week2/26_youtube.jpg)
## 播放控制
由0/1來控制。*0為無，1為有。*
### controls
是否顯示播放器。
### autoplay
自動播放
### autoplay muted
自動播放但靜音。
```
autoplay=1&mute=1
```
### loop
循環播放。

# CANVAS
與JavaScript配合可達成動畫的效果。

# SVG
顯示複雜圖形。  
HTML的向量繪圖元件。