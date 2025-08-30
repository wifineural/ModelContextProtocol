The selected text describes the **Model Context Protocol (MCP)**, a standardized way for servers to expose prompt templates to clients for interacting with language models.

---

### Key Concepts

- **Prompts**: These are structured messages and instructions provided by a server to a client. They allow for user-controlled interaction with a language model, typically invoked through a user interface.
    
- **Capabilities**: A server that supports this protocol must declare its `prompts` capability during initialization. The `listChanged` capability indicates if the server will send notifications when the list of available prompts is updated.
    

### Protocol Messages

This protocol is based on JSON-RPC and includes the following message types:

- **`prompts/list`**: A client request to retrieve a list of available prompts. This operation supports pagination.
    
- **`prompts/get`**: A client request to retrieve the content of a specific prompt. It can include arguments to customize the prompt.
    
- **`notifications/prompts/list_changed`**: A server notification to inform the client that the list of available prompts has been updated.
    

### Data Types

The protocol defines several data types for prompts and their content:

- **`Prompt`**: Contains a unique `name`, an optional `title`, `description`, and a list of `arguments` for customization.
    
- **`PromptMessage`**: Specifies a `role` (either "user" or "assistant") and the `content`.
    
- **Content Types**: Messages can contain various types of content, including:
    
    - `text`: Plain text.
        
    - `image`: Base64-encoded image data.
        
    - `audio`: Base64-encoded audio data.
        
    - `resource`: A reference to an embedded server-side resource with text or binary data.
        

### Implementation and Security

- **Implementation**: Servers should validate all arguments, and clients should handle pagination. Both parties must respect capability negotiation.
    
- **Security**: Implementations must validate all inputs and outputs to prevent security risks like injection attacks or unauthorized access.