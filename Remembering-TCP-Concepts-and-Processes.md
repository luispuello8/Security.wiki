# Remembering TCP Concepts and Processes

## 1. TCP’s Key Idea: "Total Control Protocol"
   - Think of **TCP** as the **"Total Control Protocol"** to remind yourself that TCP ensures data **arrives accurately** and **in order**.
   - **Key takeaway**: TCP is **reliable but slower** due to the extra steps for data checks and control.

## 2. Layers of TCP/IP Model
   - Use the mnemonic: **"All Turtles In Nightcaps"** to remember the four layers of the TCP/IP model:
     - **A**pplication
     - **T**ransport
     - **I**nternet
     - **N**etwork Interface

## 3. Three-Way Handshake Mnemonic: "SYN-chronize and ACK-knowledge"
   - TCP sets up connections using the **Three-Way Handshake**. The order of messages is:
     1. **SYN**: The client starts and **SYN**chronizes with the server.
     2. **SYN/ACK**: The server **ACK**nowledges the request and synchronizes back.
     3. **ACK**: The client confirms with an **ACK** message.
   - Mnemonic: **"SYN-chronize and ACK-knowledge"** – helps remember the order **SYN -> SYN/ACK -> ACK**.

## 4. Closing Connection: Think "FIN-ished"
   - **FIN**: To close a TCP connection, think **FIN = Finished**.
   - The connection ends by exchanging **FIN** packets with an **ACK** for confirmation.
   - **RST (Reset)**: Abruptly ends a connection if there’s an error or issue.
   - Remember: **"FIN-ished is polite, RST is abrupt."**

## 5. Important TCP Headers
   - Use the phrase **"Some Dogs Sometimes Dance Fancy"** to recall key TCP headers:
     - **S**ource Port
     - **D**estination Port
     - **S**ource IP
     - **D**estination IP
     - **F**lags (e.g., SYN, ACK, FIN)

## Quick Recap of TCP Processes

1. **Three-Way Handshake**: **SYN -> SYN/ACK -> ACK**
   - Connects devices and sets up reliable data transfer.

2. **Data Transfer with Sequence Numbers**:
   - Data is sent in small pieces (packets), each with a sequence number to ensure correct order.

3. **Closing Connection**: **FIN -> ACK**
   - Gracefully ends the session. **FIN** means "finished," while **RST** means "reset" and abruptly ends the connection.
