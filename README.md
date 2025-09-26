使用 SSH 连接 VS Code Server 时可能卡在vscode server下载阶段。此脚本用于手动下载并安装 VS Code Server。

When connecting to a VS Code Server via SSH, it may hang at the download stage. This script manually downloads and installs the VS Code Server.


How to use:

```
download_vscode_server.sh [hash_from_vscode_output_log]
```

Example:

```
# ./download_vscode_server.sh e3a5acfb517a443235981655413d566533107e92
# e3a5acfb517a443235981655413d566533107e92 This is from vscode output log
```
