The selected text describes a **Schema Reference** for a protocol, likely a JSON-RPC-based one, outlining various data structures and methods.

### Key Data Structures

- **Content and Resources:** Defines interfaces for different content types like `TextContent`, `ImageContent`, `AudioContent`, and `Resource` types such as `BlobResourceContents` and `TextResourceContents`.
    
- **JSON-RPC:** Describes standard JSON-RPC message formats including `JSONRPCRequest`, `JSONRPCResponse`, and `JSONRPCError`.
    
- **Capabilities and Preferences:** Includes `ClientCapabilities` and `ServerCapabilities` for feature negotiation, and `ModelPreferences` for controlling model behavior.
    
- **Prompts and Tools:** Defines schemas for `Prompt` and `Tool` objects, including their arguments and annotations.
    

### Methods (API Endpoints)

- **Completion:**
    
    - `completion/complete`: Requests a completion from a prompt or resource template.
        
- **Elicitation:**
    
    - `elicitation/create`: Asks for user input based on a defined schema.
        
- **Lifecycle and Logging:**
    
    - `initialize`: Initializes the connection between client and server.
        
    - `ping`: Checks the connection status.
        
    - `logging/setLevel`: Sets the logging level.
        
- **Notifications:**
    
    - A series of notifications (e.g., `notifications/cancelled`, `notifications/progress`, `notifications/prompts/list_changed`) for asynchronous updates from the server to the client.
        
- **Discovery and Retrieval:**
    
    - `prompts/list` and `prompts/get`: Lists and retrieves available prompts.
        
    - `resources/list`, `resources/read`, and `resources/templates/list`: Handles listing and reading resources and resource templates.
        
    - `roots/list`: Lists available root URIs.
        
    - `tools/list` and `tools/call`: Lists and calls available tools.
        
- **Sampling:**
    
    - `sampling/createMessage`: Generates content based on a set of messages and model preferences.
        
- **Subscription:**
    
    - `resources/subscribe` and `resources/unsubscribe`: Manages subscriptions to resource updates.