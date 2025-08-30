### What is MCP?

- MCP (Model Context Protocol) is a standard for AI applications and agents to connect with and use data sources (files, databases, content repositories) and tools (e.g., GitHub, Google Maps).
    
- It acts as a "universal adapter" for AI, similar to how USB-C works for physical devices, eliminating the need for developers to build custom connections for each data source or tool.
    

### Why does MCP matter?

- **For AI application users:** It allows AI applications to access a user's specific documents, data, and work context, making them more helpful and providing more personalized assistance.
    
- **For developers:** It reduces development time and complexity by enabling the creation of reusable MCP servers for data sources, which can be leveraged by many different applications. This fosters an open-source ecosystem that helps developers build powerful AI applications more easily.
    

### How does MCP work?

- MCP creates a bridge between AI applications and data through a system of:
    
    - **MCP servers:** Connect to data sources and tools.
        
    - **MCP clients:** Run by AI applications to connect to these servers.
        
- When a user grants permission, the AI application discovers available servers and the AI model can then use these connections to read information and take actions.
    
- This modular system allows for new capabilities to be added without changing the AI applications themselves.
    

### Who creates and maintains MCP servers?

- Developers at Anthropic.
    
- Open-source contributors.
    
- Enterprise development teams.
    
- Software providers.
    
- Once an open-source MCP server is created for a data source, it can be used by any MCP-compatible AI application.