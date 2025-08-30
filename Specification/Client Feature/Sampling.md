### Model Context Protocol (MCP) Summary

The Model Context Protocol (MCP) is a standardized method for servers to request LLM sampling (generations) from language models via clients. This allows servers to use AI capabilities without needing their own API keys, as clients control model access and permissions.

#### Key Concepts

- **User Interaction Model**: MCP allows for nested LLM calls to enable agentic behaviors. The protocol doesn't mandate a specific user interface.
    
- **Capabilities**: Clients must declare their support for the sampling capability during initialization.
    
- **Protocol Messages**:
    
    - **Request**: Servers send a `sampling/createMessage` request, including a list of messages, model preferences, an optional system prompt, and a `maxTokens` limit.
        
    - **Response**: The client returns the generated message, the model used, and a `stopReason`.
        
- **Message Flow**: The process involves the server initiating the request, the client presenting it for user approval, forwarding it to the model, and then presenting the response back to the user for review before returning it to the server.
    
- **Data Types**: Messages can contain text, image, or audio content.
    
- **Model Preferences**:
    
    - Servers use a preference system to guide model selection.
        
    - **Capability Priorities**: Servers can specify `costPriority`, `speedPriority`, and `intelligencePriority` on a scale of 0 to 1.
        
    - **Model Hints**: Servers can also provide hints (e.g., `claude-3-sonnet`) which are treated as advisory substrings. Clients may map these hints to equivalent models from different providers.
        
- **Error Handling**: Clients should return errors for common failure cases, such as a user rejecting a request.
    
- **Security Considerations**: It is recommended that clients implement user approval controls and rate limiting, and that both parties validate message content and handle sensitive data appropriately.