This tutorial explains how to build a simple Model Context Protocol (MCP) server in Python to provide weather information. The server exposes two tools: `get_alerts` and `get_forecast`, which can be used by an MCP host like Claude for Desktop.

### Core Concepts

- **Resources:** File-like data readable by clients.
    
- **Tools:** Functions callable by an LLM.
    
- **Prompts:** Pre-written templates for specific tasks.
    
- This tutorial focuses primarily on building tools.
    

### Building the Server

- **Setup:** Use the `uv` package manager to set up the Python environment.
    
- **Packages:** Import `typing`, `httpx`, and `FastMCP` from the MCP SDK. `FastMCP` uses Python type hints to automatically generate tool definitions.
    
- **Helper Functions:** `make_nws_request` handles API requests to the National Weather Service, and `format_alert` formats alert data into a readable string.
    
- **Tool Execution:**
    
    - `get_alerts(state: str)`: Fetches active weather alerts for a two-letter US state code.
        
    - `get_forecast(latitude: float, longitude: float)`: Fetches the weather forecast for a specific location using its coordinates.
        
- **Running:** The server is initialized with `mcp = FastMCP("weather")` and run with `mcp.run(transport='stdio')`.
    

### Testing with Claude for Desktop

- **Configuration:** Configure the Claude for Desktop app by editing `claude_desktop_config.json` to add the weather server.
    
- **Testing:** After restarting the app, the tools should appear under "Search and tools," and you can test them with commands like "What's the weather in Sacramento?"