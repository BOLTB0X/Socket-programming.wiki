Winsock2

*Winsock2 이란?
   -Window Socket API의 줄인 말로 네트워크 프로그램을 위한 라이브러리

   -사용하기 위해서는 ws2_32.dll파일을 사용 설정해야 하며 WASAStartup() 함수 등을 통해 환경 설정을 진행해야 함


*Winsock2 함수

   WSAStartup(원속버전, WSA 데이터 변수)
    -사용할 Winsock의 버전 설정, 관련 설정 정보를 받기 위해 WSA 데이터 변수를 넣어둠

    WSACleanup()
     -Winsock을 더 이상 사용하지 않음을 설정 
