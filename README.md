# PulseLab · 分布式网站与 API 分层监控

两个独立探测点监控本地服务，分别记录 DNS 解析、TCP 连接、TLS 握手和 HTTP 响应耗时。可对照告警和恢复记录，判断故障发生在哪一层。

## 安装与启动

在 Windows PowerShell 中进入仓库根目录，使用 Python 3.11。

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m scripts.run --open
```

## PulseLab 本机实验

安装完成后，也可以双击 `Start-Project6.cmd`，打开 [本机监控台](http://127.0.0.1:8106/)。首次启动自动生成实验用证书与密钥，保存在 `data/`。实验仅访问自建的课程门户和 API。

1. 等待 A、B 两个探测点都显示正常，在「故障演练」中注入双故障。
2. 打开「告警事件」。门户在 TLS 证书校验时停止，API 完成了连接和握手，随后返回 HTTP 503。
3. 暂停 B 上报约 15 秒再恢复，比较采样时间和中心接收时间。最后点击「全部恢复」。
4. 也可以直接在浏览器打开 [离线复盘页面](p6/web/diagnosis.html) 的本地副本。运行 `.\.venv\Scripts\python.exe -m scripts.diagnosis` 可重新校验并生成这个页面。

可选的双机模式需要可信的 Linux 虚拟机。请先在 `Start-Project6-VM.cmd` 中替换示例地址和 SSH 用户，并为来宾机配置免交互 SSH、`flock` 和 `/opt/project6-p6/runtime/python/bin/python3.11`。默认本机模式无需配置这些内容。详见[协议与状态](docs/protocol.md)。

回放记录中的地址已替换为示例地址。只在自己管理的实验环境使用，运行数据与密钥存放在本地。

## 自动测试

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

---

[网络编程六个项目合集](https://github.com/13en2ene233/network-programming-labs) · 项目 6 / 6
