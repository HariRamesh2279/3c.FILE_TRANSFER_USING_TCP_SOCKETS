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
~~~
import socket
import webbrowser
from pathlib import Path

s = socket.socket()
s.connect(("localhost", 1234))

request = "GET / HTTP/1.1\r\nHost: localhost:1234\r\n\r\n"
s.sendall(request.encode())

data = b""
while True:
    part = s.recv(4096)
    if not part:
        break
    data += part

s.close()

# Separate the HTML content from the HTTP headers.
webpage = data.split(b"\r\n\r\n", 1)[1]

# Save the page and open it in the default browser.
filename = Path("download.html").resolve()
filename.write_bytes(webpage)
print("Webpage downloaded successfully!")
print("Saved as:", filename)

webbrowser.open(filename.as_uri())
~~~
~~~
import socket

s = socket.socket()
s.bind(("localhost", 1234))
s.listen(1)

print("Server is waiting for client...")
conn, addr = s.accept()
print("Client connected:", addr)

request = conn.recv(1024).decode()
print("Request:", request)

with open("index.html", "rb") as f:
    webpage = f.read()

response = (
    b"HTTP/1.1 200 OK\r\n"
    b"Content-Type: text/html\r\n"
    b"Content-Length: " + str(len(webpage)).encode()
    + b"\r\nConnection: close\r\n\r\n"
    + webpage
)

conn.sendall(response)
print("Webpage sent successfully!")

conn.close()
s.close()
~~~
## OUPUT
<img width="1650" height="992" alt="image" src="https://github.com/user-attachments/assets/84d341b3-1073-43cf-9cda-74e311a7feb2" />

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
