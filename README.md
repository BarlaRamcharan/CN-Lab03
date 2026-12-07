# CN Lab 03: UDP Client-Server

A simple UDP client-server program in Python. The client sends a message to the server over UDP, and the server replies that it received the message. Type `exit` to end the session.

## Files

| File | Description |
|------|-------------|
| `udp_server.py` | UDP server. Binds to `127.0.0.1:5001` and replies to every message. |
| `udp_client.py` | UDP client. Sends typed messages to the server and prints the reply. |

## How to Run

1. Start the server first:
   ```bash
   python udp_server.py
   ```
2. In a second terminal, run the client:
   ```bash
   python udp_client.py
   ```
3. Type a message and press Enter. Type `exit` to close the client and the server.

## Screenshots

### Client output
![Client output](screenshots/udp_client_output.png)

### Server output
![Server output](screenshots/udp_server_output.png)

## Concepts Used
- UDP sockets (`AF_INET`, `SOCK_DGRAM`)
- Connectionless communication (`sendto`, `recvfrom`)
- Client-server message exchange on a fixed port
