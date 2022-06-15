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

# 冒號
為一個取物件函數。  
用來設定印出樣式、計算等。
```
var 物件名稱{
物件內容物
函數名稱:function(){ ...this.物件內變數... }
}
```
![print](https://github.com/st950344/wp110b/raw/master/picture/week9/3_print.jpg)
> 通常會添加```this```表示此物件。

# INPUT
在終端機輸入後帶入變數。
```
var 變數=parseInt(Deno.args[0])
```

# NOTE
1. 在終端機入```deno```即可以互動式輸入物件。  
![deno](https://github.com/st950344/wp110b/raw/master/picture/week9/1_deno.jpg)  
![deno2](https://github.com/st950344/wp110b/raw/master/picture/week9/2_deno2.jpg) 
2. ```$git pull origin master``` 更新
3. 勿在函式內做印出的動作。

# 練習網站
 [ccc110](https://gitlab.com/ccc110/wp)