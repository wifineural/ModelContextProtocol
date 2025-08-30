### Model Context Protocol Versioning

The Model Context Protocol (MCP) uses a date-based versioning system to track changes.

- **Version Format**: Versions are identified by a `YYYY-MM-DD` string, which indicates the last date a backward-incompatible change was made to the protocol.
    
- **Current Version**: The current version of the protocol is `2025-06-18`.
    

---

### Revisions

Each protocol version is marked with a revision status:

- **Draft**: A work-in-progress version that is not yet ready for use.
    
- **Current**: The latest official version, which is ready for use and can still receive backward-compatible changes.
    
- **Final**: A completed, past version that will no longer be changed.
    

---

### Negotiation

- When a client and a server connect, they must agree on a single protocol version to use for their session.
    
- Both the client and server can support multiple protocol versions simultaneously.
    
- If they cannot agree on a compatible version, the protocol provides error handling to allow the client to terminate the connection gracefully.