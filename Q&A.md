## 我的 Python 路径在哪？

通过终端命令`where python3`查询，如果您使用 [Homebrew](https://brew.sh) 默认配置安装，那么路径应该为`/usr/local/bin/python3`

## 启用 CNOCR 的 FastAPI 服务模式 (Windows）

1. 修改 `config.py` 中 `CNOCR_SERVE = 1`；
2. 编写启动脚本

``` batch
# start.bat

set root=C:\Users\XX\anaconda3

call %root%\Scripts\activate.bat %root%

call conda activate ocr

call cnocr serve -p 8501
```

3. 注册系统服务

`sc create Cnocr_Service binPath= "cmd.exe /c start .\start.bat" type= own start= auto displayname= Cnocr_Service`