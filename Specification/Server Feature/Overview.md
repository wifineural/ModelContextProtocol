The text you've selected describes the fundamental building blocks of the Model Context Protocol (MCP) for adding context to language models.

---

### MCP Primitives

The MCP uses three core primitives to enable interactions between clients, servers, and language models:

- **Prompts:** These are user-controlled, pre-defined templates or instructions. They are used to guide language model interactions, similar to slash commands or menu options.
    
- **Resources:** This refers to application-controlled, structured data or content. It provides additional context to the model and is managed by the client. Examples include file contents or Git history.
    
- **Tools:** These are model-controlled, executable functions. They allow the model to perform actions or retrieve information, such as making API requests or writing files.