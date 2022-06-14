# INTRODUCTION
css基本簡介。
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
常見語法。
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