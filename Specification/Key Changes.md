Based on the provided text, here is a summary of the key changes to the Model Context Protocol (MCP) specification since the 2025-03-26 revision.

### Major Changes

- **JSON-RPC Batching:** Support for JSON-RPC batching has been removed.
    
- **Structured Tool Output:** The protocol now supports structured tool output.
    
- **Security & Authorization:**
    
    - MCP servers are now classified as OAuth Resource Servers.
        
    - Clients are required to implement RFC 8707 to prevent malicious servers from obtaining access tokens.
        
    - Security considerations and best practices have been clarified.
        
- **Elicitation:** Servers can now request additional information from users during interactions.
    
- **Resource Links:** Support for resource links in tool call results has been added.
    
- **Protocol Versioning:** Negotiated protocol version must now be specified via the `MCP-Protocol-Version` header in subsequent HTTP requests.
    

### Other Schema Changes

- **`_meta` field:** Added to additional interface types with proper usage specified.
    
- **`context` field:** Added to `CompletionRequest` to allow for including previously-resolved variables.
    
- **`title` field:** Added for human-friendly display names, allowing the `name` to be used as a programmatic identifier.