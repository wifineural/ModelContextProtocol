### Model Context Protocol (MCP)

The Model Context Protocol (MCP) is a standard for servers to expose resources, such as files and database schemas, to clients. These resources provide context for language models.

---

### Key Concepts

- **Resources:** Data identified by a URI (e.g., `file://`, `https://`, `git://`) that a server can share with a client.
    
- **Capabilities:** A server must declare the `resources` capability to show it supports the protocol. It can also optionally declare support for `subscribe` (to track individual resource changes) and `listChanged` (to be notified when the list of available resources changes).
    
- **User Interaction:** The protocol doesn't mandate a specific UI. Applications can display resources in a list, allow users to search, or include context automatically.
    
- **Annotations:** Optional metadata that provides hints to clients. Examples include:
    
    - `audience`: Specifies who the resource is for (`user`, `assistant`).
        
    - `priority`: A number from 0.0 to 1.0 indicating importance.
        
    - `lastModified`: A timestamp of the last modification.
        

---

### Protocol Messages

- **`resources/list`:** Clients use this to discover available resources. The response can be paginated.
    
- **`resources/read`:** Used by clients to retrieve the content of a specific resource. Content can be text or binary (Base64-encoded).
    
- **`resources/templates/list`:** Provides templates for parameterized resources (e.g., `file:///{path}`).
    
- **`resources/subscribe`:** Clients can subscribe to a resource to receive update notifications.
    
- **`notifications/resources/list_changed`:** A server sends this notification to a client if the list of available resources has changed and `listChanged` capability is supported.
    
- **`notifications/resources/updated`:** Sent to a client when a subscribed resource has changed.
    

---

### Error Handling

The protocol uses standard JSON-RPC errors. For instance, a `-32002` error code indicates that a requested resource was not found.