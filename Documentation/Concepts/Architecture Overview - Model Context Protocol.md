### Architecture Overview - Model Context Protocol (MCP)

**Scope & Core Concepts**

- **MCP Specification:** Outlines requirements for clients and servers.
    
- **MCP SDKs:** Implement the protocol for various programming languages.
    
- **Participants:**
    
    - **MCP Host:** An AI application (e.g., Visual Studio Code) that manages one or more MCP clients.
        
    - **MCP Client:** Maintains a one-to-one connection with an MCP server.
        
    - **MCP Server:** Provides context to MCP clients; can be local or remote.
        

**Layers**

- **Data Layer:** A JSON-RPC 2.0 based protocol for client-server communication. It handles lifecycle management and defines core primitives.
    
- **Transport Layer:** Manages communication channels and authentication. It handles connection establishment and message framing. Two transport mechanisms are supported:
    
    - **Stdio Transport:** Uses standard input/output for local process communication.
        
    - **Streamable HTTP Transport:** Uses HTTP POST and optional Server-Sent Events for remote communication.
        

**Data Layer Protocol**

- **Primitives:** The most important part for developers, defining what clients and servers can offer each other.
    
    - **Server Primitives:**
        
        - **Tools:** Executable functions for AI applications to invoke.
            
        - **Resources:** Data sources that provide contextual information.
            
        - **Prompts:** Reusable templates for structuring interactions with language models.
            
    - **Client Primitives:**
        
        - **Sampling:** Allows servers to request language model completions.
            
        - **Elicitation:** Allows servers to request additional user information.
            
        - **Logging:** Enables servers to send log messages to clients.
            
- **Notifications:** Supports real-time updates from servers to clients, such as when available tools change.