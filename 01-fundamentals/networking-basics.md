# Networking Fundamentals

## 1. Client and Server
- Client: A device or application that requests a service.
- Server: A system or application that provides a service.
- Example: Browser (client) requests a webpage from a web server.

## 2. IP Address
- Identifies a network interface on a network.
- Example: 192.168.1.10

## 3. Port
- Identifies a communication endpoint for an application or service.
- Example: HTTP uses port 80; HTTPS commonly uses port 443.

## 4. DNS
- Domain Name System translates domain names into IP addresses.
- Example: google.com resolves to an IP address.

## 5. Protocol
- A set of rules that systems follow to communicate.
- Examples: HTTP, HTTPS, TCP, UDP.

## 6. HTTP and HTTPS
- HTTP: Protocol used for web communication.
- HTTPS: HTTP secured using TLS encryption.

## 7. API
- An interface that allows applications to communicate.
- Example: Frontend calls a backend API to retrieve product data.

## 8. Request Flow
1. User enters a URL in a browser.
2. DNS resolves the domain to an IP address.
3. Client establishes a network connection.
4. Client sends an HTTP request.
5. Server processes the request.
6. Server returns an HTTP response.
7. Browser displays the result.

## DevOps Relevance
Understanding networking helps troubleshoot:
- DNS resolution failures
- Connection timeouts
- Connection refused errors
- Port connectivity issues
- API communication failures

## 9. Network Request Flow Diagram

```mermaid
flowchart TD
    A[User / Browser] --> B[DNS Lookup]
    B --> C[Server IP Address]
    C --> D[TCP Connection]
    D --> E[HTTPS Request]
    E --> F[Web Server]
    F --> G[Backend Application]
    G --> H[HTTP Response]
    H --> A
```

### Flow Explanation
1. Browser asks DNS to resolve the domain.
2. DNS returns the server IP address.
3. Client establishes a TCP connection.
4. Client sends an HTTPS request.
5. Web server passes the request to the backend.
6. Backend processes the request and returns a response.
