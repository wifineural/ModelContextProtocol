Based on the text you selected, here is a summary of the Model Context Protocol (MCP).

### **Overview**

The Model Context Protocol (MCP) uses a client-host-server architecture for integrating AI capabilities into applications. It's a stateful session protocol built on JSON-RPC that focuses on context exchange and coordinating AI sampling.

### **Core Components**

- **Host:** This is the main process that acts as a container. It creates and manages multiple client instances, handles security, and aggregates context across them.
    
- **Clients:** Each client is created by the host and has a one-to-one, isolated connection with a specific server. They handle the bidirectional routing of protocol messages and maintain security boundaries between different servers.
    
- **Servers:** These provide specific, specialized context and capabilities. They are independent and can be local or remote processes. They expose resources and tools via MCP primitives and must respect security constraints.
    

### **Key Design Principles**

- **Simplicity and Composability:** Servers are designed to be simple and easy to build, focusing on specific functions. The protocol allows multiple servers to be combined seamlessly.
    
- **Security and Isolation:** The host maintains full conversation history, and servers only receive the specific contextual information they need. Each server connection is isolated, ensuring one server cannot "see" into another.
    
- **Extensibility:** The protocol has a minimal core, allowing new features and capabilities to be added progressively to clients and servers. This enables them to evolve independently while maintaining backwards compatibility.
    

### **Capability Negotiation**

Before a session starts, clients and servers explicitly declare their supported features, such as tool support or sampling capabilities. This negotiation ensures both parties understand what features are available during the session.