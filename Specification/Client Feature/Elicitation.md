The provided text describes the **Model Context Protocol (MCP)**, specifically its **Elicitation** feature, which allows a server to request information from a user through a client application.

### Key Concepts

- **Purpose:** Elicitation enables servers to dynamically request structured user data (e.g., a username or contact information) in a standardized way.
    
- **User Interaction:** The protocol doesn't mandate a specific user interface. Clients are free to implement their own UI to collect the requested data.
    
- **Capabilities Declaration:** A client must declare its support for this feature by including `"elicitation": {}` in its capabilities during initialization.
    

### Protocol Messages

- **Request:** The server initiates the process by sending an `elicitation/create` request. This message includes a `message` for the user (e.g., "Please provide your GitHub username") and a `requestedSchema`.
    
- **Response:** The client returns a response that includes an `action` and, for successful submissions, a `content` field with the user's data.
    

### Request Schema & Supported Types

The `requestedSchema` field uses a simplified subset of **JSON Schema** to define the expected data structure. This schema allows the client to generate an input form, validate user input, and provide guidance. It's restricted to a flat object with primitive properties to simplify implementation.

- **Supported Types:**
    
    - **String:** Can include `minLength`, `maxLength`, and `format` (e.g., `email`, `uri`).
        
    - **Number/Integer:** Can include `minimum` and `maximum`.
        
    - **Boolean**
        
    - **Enum:** A string with a predefined list of valid options.
        

### Response Actions

The protocol uses a three-action model to handle user responses.

- **`accept`:** The user submitted the requested data. The response includes the `content` field with the data.
    
- **`decline`:** The user explicitly rejected the request. The `content` field is typically omitted.
    
- **`cancel`:** The user dismissed the request without making an explicit choice (e.g., by closing a dialog). The `content` field is also typically omitted.
    

### Security Considerations

The document outlines several security best practices, including:

- Servers should not request sensitive information.
    
- Clients should implement user approval controls and allow users to decline at any time.
    
- Both parties should validate the data against the schema.
    
- Clients should clearly indicate which server is making the request.
    
- Clients should implement rate limiting.