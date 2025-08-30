### Model Context Protocol (MCP) Summary

The Model Context Protocol (MCP) is a standardized way for servers to send structured log messages to clients.

#### Capabilities & Messages

- **Logging Capability:** Servers that use the protocol must declare a logging capability in their `capabilities` field.
    
- **Log Levels:** The protocol uses standard syslog severity levels from RFC 5424, including `debug`, `info`, `notice`, `warning`, `error`, `critical`, `alert`, and `emergency`.
    
- **Setting Log Level:** Clients can set the minimum log level by sending a `logging/setLevel` request.
    
- **Log Message Notifications:** Servers send log messages using `notifications/message` notifications, which include the log level, an optional logger name, and arbitrary JSON-serializable data.
    

#### Implementation Considerations

- **Servers Should:** Rate limit log messages, include relevant context in the data field, use consistent logger names, and remove sensitive information.
    
- **Clients May:** Present log messages in the UI, implement log filtering, display severity visually, and persist log messages.
    

#### Security

- **Log messages must not contain:** Credentials, secrets, personal identifying information, or internal system details.
    
- **Implementations should:** Rate limit messages, validate data fields, control log access, and monitor for sensitive content.