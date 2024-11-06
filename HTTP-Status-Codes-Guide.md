# HTTP Status Codes Guide

Understanding HTTP status codes is essential for analyzing how servers respond to requests. Here’s a breakdown to help you remember the key ranges and common codes.

## Status Code Ranges
1. **100-199** - *Informational*: The server acknowledges part of the request but awaits more information.
   - **Note**: Rarely used, so don’t worry too much about these.

2. **200-299** - *Success*: The request was successful.
   - Example: **200 OK** - Request completed successfully.

3. **300-399** - *Redirection*: The client is redirected to a different resource.
   - Example: **301 Moved Permanently** - The requested page has permanently moved to a new URL.

4. **400-499** - *Client Errors*: Issues on the client’s side, such as malformed requests.
   - Example: **404 Not Found** - The server can’t find the requested resource.

5. **500-599** - *Server Errors*: Issues on the server’s side.
   - Example: **500 Internal Server Error** - The server encountered an error processing the request.

## Key Codes to Remember

Here are the most common codes you’ll encounter and their meanings:

### Success Codes
- **200 OK**: The request was successful.
- **201 Created**: A new resource was created on the server.

### Redirection Codes
- **301 Moved Permanently**: The resource has permanently moved to a new URL.
- **302 Found**: Temporary redirect to a different URL.

### Client Error Codes
- **400 Bad Request**: There’s something wrong with the client’s request.
- **401 Not Authorized**: Authentication is required (e.g., login needed).
- **403 Forbidden**: You’re not allowed to access this resource.
- **404 Not Found**: The server couldn’t find the requested resource.

### Server Error Codes
- **500 Internal Server Error**: The server encountered an unexpected error.
- **503 Service Unavailable**: The server is down or too busy to handle the request.

## Summary
- **Remember the general purpose of each range**:
  - *1xx*: Informational
  - *2xx*: Success
  - *3xx*: Redirection
  - *4xx*: Client Errors
  - *5xx*: Server Errors
- **Familiarize with key codes** like 200, 301, 400, 401, 403, 404, 500.
- **Recognize codes when troubleshooting** to understand how the server handled the request.

For deeper issues or less common codes, you can always refer to documentation as needed