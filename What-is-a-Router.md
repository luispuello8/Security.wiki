 What is a Router?
- **Purpose**: A router connects different networks and passes data between them. This process of directing data from one network to another is called **routing**.
- **Routing**: Routing involves creating paths so data can move successfully across networks. Routers decide the best path based on:
  - Shortest distance
  - Most reliable route
  - Fastest connection medium (e.g., copper or fiber)

- **OSI Layer**: Routers operate at **Layer 3** of the OSI model (Network Layer).
- **Configuration**: Routers have an interface (like a web page or console) that lets administrators set up rules, such as **port forwarding** and **firewalling**.

> **Key Point**: Routers are dedicated to connecting networks, unlike switches, which primarily connect devices within a single network.

### Example Path Selection
Imagine Computer A’s network and Computer B’s network are connected by two routers. The router will choose the best path based on criteria like distance, reliability, and speed.

---

## What is a Switch?
- **Purpose**: A switch is a network device that connects multiple devices within the same network, like computers, printers, and phones, using **Ethernet cables**.
- **Device Support**: Switches can connect 3 to 63 devices, depending on the model.

### OSI Layers
- **Layer 2 Switches**:
  - Operate at **Layer 2** (Data Link Layer) and forward **frames** (data units without IP information) based on **MAC addresses**.
  - **Key Point**: Layer 2 switches do not route data between different networks; they only direct frames within the same network.

- **Layer 3 Switches**:
  - Operate at **Layer 3** (Network Layer) and can perform some routing functions, similar to routers.
  - They forward frames to devices within the network (like Layer 2 switches) and **route packets** to other networks using **IP addresses**.

### VLAN (Virtual Local Area Network)
- **Purpose**: VLANs allow specific devices within a network to be virtually separated while still connected to the same switch.
- **Example**: In an office, the **Sales Department** and **Accounting Department** could be on separate VLANs. This setup allows them to share an internet connection but prevents them from communicating directly with each other, adding a layer of security.

---

## Summary Table

| Device          | OSI Layer      | Function                                      | Key Points                                                  |
|-----------------|----------------|-----------------------------------------------|-------------------------------------------------------------|
| **Router**      | Layer 3        | Connects different networks and directs data  | Routes data between networks; chooses optimal paths         |
| **Layer 2 Switch** | Layer 2    | Connects devices within a single network       | Uses MAC addresses to forward frames within the network     |
| **Layer 3 Switch** | Layer 3    | Connects devices and routes between networks   | Forwards frames within the network and routes packets       |
| **VLAN**        | Layer 2 / 3    | Creates virtual network segments within a network | Allows network segmentation for added security              |

This summary explains the functions and differences between routers, Layer 2 switches, Layer 3 switches, and VLANs.
```

This Markdown version provides a structured overview of routers, switches, and VLANs, making it easier to understand each concept's purpose, function, and OSI layer.