The selected text describes the **Model Context Protocol (MCP)**, a system that allows language models to interact with external systems using "tools."

---

### Key Concepts

- **Tools:** External functions (like APIs or database queries) that language models can discover and invoke.
    
- **Model-Controlled:** Tools are designed to be used automatically by a language model based on its context.
    
- **Capabilities:** Servers supporting tools must declare a `"tools"` capability, which can also indicate if the list of available tools can change.
    

### Protocol Messages

- **`tools/list`:** A request sent by a client to a server to discover available tools.
    
- **`tools/call`:** A request sent by a client to invoke a specific tool, including the tool's name and arguments.
    

### Tool Definition & Results

A tool is defined by a unique **name**, a human-readable **title** and **description**, and an **input schema** that specifies its parameters. It may also have an **output schema** for validating structured results.

Tool results can contain:

- **Unstructured Content:**
    
    - **Text:** Plain text results.
        
    - **Image/Audio:** Binary data in a base64-encoded format.
        
- **Structured Content:** A JSON object provided in a separate field, which should conform to the tool's `outputSchema` if one is defined.
    

### Error Handling

The protocol uses two mechanisms for reporting errors:

- **Protocol Errors:** Standard JSON-RPC errors for issues like an unknown tool or invalid arguments.
    
- **Tool Execution Errors:** Reported in the tool's result by setting the `"isError"` field to `true` for failures that occur during the tool's execution.
    

---

### Security Considerations

The protocol outlines security best practices for both servers and clients:

- **Servers** must validate inputs, implement access controls, rate limit invocations, and sanitize outputs.
    
- **Clients** should confirm sensitive operations with the user, validate results, implement timeouts, and log usage.