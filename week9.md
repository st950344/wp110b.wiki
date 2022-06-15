# OBJECT
物件。可視為字典。
### 單層物件
```
var 物件名稱={ 變數1:內容物1,變數2:內容物2,... }
```
> ```var dict={ name:"gavin", age:21 };```
### 多層物件
```
var 物件名稱={ 物件1={ 變數1:內容物1,變數2:內容物2,... },物件2={ 變數1:內容物1,變數2:內容物2,... },... }
```
> ```var dict={ p1={ name:"gavin", age:21 },p2={ name:"ivy", age:30 } ,p3={ name:"john", age:18 } };```

特例
```
d.man={ name }

```
> 可各自拆分出來

> 須記得：字串```" "```、字元```' '```。
## Output
取得內容物。
```
物件名稱.變數名
```
```
物件名稱["變數名"]
```
> ```dict.name``` ```dict["name"]``` gavin

> ```dict.p2.name``` ```dict.p2["name"]``` ivy

> ```dict.p3.height``` undefined

# NOTE
在終端機入```deno```即可以互動式輸入物件。  
![deno](https://github.com/st950344/wp110b/raw/master/picture/week9/1_deno.jpg)  
![deno2](https://github.com/st950344/wp110b/raw/master/picture/week9/2_deno2.jpg) 

# 練習網站
 [ccc110](https://gitlab.com/ccc110/wp)