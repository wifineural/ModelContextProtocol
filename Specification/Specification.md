The selected text describes the **Model Context Protocol (MCP)**, an open protocol that allows Large Language Model (LLM) applications to integrate with external data sources and tools. It's designed to standardize how LLMs get the context they need.

---

### **Overview**

- **Purpose:** The MCP is a standardized way for applications to share contextual information, expose tools and capabilities, and build composable workflows for LLMs.
    
- **Structure:** It uses JSON-RPC 2.0 messages for communication between three key components:
    
    - **Hosts:** The LLM applications that start connections.
        
    - **Clients:** Connectors within the host application.
        
    - **Servers:** Services that provide context and capabilities.
        
- **Inspiration:** The protocol is inspired by the Language Server Protocol, which standardized language support in development tools.
    

### **Key Features**

- **Base Protocol:**
    
    - Uses JSON-RPC message format.
        
    - Supports stateful connections.
        
    - Allows for capability negotiation between servers and clients.
        
- **Server Features:** Servers can offer the following to clients:
    
    - **Resources:** Contextual data for the user or the AI model.
        
    - **Prompts:** Templated messages and workflows.
        
    - **Tools:** Functions for the AI model to execute.
        
- **Client Features:** Clients can offer the following to servers:
    
    - **Sampling:** Allows for server-initiated recursive LLM interactions.
        
    - **Roots:** Enables servers to inquire about file system or URI boundaries.
        
    - **Elicitation:** Allows servers to request additional information from users.
        
- **Utilities:** The protocol also includes features for configuration, progress tracking, cancellation, error reporting, and logging.
    

### **Security and Trust**

The document highlights the importance of security and trust, as the protocol involves data access and code execution. Key principles include:

- **User Consent and Control:** Users **must** explicitly consent to and control data access, operations, and tool execution.
    
- **Data Privacy:** Hosts **must** obtain user consent before sharing data with servers and must not transmit resource data without permission.
    
- **Tool Safety:** Tool descriptions are considered untrusted, and hosts **must** get explicit user consent before invoking any tool.
    
- **LLM Sampling Controls:** Users **must** approve sampling requests and control the prompts and results.