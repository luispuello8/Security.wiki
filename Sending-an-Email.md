# OSI Model Example: Sending an Email

Let’s walk through the OSI model layers with a real-world example: **sending an email**. Each layer adds information and processes the data differently as it travels from sender to receiver.

---

## OSI Model Layers and Example Walkthrough

| OSI Layer            | Layer Number | Role in Sending an Email | Example Process                         |
|----------------------|--------------|---------------------------|-----------------------------------------|
| **Application Layer**    | Layer 7      | User interacts with the application.   | You type an email and hit “Send.”       |
| **Presentation Layer**   | Layer 6      | Data is formatted and encrypted if needed. | The email text is formatted for sending. |
| **Session Layer**        | Layer 5      | Manages and establishes a session between devices. | Establishes a session with the recipient’s email server. |
| **Transport Layer**      | Layer 4      | Data is broken into packets and error-checked. | Breaks the email into packets for sending. |
| **Network Layer**        | Layer 3      | Finds the best path for data to travel. | Chooses the route from your device to the server. |
| **Data Link Layer**      | Layer 2      | Adds MAC addresses for local network delivery. | Adds local address to reach the next network device. |
| **Physical Layer**       | Layer 1      | Sends data as electrical or radio signals. | Data is sent as signals through cables or Wi-Fi. |

---

## OSI Model Visualization Diagram

Below is a visual representation of how each layer processes data in the OSI model when sending an email.

```plaintext
             +--------------------------+
             |     Application Layer    |
             |--------------------------|
             | You type and send email. |
             +--------------------------+
                         ↓
             +--------------------------+
             |    Presentation Layer    |
             |--------------------------|
             | Formats data for the app |
             +--------------------------+
                         ↓
             +--------------------------+
             |      Session Layer       |
             |--------------------------|
             | Sets up connection to    |
             | recipient’s email server |
             +--------------------------+
                         ↓
             +--------------------------+
             |     Transport Layer      |
             |--------------------------|
             | Splits data into packets |
             +--------------------------+
                         ↓
             +--------------------------+
             |     Network Layer        |
             |--------------------------|
             | Determines route for     |
             | packets                  |
             +--------------------------+
                         ↓
             +--------------------------+
             |    Data Link Layer       |
             |--------------------------|
             | Adds MAC addresses for   |
             | local network delivery   |
             +--------------------------+
                         ↓
             +--------------------------+
             |    Physical Layer        |
             |--------------------------|
             | Sends data as signals    |
             +--------------------------+
