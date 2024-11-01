When a device connects to a network, it can automatically obtain an IP address using **DHCP (Dynamic Host Configuration Protocol)**. The DHCP process follows four main steps, commonly known as **DORA**:

## 1. DHCP Discover
- **Purpose**: The device needs an IP address, so it sends a **Discover** message to locate any DHCP servers on the network.
- **Action**: This message is broadcast to all devices, asking, “Is there a DHCP server available?”

## 2. DHCP Offer
- **Purpose**: A DHCP server responds to the Discover message.
- **Action**: The server sends an **Offer** message back to the device with an available IP address and other network configuration details.

## 3. DHCP Request
- **Purpose**: The device confirms that it wants to use the offered IP address.
- **Action**: The device sends a **Request** message to the DHCP server to accept the offered IP address.

## 4. DHCP Acknowledge (ACK)
- **Purpose**: The DHCP server finalizes the IP assignment.
- **Action**: The server sends an **Acknowledge (ACK)** message, confirming that the device can now use the IP address. The device is now ready to communicate on the network.

---

### Summary of DORA
- **D**iscover: Device asks for an IP.
- **O**ffer: Server offers an IP.
- **R**equest: Device requests the IP.
- **A**cknowledge: Server confirms the assignment.

The DORA process allows devices to join networks quickly and automatically, without needing manual IP configuration.