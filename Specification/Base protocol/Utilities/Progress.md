### Summary of Model Context Protocol (MCP) Progress Tracking

The Model Context Protocol (MCP) includes an optional mechanism for a client and server to track the progress of long-running operations.

---

### Progress Flow

- To request progress updates, the client must include a unique `progressToken` (a string or integer) in the request's metadata.
    
- The server may then send progress notifications back to the client. These notifications must include the original `progressToken` and the current `progress` value.
    
- Progress values must always increase with each notification, even if the total is unknown.
    
- The notifications can also optionally include a `total` value and a human-readable `message`.
    

---

### Behavior and Implementation

- **Server Behavior**: A server is not required to send any progress notifications, and if it does, it can send them at any frequency it deems appropriate. It can also omit the `total` value if it is unknown.
    
- **Token Management**: Senders and receivers should track active progress tokens.
    
- **Rate Limiting**: Both parties should implement rate limiting to avoid flooding the connection with notifications.
    
- **Completion**: Progress notifications must stop once the operation is complete.