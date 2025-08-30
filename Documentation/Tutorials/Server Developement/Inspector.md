The **MCP Inspector** is an interactive developer tool for testing and debugging **Model Context Protocol (MCP)** servers. It's a key part of the MCP debugging toolkit.

### Getting Started

- The Inspector runs using `npx`, so it doesn't require a separate installation.
    
- You can use it to inspect servers installed from NPM or PyPi, or to inspect locally developed servers by specifying the path to the server's entry point.
    

### Key Features

- **Server Connection Pane:** Connects to servers and lets you customize command-line arguments and environment variables.
    
- **Resources Tab:** Lists and allows you to inspect available resources, their metadata (like MIME types), and test subscriptions.
    
- **Prompts Tab:** Displays prompt templates, their arguments, and descriptions. You can test prompts with custom inputs and preview the generated messages.
    
- **Tools Tab:** Lists available tools, shows their schemas, and allows you to test them with custom inputs. It also displays the execution results.
    
- **Notifications Pane:** Shows all logs and notifications received from the server, which is useful for monitoring.
    

### Development Workflow and Best Practices

- Use the Inspector throughout your development process, from initial setup to iterative testing.
    
- Launch the Inspector with your server to verify basic connectivity and capability negotiation.
    
- When you make changes to your server, rebuild it, reconnect the Inspector, and test the affected features.
    
- Use the Inspector to test for edge cases, such as invalid inputs, missing arguments, or concurrent operations, and to verify how the server handles errors.
- 