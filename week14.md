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

