Understanding Port Forwarding

**Port forwarding** is a technique that allows devices outside of a local network (such as computers on the internet) to connect to specific applications or services within that network. It enables access to services (like web servers) on a local device from anywhere, not just from within the same network.

## Why Port Forwarding is Needed

By default, devices on a private network (like a home or office network) can only communicate with each other. This setup creates a barrier (often called a **firewall**) that prevents external access to services on the network, enhancing security but blocking outside access to local services.

### Example Scenario:
- Imagine a web server running on a computer within a private network with the IP address **192.168.1.10** and listening on **port 80**.
- Normally, only other devices on the same network can access this web server (e.g., computers with IPs like 192.168.1.5).
- This setup is known as an **intranet**, where only local devices can connect to the server.

## How Port Forwarding Works

With port forwarding:
1. The **router** is configured to open a specific port to the outside world.
2. The router is set to **forward incoming requests** on that port to the internal device (in this case, the server with IP 192.168.1.10).
3. Now, anyone on the internet can access the web server by connecting to the router’s public IP address on the specified port.

### Example:
- The router’s public IP address is **203.0.113.5**.
- Port forwarding is set up to forward any traffic arriving at **port 80** on the public IP (203.0.113.5:80) to the internal web server (192.168.1.10:80).
- Now, someone can enter **http://203.0.113.5** in a browser from anywhere, and they will be directed to the web server on your local network.

## Summary

**Port forwarding** extends access to specific services on a private network by allowing external devices to connect through the router. It’s commonly used for:
- Web servers
- Online gaming
- Remote desktop applications
- Any service that should be accessible from outside the local network