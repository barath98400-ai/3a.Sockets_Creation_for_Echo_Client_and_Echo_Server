# 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
# AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM

client.py
```
import socket 
s=socket.socket() 
s.connect(('localhost',8001)) 
while True: 
    msg=input("Client > ") 
    s.send(msg.encode()) 
    print("Server > ",s.recv(1024).decode())
```
server.py
```
import socket 
s=socket.socket() 
s.bind(('localhost',8001)) 
s.listen(5) 
c,addr=s.accept() 
while True: 
    ClientMessage=c.recv(1024).decode() 
    c.send(ClientMessage.encode())
```

<img width="1920" height="1080" alt="594647648-db65084a-4c59-46f1-be5c-909795c41eee" src="https://github.com/user-attachments/assets/da60bdbc-16ce-495d-8d97-f38aa469c9f4" />

## OUTPUT


<img width="1103" height="375" alt="594647730-428340a4-464d-40b8-b0d5-007c876bf6b5" src="https://github.com/user-attachments/assets/a9594bcb-9f60-425f-a575-95479adf3ca9" />

## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
