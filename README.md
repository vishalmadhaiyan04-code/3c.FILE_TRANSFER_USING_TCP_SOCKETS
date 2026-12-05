# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM
# SERVER PROGRAM:
```
import socket
port=12345
s=socket.socket()
host=socket.gethostname()
s.bind((host,port))
s.listen(5)
while True:
    conn,addr=s.accept()
    data=conn.recv(1024)
    print('Server received', repr(data))
    filename='mytext.txt'
    f=open(filename,'rb')
    l=f.read(1024)
    while (l):
        conn.send(l)
        print('Sent',repr(l))
        l=f.read(1024)
    f.close()
    print('Done sending')
    conn.send("Thank you for connecting".encode())
    conn.close()
```
# CLIENT PROGRAM:
```
import socket
s=socket.socket()
host=socket.gethostname()
port=12345
s.connect((host,port))
s.send(b'Hello, server!')
with open('received_file.txt', 'wb') as f:
    while True:
        print('Receiving data...')
        data = s.recv(1024)
        print('Data=%s', (data))
        if not data:
            break
        f.write(data)
f.close()
print('Successfully received the file')
s.close()
print('Connection closed')
```

## OUPUT
<img width="975" height="985" alt="image" src="https://github.com/user-attachments/assets/8cb58da3-07fa-42e7-9b7e-b93748ccc6e0" />

<img width="975" height="985" alt="image" src="https://github.com/user-attachments/assets/e89e7fda-15f8-473a-bbb2-2a483b14a520" />

<img width="1487" height="1032" alt="image" src="https://github.com/user-attachments/assets/c64b6e38-beb6-403a-b5d0-2b41424dce34" />

<img width="1456" height="1017" alt="image" src="https://github.com/user-attachments/assets/335ab561-c015-43d7-a580-49370cb212a6" />

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
