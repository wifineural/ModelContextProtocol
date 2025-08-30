Here's a summary of the provided text about the Model Context Protocol's authorization flow.

### **Overview of MCP Authorization**

The Model Context Protocol (MCP) uses an **OAuth 2.1-based authorization flow** for HTTP-based transports. This is an optional but recommended feature. The system involves three main roles:

- **MCP Client:** An OAuth 2.1 client that requests access tokens on behalf of a resource owner.
    
- **MCP Server:** An OAuth 2.1 resource server that accepts and validates access tokens to protect its resources.
    
- **Authorization Server:** A separate entity that handles user interaction and issues access tokens.
    

---

### **Key Protocol Requirements & Standards**

- **Standards Compliance:** The protocol is based on a subset of several OAuth 2.0 and 2.1 specifications, including:
    
    - OAuth 2.1 IETF DRAFT
        
    - RFC 8414 (Authorization Server Metadata)
        
    - RFC 7591 (Dynamic Client Registration)
        
    - RFC 9728 (Protected Resource Metadata)
        
- **Discovery:**
    
    - MCP clients discover the Authorization Server's location by first requesting Protected Resource Metadata (RFC 9728) from the MCP server.
        
    - The MCP server must include this metadata in its `WWW-Authenticate` header when returning a `401 Unauthorized` response.
        
    - The client then uses the Authorization Server's metadata (RFC 8414) to get the necessary endpoints.
        
- **Dynamic Client Registration (RFC 7591):**
    
    - MCP clients and authorization servers **should** support this to allow for automated, user-frictionless client registration. This is critical because a client may not know all possible servers in advance.
        
- **Resource Parameter (RFC 8707):**
    
    - MCP clients **must** include the `resource` parameter in both authorization and token requests.
        
    - This parameter uses the canonical URI of the MCP server to explicitly specify the intended audience for the token. This is a crucial security measure.
        
- **Access Token Usage:**
    
    - Clients **must** use the `Authorization: Bearer <access-token>` header for every request to the MCP server.
        
    - Tokens **must not** be included in the URI query string.
        

---

### **Security Considerations**

The protocol mandates several security best practices:

- **Token Audience Binding:** MCP servers **must** validate that an access token was issued specifically for them as the intended audience, as specified by RFC 8707. This prevents the misuse of tokens across different services.
    
- **PKCE:** MCP clients **must** implement PKCE (Proof Key for Code Exchange) to mitigate authorization code interception attacks.
    
- **Communication:** All endpoints and redirect URIs **must** use HTTPS.
    
- **Token Theft:** Both clients and servers **must** follow secure token storage practices. Authorization servers **should** issue short-lived access tokens.
    
- **No Token Passthrough:** If an MCP server acts as a proxy to an upstream API, it **must not** pass the token it received from the MCP client. Instead, it must obtain a separate, new token from the upstream API's authorization server.
    
- **Confused Deputy Problem:** Servers must validate tokens to ensure they are the intended audience and never pass through tokens, which could lead to a confused deputy attack.