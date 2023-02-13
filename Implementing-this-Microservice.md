# REQUIREMENTS TO USE:
This program uses PyZMQ, instructions for installing PyZMQ can be found at: https://zeromq.org/get-started/?language=python#

# CONNECTING TO THE SERVER:
Including the following at the top of your code to connect to the server through sockets:

print("Connecting to server…")

socket = context.socket(zmq.REQ)

socket.connect("tcp://localhost:5555")

# REQUESTING DATA
***
:
This program saves data that is sent to it into an array until that data is requested back.
Data sent to the server must be sent as bytes, to convert strings to bytes and send it to the server there are two options:

   OPTION A:
   socket.send(('-6.9').encode('ASCII'))

   OPTION B:
   socket.send(b"1+4/2-9")

After equation and result data has been sent to the server and the server has successfully saved the data to an array, a request can be made to return the last equation and result added to the array (pop the stack). When this is done the data will be sent back as a JSON.

Similarly to above, this can implemented in two ways:

  OPTION A:
  socket.send(('POP').encode('ASCII'))

  OPTION B:
  socket.send(b"POP")

# RECEIVING DATA:
When the server responds to the request, the response will be sent back as a JSON. 

res = socket.recv_json()
print(res)

Example Output: {"equation": "7 + 4 * 3", "result": "19"}

If the array is empty the response JSON will be {"equation": "empty", "result": "empty"}

When you send data to the server to be placed in the array, the server will respond back with 'b"Result added to the stack"'. You don't need to decode this unless you would like to print it out as a string. 

An example of a full call to the program is as follows:

socket.send('7 + 4 * 3'.encode('ASCII'))

res = socket.recv()

socket.send('19'.encode('ASCII'))

res = socket.recv()

or...

socket.send(b"POP")

res = socket.recv_json()
