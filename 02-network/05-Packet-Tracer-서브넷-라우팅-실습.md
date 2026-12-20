# Packet Tracer 실습 | 라우터로 두 IPv4 서브넷 연결

2026-12-20 실습. Cisco 2911 라우터와 2960 스위치 두 대로 서로 다른 /24 서브넷을 연결했다. Ping 왕복을 확인하고, 라우터에 들어오고 나가는 동일한 ICMP 요청의 목적지 MAC과 목적지 IPv4를 비교했다.

## 1. 토폴로지와 주소 계획

```mermaid
flowchart LR
    A["PC0 · 192.168.0.1"] --- S0["Switch0"]
    S0 ---|"Gig0/0 · 192.168.0.254"| R["Router0 · Cisco 2911"]
    R ---|"Gig0/1 · 192.168.1.254"| S1["Switch1"]
    S1 --- B["PC1 · 192.168.1.2"]
```

| 장비 | IPv4 주소 | 마스크 | 기본 게이트웨이 |
| --- | --- | --- | --- |
| PC0 | `192.168.0.1` | `255.255.255.0` | `192.168.0.254` |
| Router0 왼쪽 Gig0/0 | `192.168.0.254` | `255.255.255.0` | 해당 없음 |
| Router0 오른쪽 Gig0/1 | `192.168.1.254` | `255.255.255.0` | 해당 없음 |
| PC1 | `192.168.1.2` | `255.255.255.0` | `192.168.1.254` |

케이블은 Copper Straight-Through를 사용했다. 왼쪽은 PC0 Fa0 ↔ Switch0 Fa0/1, Switch0 Fa0/24 ↔ Router0 Gig0/0으로 연결했다. 오른쪽은 Router0 Gig0/1 ↔ Switch1 Fa0/24, Switch1 Fa0/1 ↔ PC1 Fa0으로 연결했다. 스위치에서는 기본 L2 전달을 사용한다.

## 2. 설정과 검증 절차

Router0의 CLI에서 `enable`로 특권 모드에 진입한 뒤 아래를 실행한다. 인터페이스 번호는 라우터 쪽 케이블 끝의 라벨과 맞춰야 한다.

```text
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.0.254 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 192.168.1.254 255.255.255.0
 no shutdown
end
show ip interface brief
show ip route
```

`no shutdown`은 인터페이스를 관리상 활성화한다. `show ip interface brief`에서 두 인터페이스가 `up/up`인지 확인할 수 있다. `show ip route`에서는 정상 상태일 때 `192.168.0.0/24`와 `192.168.1.0/24`가 직접 연결 경로로 표시되는 것이 기대된다. 이 구성은 두 네트워크가 한 라우터에 직접 연결돼 있어 정적 경로나 동적 라우팅 프로토콜을 추가할 필요가 없다. 두 show 명령의 원본 출력은 실습 증거로 첨부하지 않았다.

각 PC의 **Desktop → IP Configuration → Static**에서 주소 표의 값을 지정한다. DNS는 IP 주소로 직접 Ping을 하므로 비워 둔다. 기본 게이트웨이는 일반적으로 목적지에 대한 더 구체적인 경로가 없을 때 쓰는 다음 홉이다. 각 PC는 자기 링크에서 ARP로 찾을 수 있는 라우터 포트의 주소를 사용한다. `.254`는 이 실습에서 선택한 값이다. 예를 들어 왼쪽 라우터를 `.1`로 바꾸려면 현재 `.1`을 쓰는 PC0의 주소도 변경해야 한다. 실무에서는 DHCP가 PC에 IP, 마스크와 게이트웨이를 배포하는 구성이 흔하다.

| 실행 위치 | 명령 | 검증 목적 |
| --- | --- | --- |
| PC0 | `ping 192.168.0.254` | 왼쪽 PC와 자기 게이트웨이 간 연결 |
| PC1 | `ping 192.168.1.254` | 오른쪽 PC와 자기 게이트웨이 간 연결 |
| PC0 | `ping 192.168.1.2` | 서로 다른 서브넷 간 ICMP 왕복 |

**관찰 결과**는 마지막 테스트의 성공이다. PC0에서 PC1의 응답을 받았으므로 Echo Request가 오른쪽 서브넷에 도착했고, PC1이 생성한 Echo Reply가 왼쪽 PC0까지 돌아왔다. 자기 게이트웨이로 보내는 두 테스트는 장애 격리를 위한 재현 절차다.

## 3. 패킷 전달 순서

1. PC0는 마스크와 라우팅 정보를 사용해 `192.168.1.2`가 자기 서브넷 밖임을 판단한다.
2. PC0는 필요하면 ARP로 왼쪽 게이트웨이 `192.168.0.254`의 MAC을 알아낸다. ARP 요청의 이더넷 목적지 MAC은 `FF:FF:FF:FF:FF:FF`이고 ARP 대상 IP는 `192.168.0.254`다. ARP 메시지는 Ethernet에 직접 실린다.
3. 첫 프레임의 목적지 MAC은 Router0의 왼쪽 포트 MAC이다. 안쪽 IPv4 패킷의 목적지 IP는 PC1의 `192.168.1.2`다.
4. Router0는 목적지 IP를 조회해 오른쪽 포트를 선택한다. 필요하면 오른쪽 링크에서 PC1을 ARP로 찾고, TTL을 1 감소시켜 새 이더넷 프레임으로 보낸다.
5. PC1은 Echo Reply를 새로 만들고, 자기 게이트웨이 `192.168.1.254`를 거쳐 PC0에 돌려보낸다.

**브로드캐스트 구분.** `192.168.0.255`는 `192.168.0.0/24`의 IPv4 브로드캐스트 주소이고, `FF:FF:FF:FF:FF:FF`는 Ethernet 브로드캐스트 MAC이다. ARP 요청에는 Ethernet 브로드캐스트 MAC이 들어가지만 IPv4 헤더는 없다. 라우터 양쪽의 ARP는 각각의 로컬 L2 구간에서 이루어진다.

## 4. Simulation에서 직접 비교한 결과

Simulation 필터에서 ICMP를 표시하고 PC0에서 PC1로 Ping을 시작한다. Capture/Forward로 이동한 뒤 `Last Device = Switch0`, `At Device = Router0`, `Type = ICMP`인 요청 이벤트를 연다. 같은 요청의 **Inbound PDU Details**와 **Outbound PDU Details**에서 Ethernet과 IPv4의 목적지 필드를 비교한다.

| 비교 항목 | Router0 Inbound | Router0 Outbound | 검증 범위 |
| --- | --- | --- | --- |
| Ethernet 목적지 MAC | Router0 왼쪽 포트의 MAC | PC1의 MAC | 실습에서 변경 확인 |
| IPv4 목적지 IP | `192.168.1.2` | `192.168.1.2` | 실습에서 유지 확인 |
| Ethernet 출발지 MAC | PC0의 MAC | Router0 오른쪽 포트의 MAC | 동작 원리 |
| IPv4 TTL | 라우터 도착 시 값 | 도착 시 값에서 1 감소 | 동작 원리 |

## 5. 장애 점검 순서

- **케이블 표시가 빨간색**이면 라우터 인터페이스 번호, 연결 상대, `no shutdown` 적용 여부를 확인한다.
- **자기 게이트웨이 Ping이 실패**하면 PC와 라우터 포트의 주소·마스크 및 같은 L2 구간의 연결을 확인한다.
- **양쪽 모두 자기 게이트웨이에는 도달하지만 PC 간 Ping이 실패**하면 양쪽 PC의 기본 게이트웨이와 라우터 경로를 확인하고, Simulation에서 요청과 응답이 어느 장비까지 진행되는지 살핀다.

[네트워크 색인](README.md) · [이전 실습: 같은 서브넷의 ARP·ICMP](04-Packet-Tracer-ARP-ICMP-실습.md) · [IP·서브넷·라우팅 개념](02-IP와-서브넷-라우팅.md)
