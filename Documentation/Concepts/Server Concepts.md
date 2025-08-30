The selected text describes the **Model Context Protocol (MCP)**, a system that allows AI applications to interact with specialized servers. These servers expose functionality through three core building blocks: Tools, Resources, and Prompts.

### Core Building Blocks

- **Tools:** These are interfaces that AI models use to perform actions. They are defined using JSON Schema and require explicit user approval for execution.
    
    - **Purpose:** To enable AI actions like searching for flights (`searchFlights`), creating calendar events (`createCalendarEvent`), or sending emails (`sendEmail`).
        
    - **Control:** Model-controlled, but with mandatory user approval through dialogs and permissions for trust and safety.
        
- **Resources:** These provide structured, context-specific data for AI models. They use URI-based identification and support templates for dynamic access.
    
    - **Purpose:** To give AI applications access to data like calendar events, travel documents, or weather forecasts.
        
    - **Control:** Application-driven, giving developers flexibility in how they retrieve and present data.
        
- **Prompts:** These are reusable templates that define structured inputs and workflows for common tasks.
    
    - **Purpose:** To guide user interaction and execute consistent workflows, such as a "Plan a vacation" prompt.
        
    - **Control:** User-controlled, requiring explicit invocation through mechanisms like slash commands or UI buttons.
        

The power of MCP lies in how these building blocks work together across multiple servers to create comprehensive workflows, such as planning a vacation by combining a Travel Server, a Weather Server, and a Calendar/Email Server.