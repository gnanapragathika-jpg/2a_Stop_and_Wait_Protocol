# 2a_Stop_and_Wait_Protocol
## AIM 
To write a python program to perform stop and wait protocol
## ALGORITHM
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program

## Program

## client
```
import socket 
s=socket.socket() 
s.bind(('localhost',8000))
s.listen(5) 
c,addr=s.accept() 
while True: 
    i=input("Enter a data: ") 
    c.send(i.encode()) 
    ack=c.recv(1024).decode() 
    if ack: 
        print(ack) 
        continue 
    else: 
        c.close() 
        break
```

## server
```
import socket 
s=socket.socket() 
s.connect(('localhost',8000)) 
while True: 
    print(s.recv(1024).decode()) 
    s.send("Acknowledgement Recived".encode())
```

## Output

## 1.client

<img width="1403" height="292" alt="image" src="https://github.com/user-attachments/assets/f042bc87-6ae7-446a-a995-942eac5ef49d" />

## 2.server

<img width="1468" height="196" alt="image" src="https://github.com/user-attachments/assets/de060dc2-deaa-4182-b394-4a07ff644366" />

## Result

Thus, python program to perform stop and wait protocol was successfully executed.
