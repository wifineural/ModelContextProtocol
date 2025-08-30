The selected text explains key features of the Model Context Protocol (MCP) and how they facilitate communication between host applications, clients, and servers.

### Client-Server Communication

- **Host Applications vs. Clients:** A **host application** (like an IDE or Claude.ai) is the user-facing application that manages the overall experience. A **client** is a protocol-level component that handles a single, direct communication between the host and a server.
    

---

### Core Client Features

#### Sampling

- **Function:** Allows servers to request language model completions through the client. This lets servers use AI capabilities without directly integrating with or paying for AI models.
    
- **Security:** This process is secure because the client is in complete control. Every request and response has a "human-in-the-loop" checkpoint where the user must explicitly approve or modify the prompt and the final AI-generated response.
    
- **Process:** The server initiates a sampling request, the client presents it for user approval, and if approved, the client sends it to the AI model. The AI's response is then sent back to the client for the user to review before it is returned to the server.
    

#### Roots

- **Function:** Defines filesystem boundaries for server operations. Roots are file URIs that tell a server which specific directories it can operate within, preventing unrestricted filesystem access.
    
- **Security:** Roots guide servers to relevant working directories while the client maintains full control over file access, ensuring security. The client can dynamically update the list of roots as the user works with different projects.
    

#### Elicitation

- **Function:** Enables servers to request specific information from users on demand, creating dynamic workflows. This prevents a server from failing if it needs missing information, as it can simply pause and ask the user for it.
    
- **Process:** The server initiates an elicitation request, which is presented to the user through a structured UI. The user provides the requested information, and the server continues its operation with the new data.
    
- **User Control:** Clients display the request with clear context, and users have the option to provide the information, decline, or cancel the operation.