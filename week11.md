# OBJECT
## Get
偽裝欄位的函數
## Note
1. ```物件{ 欄位 }```
1. 欄位中加入函數->方法
1. ```this```自稱自己

# DOM
網頁文件物件模型。  
建立網頁時，已經成為一樹狀結構。各自都分割成物件。  
## QuerySelector
取節點(群)。較優。
```
document.querySelector('節點')
```
```
document.querySelectorAll('節點群')
```
## Getelement
### id
取得符合id名稱的節點。
```
document.getElementByID('id名稱')
```
### tagname
取得符合標記名稱的節點**群**。
```
document.getElementsByTagName('標記')
```
> 複數。
### class
取得符合class名稱的節點**群**。
```
document.getElementByClassName('class名稱')
```

# INTERVAL
### set
每幾毫秒更新一次。
```
setInterval(函數,毫秒/次)
```
### clear
停止更新。
```
clearInterval(id)
```

# CANVAS
動畫製作的主要方式。

# 期中報告
### 遊戲
[2D-Phaser](https://phaser.io/)  
[3D-Three](https://threejs.org/)  
### 一般網頁
bookstrap
### 工具