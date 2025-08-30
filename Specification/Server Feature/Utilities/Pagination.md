### Pagination in the Model Context Protocol (MCP)

---

The Model Context Protocol (MCP) uses a **cursor-based pagination** approach for list operations that might return a large number of results. This method is used instead of traditional numbered pages.

#### Key Principles

- **Opaque Cursors:** Pagination is managed with an opaque string token called a cursor, which marks a position within the result set.
    
- **Server-Determined Page Size:** The server controls the size of each page; clients must not assume a fixed page size.
    
- **Sequential Requests:** Clients send a request to the server, and the server responds with a page of results and an optional `nextCursor`. To get the next page, the client sends a new request that includes the received cursor.
    
- **Termination:** Pagination ends when a server's response does not contain a `nextCursor`.
    

#### Request and Response Formats

- **Initial Request:** The first list request does not include a cursor.
    
- **Response:** The server's response includes the current page of results and an optional `nextCursor` if more data is available.
    
- **Subsequent Requests:** To continue, the client sends a request with the `cursor` field populated by the value from the previous `nextCursor`.
    

#### Implementation Guidelines

- **Servers:** Should provide stable cursors and handle invalid ones gracefully.
    
- **Clients:**
    
    - Must treat cursors as opaque tokens and should not parse or modify them.
        
    - Should not persist cursors across different sessions.
        
    - Should assume the end of the results when `nextCursor` is missing.
        
    - Should support both paginated and non-paginated flows.
        

#### Error Handling

- An invalid cursor should result in a `-32602` (Invalid params) error code.