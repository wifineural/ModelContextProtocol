Based on the text you selected, here is a summary of the Model Context Protocol (MCP) transport mechanisms.

### **Transport Mechanisms**

MCP uses **JSON-RPC** messages encoded in **UTF-8**. It defines two standard transport mechanisms:

- **`stdio` (Standard I/O):**
    
    - The client launches the server as a subprocess.
        
    - Communication happens over the standard input (`stdin`) and standard output (`stdout`) of the subprocess.
        
    - Each message is a single JSON-RPC request, notification, or response, and is delimited by a newline character.
        
    - Logging can be sent to standard error (`stderr`).
        
    - Both the client and server must only send valid MCP messages over `stdin` and `stdout`, respectively.
        
- **Streamable HTTP:**
    
    - The server runs as an independent process and can handle multiple clients.
        
    - A single HTTP endpoint supports both POST and GET methods.
        
    - **Sending Messages:** The client sends each JSON-RPC message as a new HTTP POST request.
        
    - **Receiving Messages:** The client can listen for server messages by issuing an HTTP GET request to open a Server-Sent Events (SSE) stream.
        
    - **Session Management:** The server can use an `Mcp-Session-Id` header to establish stateful sessions. Clients must include this ID in all subsequent requests.
        
    - **Security:** Implementations must validate the `Origin` header and bind to `localhost` to prevent DNS rebinding attacks.
        

### **Backwards Compatibility**

The protocol provides a way to maintain compatibility with older servers that use a different `HTTP+SSE` transport. Clients can attempt a POST request first; if it fails, they can fall back to a GET request to determine if the server supports the older protocol.

### **Custom Transports**

Clients and servers can implement their own custom transport mechanisms as long as they maintain the core JSON-RPC message format and lifecycle requirements defined by the MCP.