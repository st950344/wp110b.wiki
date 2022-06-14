# GIT

## 專案下載
1. 前往 https://git-scm.com/downloads 下載Git。
2. 開啟VScode，以終端機開啟檔案。
3. 按下右方+號旁下拉符號，選擇bash。進入Git bash的環境。
4. 輸入```git```指令，查看是否能正確運行。
5. 輸入```ssh-keygen```，生成SSH的公私鑰。
6. 顯示公私鑰產生位置，去該位置尋找公鑰，並貼到Github的SSH設定區。
7. 輸入```git clone```後，貼上你專案網址。

## 刪除隱藏檔案
1. 右鍵引入的專案資料夾，選擇第三個選項。
2. 找到```.git檔```資料夾並刪除。
3. 回到Github的Settings，下拉找到Danger Zone。
4. Delete this repository。
5. VScode新增資料夾。
6. 輸入```git clone```並貼上專案網址。
7. 開啟原先有```.git檔```的資料夾，複製全部文件貼到新增的資料夾。
8. 取代。
9. 用終端機開啟新資料夾，輸入```git add -A```。
10. 輸入```git commit -m "remove illegal data"，以記錄版本內容。
11. 輸入```git push origin master```。
12. 刪除多餘資料夾。

## 上傳檔案
1. 將要上傳檔案以終端機開啟。
2. ```git add -A```
3. ```git commit -m "add 檔案名稱"```
4. ```git push orign master```

## 切換資料夾
```
cd 資料夾名稱
```
去到指定資料夾。
```
cd ..
```
回到上層資料夾。