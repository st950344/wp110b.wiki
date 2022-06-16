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
+ ```window.location.hash``` 網址列所添加在```#```後的內容。
+ ```decodeURL(window.location.hash)``` 網址列所添加在```#```後的內容，且不顯式亂碼。
