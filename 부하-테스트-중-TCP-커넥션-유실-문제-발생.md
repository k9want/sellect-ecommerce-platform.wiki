# 💥 외부 서버 부하 테스트 중 발생한 장애 원인 분석 및 해결 기록

## 📌 상황

- **목적**: 쿠폰 락 테스트를 위해 외부 서버에 대량의 부하를 걸어 안정성을 확인하려 함
- **도구**: Ngrinder (에이전트 5개, Docker 기반), Spring Boot 서버
- **결과**
    - 로컬에서는 7500개 요청까지 정상 처리
    - 외부 서버에서는 요청의 80% 이상이 실패

## ❗ 문제

- **정상적으로 요청을 보냈음에도**, 외부 서버에서는 대부분의 요청이 응답을 받지 못하거나 실패
- Spring Actuator 기반 모니터링 결과:
    - 1000개의 요청을 보냈으나 Tomcat에서 수신한 요청은 단 **120개**
    - 즉, 서버가 요청을 처리하지 못한 것이 아닌, **애초에 받지도 못한 상태**

## 🔍 초기 원인 추정

1. **Spring Boot 내부 로직 문제**인가?
    - 테스트 결과, 모든 트랜잭션 및 락 처리 정상
2. **Ngrinder 부하 설정 문제**인가?
    - 병렬 처리 수 조절 등 다양한 설정을 실험했지만 재현 불가
3. **네트워크(Wi-Fi)** 문제인가?
    1. 공유기의 문제인가?

### 원인 탐색

1. 네트워크 문제 wire shark를 이용한 패킷분석
    1. 1000개의 동시 사용자의 요청을 보내 물리적 네트워크에 들어오는 TCP 패킷 1000개, 전송하는 TCP 패킷 1000개가 일치하는지 확인
        1. 실제로 컴퓨터로 들어오는 TCP패킷은 1000개
        2. 다만, 응답하는 TCP 패킷은 200개
2. OS에서 방화벽은 따로 설정을 하지 않음

→ WAS에서 문제가 있는것으로 판단

## 행동

- Tomcat 설정 조정:
    - accept-count 기본값 200에서 1000으로 수정.
- 수정 후 결과:
    - 외부 서버에서 요청이 정상적으로 처리됨.

## 왜 문제가 해결된걸까??

Tomcat의 NIO 커넥터 동작 방식을 파악해봄 ([자세한 내용은 이 글을 참고](https://github.com/2025whynot/sellect_server/wiki/%5BWHY%5D-Tomcat%EA%B3%BC-TCP-Backlog))

### 톰캣에서 어떻게 네트워크 요청을 받을까?

### 🔸 요청 처리 흐름 (NIO 기준)

1. 클라이언트가 서버에 요청을 보냄
2. 요청은 **OS의 TCP 대기열(TCP Backlog)** 에 잠시 저장됨
3. Tomcat nio connector Acceptor에서  `accept()` 호출을 통해 해당 연결을 수락
4. 그 이후에야 `max-threads` 설정에 따라 비즈니스 로직 수행

### **의문: 1000개 요청이 들어왔을 때, max-connections가 8192인데 왜 전부 수신하지 못했는가?**

- max-connections의 개념:
    - Tomcat이 동시에 유지할 수 있는 TCP 연결의 최대 수를 의미
    - 3-way handshake가 완료된 이후의 유지된 연결 수를 관리
    - 즉, accept() 호출 후 Tomcat이 관리하는 네트워크 연결을 의미함

그러나 accept() 호출 전, 네트워크 요청이 잠시 저장되는 OS의 TCP 대기열이 존재한다.

Tomcat 문서에 따르면, accept-count는 accept() 호출 전 OS에서 관리하는 대기열의 크기를 정의한다.


![image](https://github.com/user-attachments/assets/3ca2d3e1-923e-4980-ac8a-11bf711a3d18)
> 1. **운영체제**에서 제공하는 연결 대기의 크기는 acceptCount 속성에 의해 제어될 수 있다.
> 2. **OS Queue**가 가득 찬다면, 추가적인 연결 요청이 거절당하거나 시간초과가 날 수 있다.


- 결론적으로, accept-count가 200으로 설정되어 있어 200개를 초과하는 요청은 OS 대기열에서 처리되지 못하고 거부됨.
- 따라서 accept-count를 1000으로 증가시킨 후, 1000개 요청을 정상적으로 수신 가능

### TCP Backlog와 accept-count의 관계

- OS의 `somaxconn` (예: Linux 기본값 128)은 TCP 대기열 크기를 제한함
- 이 값이 낮으면 Tomcat 설정이 높더라도 의미 없음
- 따라서 **Tomcat의 `accept-count`와 OS의 `somaxconn`은 연동 고려해야 함**

아래는 네트워크 요청이 순간적으로 몰리는 경우를 도식화한 것 입니다.
![image](https://github.com/user-attachments/assets/2bb6cefe-0198-4feb-8a2a-5bbbe6eed034)
![image](https://github.com/user-attachments/assets/b5df2f1e-cb2c-4269-82be-066e534bce59)
> `tcp-backlog`의 사이즈보다 많은 요청이 몰리게 되어 os에서 나머지 요청을 거부함

<br>
<br>

## 결론
1. 5000명의 순간 사용자가 몰리면 TCP back-log와 accept-count 사이즈가 견디지 못하므로 os에서 나머지 요청은 거부한다.
2. 순간적으로 많은 사용자를 받기 위해서는 TCP back-log와 accept-count를 늘려야한다.

## 조치

서버의 tcp backlog 크기를 10000개의 요청을 받을 수 있도록 튜닝
```powershell
sudo sysctl -w kern.ipc.somaxconn=10000
```

tomcat `accept-count` 사이즈를 10000으로 튜닝
```yml
server:
  tomcat:
    accept-count: 10000
```


### Reference
- https://blog.cloudflare.com/ko-kr/syn-packet-handling-in-the-wild/
- https://tomcat.apache.org/tomcat-8.5-doc/config/http.html