The provided text describes how the **Model Context Protocol (MCP)** handles request cancellation.

---

### Key Aspects of Cancellation

- **How it Works:** Either a client or a server can cancel an ongoing request by sending a `notifications/cancelled` message.
    
- **Message Content:** The cancellation message must include the ID of the request to be cancelled and can optionally include a reason string.
    
- **Requirements:**
    
    - Only requests that are still in progress and were sent in the same direction can be cancelled.
        
    - The `initialize` request cannot be cancelled by clients.
        

### Behavior for Receivers

When a party receives a cancellation notification, it **should**:

- Stop processing the request.
    
- Release any resources associated with it.
    
- Avoid sending a response for the cancelled request.
    

A receiver **may ignore** a cancellation notification if:

- The request ID is unknown.
    
- The request has already been completed.
    
- The request is non-cancellable.
    

### Handling Timing and Race Conditions

- Both parties **must** handle cases where the cancellation message arrives after the request has already been processed and a response sent.
    
- The party that sent the cancellation **should** ignore any response that arrives later.
    

### Implementation Notes and Error Handling

- Both parties **should** log the cancellation reason for debugging purposes.
    
- The user interface **should** indicate when a cancellation has been requested.
    
- Invalid or malformed cancellation notifications (e.g., unknown request IDs) **should** be ignored, following the "fire and forget" nature of notifications.