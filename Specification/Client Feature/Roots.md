The Model Context Protocol (MCP) is a standardized method for clients to define filesystem "roots" for servers. Roots establish the boundaries of server access within a filesystem.

### Key Concepts

- **Purpose:** To give servers a clear understanding of which directories and files they can access.
    
- **User Interaction:** The protocol does not enforce a specific user interface, but common methods include project pickers or automatic detection from version control systems.
    
- **Capabilities:** Clients supporting roots must declare this capability during initialization. The `listChanged` capability indicates if the client will notify the server of root list changes.
    

### Protocol Messages

- **Listing Roots:** Servers send a `roots/list` request to get a list of available roots.
    
- **Root List Changes:** Clients with `listChanged` capability send a `notifications/roots/list_changed` notification when the list of roots is updated.
    

### Data Types

- **Root:** A root is defined by a `uri` (a unique identifier, currently a `file://` URI) and an optional human-readable `name`.
    

### Security and Implementation

- **Client Responsibilities:**
    
    - Expose roots only with proper permissions and validate URIs to prevent path traversal.
        
    - Prompt users for consent before exposing roots.
        
- **Server Responsibilities:**
    
    - Check for root capability before usage.
        
    - Handle cases where roots become unavailable and respect root boundaries during operations.