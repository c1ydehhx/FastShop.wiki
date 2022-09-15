當 fastshop 安裝完成後，路徑會預設安裝在 `/etc/fastshop` 內。

此時你需要使用 Python 來運行 Flask 框架，需要運行的程式為 `/etc/fastshop/app.py`。

你可以鍵入以下的指令來開啟程式。

```
python3 /etc/fastshop/app.py
```

此時可以看到軟體出現訊息：

```
 * Serving Flask app 'app'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:8080
 * Running on http://172.20.0.3:8080
Press CTRL+C to quit
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 118-432-465
```

使用 `localhost:8080` 即可連入網頁應用程式。