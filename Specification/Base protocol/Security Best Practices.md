Based on the text you selected, here is a summary of the security best practices for the Model Context Protocol (MCP).

### Confused Deputy Problem

This attack occurs when an MCP server uses a **static client ID** with a third-party authorization server that lacks dynamic client registration. An attacker can use a user's existing consent cookie to craft a malicious link. When the user clicks the link, the third-party server bypasses the consent screen, and the authorization code is redirected to the attacker's server. The attacker can then use this stolen code to gain unauthorized access to the third-party API.

- **Mitigation:** MCP proxy servers must obtain user consent for each dynamically registered client before forwarding the request to a third-party authorization server.
    

### Token Passthrough

This is an anti-pattern where an MCP server accepts and forwards tokens from a client to a downstream API without proper validation.

- **Risks:** This practice can circumvent security controls like rate limiting and request validation, create problems with accountability and audit trails, break trust boundaries between services, and introduce future compatibility risks.
    
- **Mitigation:** MCP servers must not accept any tokens that were not specifically issued for the MCP server.
    

### Session Hijacking

This attack involves an attacker obtaining a session ID and using it to impersonate a legitimate client and perform unauthorized actions. The document describes two specific scenarios:

- **Prompt Injection:** The attacker uses a stolen session ID to inject a malicious payload into a shared queue. The legitimate client's server then retrieves this payload and sends it to the client, leading to a potential compromise.
    
- **Impersonation:** The attacker uses a stolen session ID to make API calls to the MCP server. If the server doesn't re-authenticate or verify the request, it treats the attacker as a legitimate user.
    
- **Mitigation:**
    
    - MCP servers must verify all inbound requests and not use sessions for authentication.
        
    - Use secure, non-deterministic session IDs (e.g., UUIDs from secure random number generators) and rotate or expire them.
        
    - Bind session IDs to user-specific information (e.g., `user_id:session_id`) to prevent an attacker from impersonating another user, even if they guess a session ID.