

按 Win + R 開啟「執行」 

``` shell
%AppData%\Claude
```

claude_desktop_config.json

```
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Users\\Public"
      ]
    },
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ]
    }
  }
}
```

Set project instructions

```
到 
https://jacobhsu.github.io/altfins-widgets/BTC#15M ,
https://jacobhsu.github.io/altfins-widgets/ETH#15M ,
https://jacobhsu.github.io/altfins-widgets/XRP#15M ,
https://jacobhsu.github.io/altfins-widgets/SOL#15M
網頁快照 並儲存在本機 

詳細分析tv每個技術指標 給出15m投資建議 
寫一份詳細分析 .md檔 在本機 

輸入 "go" 開始
```