## Step 0 : Install library and build project

The Dokevi-Network use iocp tcp interface in windows platform. We provide visual studio project using cmake. If you build the project, you can get header files and static lib files. You have to link library to your project. 

## Step 1 : How to create connection class?

If you want to server, just you create dokevi-network server instance. 
But connection as game client is made inherited class in library.
You have to make your connection class using abstract connection class.

Look at the code below.

> This library code is always writed on Dokevi namespace.

```cpp
class NetworkClient abstract
{
protected:
	TCPSocket* _socket;

public:
	NetworkClient(TCPSocket* inSocket) : _socket(inSocket) {}
		
	const TCPSocket* GetSocket() { return _socket; }
	~NetworkClient();

	virtual void ConnectedHandler() = 0;
	virtual void DisconnectedHandler() = 0;
	virtual void PacketHandler(unsigned int inSize, void* inData) = 0;
};
```

> You can find member value by '_' prefix keyword. Every member values use '_' keyword.
> Also, function parameters alway use 'in' prefix keyword.

The NetworkClient is declared on NetworkClient header file. This class works like connection. When any client is connected to your server, The network thread create The NetworkClient class instance and call abstract ConnectedHandler function.
In the same way, DisconnectedHandler called. When your server is received packet, The NetworkClient process packet using your inherited handler.

You can make connection easier using NetworkClient interface. Also, the dokevi-server creates connections separately by port numbers. The server can handle many kinds of connection in parallel.

### Step 2 : How to launch server?

### Step 3 : How often does the worker thread locked?

### Step 4 : Introduce thread-safe interfaces and structures

### Step 5 : Write log using LogManager(spdlog) easier

### Step 6 : Using Custom exception handler and Create Minidump