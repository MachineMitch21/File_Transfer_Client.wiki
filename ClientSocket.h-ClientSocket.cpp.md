# **ClientSocket**

The Client socket goes through 5 steps of preparation.  Those five steps are all implemented within it's constructor:

    Client_Socket::Client_Socket(const char* serv_addr, const char* _port)
    {
	initWinsock();
	prep_socket();
	resolve_addr(serv_addr, _port);
	create_socket();
	connect_socket();
    }

Winsock initialion occurs within initWinsock().  We check to make sure Winsock dll version 2.2 is available and if it is not, then we print a message to the user saying it was not available and winsock initialization fails.

     void Client_Socket::initWinsock() {

	//Get winsock version 2.2
	mVersionRequested = MAKEWORD(2, 2);								
	err = WSAStartup(mVersionRequested, &wsaData);

	if (err != 0) {
		std::cout << "WSAStartup failed with error: " << err << std::endl;
	}
	else {
		if (LOBYTE(wsaData.wVersion) != 2 || HIBYTE(wsaData.wVersion) != 2) {
			std::cout << "Could not find a usable version of Winsock.dll!" << std::endl;
			WSACleanup();
		}
		else {
			std::cout << "Winsock 2.2 dll was located!" << std::endl;
		}
	}

     }

prepsocket would then initialize our socket values to zero and prepare the socket for use.

     void Client_Socket::prep_socket() {

	//Clear memory and setup socket type and protocol
	ZeroMemory(&hints, sizeof(hints));
	hints.ai_family = AF_UNSPEC;
	hints.ai_socktype = SOCK_STREAM;
	hints.ai_protocol = IPPROTO_TCP;
     }

resolve_addr then calls Winsock function getaddrinfo and passes the server address that needs to be connected to, the port on which the client is trying to connect, then the hints and result structs.  More documentation can be found at [msdn](https://msdn.microsoft.com/en-us/library/windows/desktop/ms738520(v=vs.85).aspx) about getaddrinfo.

    void Client_Socket::resolve_addr(const char* serv_addr, const char* _port) {
	//Check address validity
	iResult = getaddrinfo(serv_addr, _port, &hints, &result);
	if (iResult != 0) {
		std::cout << "Address Info failure: " << iResult << std::endl;
		WSACleanup();
	}
	else {
		std::cout << "--Address at " << serv_addr << " resolved--" << std::endl;
		ptr = result;
	}
    }



