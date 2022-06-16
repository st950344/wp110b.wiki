# HASHTAG
當網址列改變時。
```
windows onhashchange = function{ 執行內容 }
```
## 執行內容
### 在網頁上顯示
```
msg.innerHTML
```
+ ```window.document``` 整個網頁。
+ ```window.location.hash``` 網址列所添加在```#```後的內容。
+ ```decodeURL(window.location.hash)``` 網址列所添加在```#```後的內容，且不顯示亂碼。 *-> 解碼*
> 在網址中的 ```#內容``` 可視為書籤、參數。

# 取節點
### id
取得符合id名稱的節點。
```
document.getElementByID('id名稱')
```
### selector
取得符合選擇器名稱的節點。
```
document.querySelector('選擇器');
document.querySelectorAll('選擇器');  /*全選*/
```
> 選擇器可為```.class```、```#id```、```一般的tag```。

# 正規表達式
比對字串樣式用。
```
let 變數 = / 正規表達式 /
``` 
![正規表達式](https://github.com/st950344/wp110b/raw/master/picture/week14/1_regex.jpg)
> 通常與```字串.match(變數)```一起使用。


### 跳開字元
印出無法直接印出的字元用。
```
\
``` 
### 斜線
印出 / 。
```
\/
``` 
### 文字
英文、數字、底線。
```
\w
``` 
> 若為大寫，則表示非英文、數字、底線。
### 重複
重複n次。
```
+
```
> 至少要有一次。
```
*
``` 
> 0次亦可。
### 問號
出現0次或1次都可以。
```
?
```


# NOTE
[必讀](https://gitlab.com/ccc110/wp/-/blob/master/11-app/blog/vanillaBlog.html)
