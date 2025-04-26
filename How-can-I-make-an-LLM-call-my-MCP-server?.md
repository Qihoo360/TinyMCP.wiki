> TinyMCP is implemented in accordance with the standard MCP protocol and can work seamlessly with any large language model (LLM) client that supports the standard MCP protocol (such as Cursor, Claude Desktop, Cherry Studio, etc.). Here, only Cursor is taken as an example for introduction.

## 1. Download and install Cursor.
> You can obtain the Cursor client installation package from [here](https://www.cursor.com/).

## 2. Configure the MCP server in Cursor.

![image](https://github.com/user-attachments/assets/e3814993-4fb8-443e-9b4e-6239991ee00a)

![image](https://github.com/user-attachments/assets/95fe3484-e9be-40f5-b26c-490306210617)

![image](https://github.com/user-attachments/assets/1192ef49-4426-4b10-bdab-55f8a4843534)


```js
{
  "mcpServers": {
    "echo": {
      "command": "G:\\code\\TinyMCP\\Example\\MCPServer\\Build\\Windows\\Debug\\MCPServer.exe",
      "args": [""]
    }
  }
}
```

If so, congratulations! You've successfully completed the configuration.

![image](https://github.com/user-attachments/assets/d84eacaf-a406-4b77-ad3c-f283b78670c4)

## 3. Chat with the LLM and call the MCP Server.
> Great! The LLM has correctly called our echo program and returned the result as expected!

![image](https://github.com/user-attachments/assets/20b830dc-907b-4090-bd01-8f66943e7431)

