在 `FastShop`中，你可以使用 [DBeaver](https://dbeaver.io/) 來操作資料庫。

## 連接 Docker 的資料庫

`FastShop` 提供 `3306` 接口來連入 `MariaDB` 資料庫。

 1. 在左邊 `Database Navigator` 點擊右鍵，使用 `Create/Connection`。

![image](https://user-images.githubusercontent.com/69747731/190418382-f56798a1-b735-4b41-b68d-24eee81fc603.png)

 2. 選擇 `MariaDB`

![image](https://user-images.githubusercontent.com/69747731/190418325-dcbaf601-cf27-419b-8d1a-451e2fc962eb.png)

 3. 設定連接資訊，第二格 Authentication (Database Native) 中，`user` 應為 `root`，`password` 應為 docker 設置的 root 密碼（預設為 `@fastshop2022`）。

![image](https://user-images.githubusercontent.com/69747731/190418864-fe88b5e7-c5d2-4ca4-ba9b-ee6ad0061738.png)

完成後點擊 Finish，即可發現左邊多了新連接，右鍵 connect 即可發現連接成功，即可開始利用工具操作資料庫。

![image](https://user-images.githubusercontent.com/69747731/190419239-0e20614a-4280-4400-aec8-47861752ec36.png)
