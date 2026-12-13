# 💬 Smart-Chat — Terminal Chat (Client & Server)

Two-way chat over TCP sockets. Each side uses separate threads for sending and receiving, so both can talk at once. Type `off` to log out.

```bash
python Server.py     # terminal 1
python Client.py     # terminal 2
```

**Concepts:** TCP sockets · multithreading · graceful shutdown
**Tools:** Python · `socket` · `threading`

Next steps: multiple clients, usernames, message history.
