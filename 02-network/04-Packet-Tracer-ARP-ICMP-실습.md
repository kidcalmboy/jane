# Packet Tracer 실습 | 같은 서브넷의 ARP·ICMP·Ethernet

2026-12-20 실습. 두 PC를 Cisco 2960 L2 스위치에 연결해 통신을 확인하고, PC의 ARP 캐시와 스위치의 MAC 주소 테이블을 비교했다. Simulation 모드에서는 ARP 요청과 응답의 이동 순서와 ICMP Echo Request의 캡슐화를 확인했다. PC1을 다른 서브넷으로 옮겨 장애를 재현한 뒤 주소를 복구했다.

## 1. 구성과 IP 설정

```mermaid
flowchart LR
    A["PC0 · 192.168.0.1/24"] ---|"Fa0/1"| S["Switch0 · Cisco 2960"]
    S ---|"Fa0/2"| B["PC1 · 192.168.0.2/24"]
```

| 장비 | IPv4 주소 | 서브넷 마스크 | 연결 |
| --- | --- | --- | --- |
| PC0 | `192.168.0.1` | `255.255.255.0` | PC FastEthernet0 ↔ Switch0 Fa0/1 |
| PC1 | `192.168.0.2` | `255.255.255.0` | PC FastEthernet0 ↔ Switch0 Fa0/2 |

1. PC 두 대와 2960 스위치 한 대를 배치한다.
2. 각 PC의 FastEthernet0을 표의 스위치 포트에 Copper Straight-Through 케이블로 연결한다.
3. PC마다 **Desktop → IP Configuration → Static**에서 주소와 마스크를 입력한다.
4. 링크가 올라오면 PC0의 **Desktop → Command Prompt**에서 아래 명령을 실행한다.

```text
ping 192.168.0.2
arp -a
```

두 주소에 /24 마스크를 적용하면 네트워크 주소는 모두 `192.168.0.0`이다. 기본 게이트웨이는 비워 둬도 된다. 두 PC가 같은 L2 영역에 있으므로 PC0은 PC1의 MAC을 직접 알아내 전송한다. Switch0의 관리 IP도 이 트래픽을 중계하는 데 필요하지 않다.

## 2. 실습에서 확인한 결과

| 확인 위치 | 관찰 결과 | 해석 |
| --- | --- | --- |
| PC0의 `ping 192.168.0.2` | 응답 성공 | 실습 시점에 PC1과 ICMP 왕복 통신이 가능했다. |
| PC0의 `arp -a` | `192.168.0.2 → 000b.be2d.068c`, `dynamic` | PC0이 PC1의 IPv4 주소에 대응하는 MAC을 동적으로 학습했다. |
| Switch0의 `show mac address-table` | 두 PC의 MAC 학습. `000b.be2d.068c`는 `Fa0/2` | PC1이 보낸 프레임의 출발지 MAC과 수신 포트가 연결된다. |
| Simulation의 ICMP PDU | Ethernet과 IPv4의 목적지 필드를 구별했고, ICMP `Type 0x08`, `Code 0x00`을 확인했다. | `0x08`은 십진수 8로 Echo Request를 뜻한다. |

Switch0에서는 **CLI** 탭을 열고 다음을 실행한다. PC0에서 본 PC1의 MAC으로 스위치 출력의 포트를 찾으면 두 테이블을 연결해 읽을 수 있다. 새 토폴로지에서 PC를 만들면 MAC 값이 달라질 수 있다.

```text
Switch> enable
Switch# show mac address-table
```

## 3. PC0이 PC1을 찾아가는 과정

1. **경로 판단.** PC0은 목적지 IPv4가 자신의 /24에 속한다고 판단한다. Ethernet으로 전송하려면 이 링크에서 받을 상대의 MAC 주소가 필요하다.
2. **ARP Request.** 캐시에 PC1의 MAC이 없으면 PC0은 Ethernet 목적지 MAC을 `ff:ff:ff:ff:ff:ff`로 놓고 “192.168.0.2를 가진 장비의 MAC은 무엇인가?”를 묻는다. 요청 안에 대상 IPv4가 들어 있다. ARP 메시지는 Ethernet에 직접 실린다.
3. **스위치 학습과 브로드캐스트 전달.** Switch0은 요청 프레임이 들어온 Fa0/1에서 **출발지 MAC**을 학습한다. 브로드캐스트 프레임은 수신 포트를 제외한 같은 VLAN의 전달 가능 포트로 보낸다.
4. **ARP Reply.** PC1은 자신의 MAC을 담아 일반적으로 PC0에 유니캐스트로 답한다. Switch0은 응답을 받은 Fa0/2에서 PC1의 출발지 MAC을 학습하고, PC0의 MAC에 대응하는 포트로 응답을 전달한다.
5. **ICMP 왕복.** PC0은 알아낸 MAC을 목적지로 삼아 Echo Request를 보낸다. PC1은 출발지·목적지 방향이 뒤바뀐 Echo Reply(Type 0, Code 0)를 돌려준다. Echo Reply는 별도의 응답 메시지다.

| 표 | 보유 장비 | 답하는 질문 | 확인 명령 |
| --- | --- | --- | --- |
| ARP 캐시 | PC0 | 이 링크에서 `192.168.0.2`로 보내려면 어느 MAC을 써야 하는가? | `arp -a` |
| MAC 주소 테이블 | Switch0 | 이 VLAN에서 `000b.be2d.068c`를 향하는 프레임을 어느 포트로 내보내는가? | `show mac address-table` |

스위치는 출발지 MAC으로 학습하고 목적지 MAC으로 전달 방향을 고른다. 목적지 MAC이 미학습 상태인 유니캐스트도 같은 VLAN의 전달 가능 포트에 플러딩될 수 있다. 이때 프레임에 적힌 목적지 MAC은 원래의 유니캐스트 주소를 유지한다.

## 4. Simulation과 PDU 화면 읽는 법

1. **Simulation** 모드로 바꾸고 이벤트 필터에서 **ARP**와 **ICMP**를 표시한다.
2. PC0에서 PC1로 **Add Simple PDU**를 보내거나 PC0에서 다시 ping을 실행한다.
3. **Capture/Forward**로 한 단계씩 진행하며 이벤트 목록의 장비와 프로토콜을 확인한다. 이미 ARP 캐시가 채워져 있으면 ICMP부터 보일 수 있다. ARP부터 재현하려면 주소를 학습하기 전 상태의 토폴로지에서 시작한다.
4. 이벤트의 봉투를 열고 **OSI Model**에서 선택한 장비의 처리 과정을 읽는다. **Inbound PDU Details**는 그 장비가 받은 내용, **Outbound PDU Details**는 내보낸 내용을 보여 준다. 송신·수신·중계 여부에 따라 표시되는 탭이 달라진다.
5. Switch0의 ICMP 중계 이벤트에서는 수신 포트 Fa0/1과 송신 포트 Fa0/2를 비교한다. 같은 L2 구간의 단순 유니캐스트 중계에서는 선택한 포트가 바뀌어도 프레임의 출발지·목적지 MAC과 내부 IPv4 출발지·목적지는 유지된다.

**PDU(Protocol Data Unit)**는 각 계층이 처리하는 데이터 단위다. 이 실습에서 한 Echo Request의 구조는 **Ethernet 프레임 → IPv4 패킷 → ICMP 메시지** 순으로 중첩된다. PDU Details의 **PDU Formats**는 그 데이터의 헤더 필드와 배치를 보여 준다. 위쪽의 비트 눈금으로 필드 폭을 읽을 수 있다. ICMP의 Type과 Code는 각각 8비트이며, Echo 메시지의 Identifier와 Sequence Number는 요청과 응답을 대응시키는 데 쓰인다.

| 화면의 구역 | Echo Request에서 확인할 필드 | 의미 |
| --- | --- | --- |
| Ethernet | 출발지 MAC = PC0, 목적지 MAC = PC1 | 현재 L2 구간에서 프레임을 주고받는 주소 |
| IPv4 | 출발지 `192.168.0.1`, 목적지 `192.168.0.2`, Protocol 1 | IP의 송수신 주소와 내부의 ICMP 식별 |
| ICMP | Type `0x08`, Code `0x00` | Echo Request와 해당 메시지 코드 |

ICMP는 IPv4 안에 직접 실리므로 이 헤더에는 TCP·UDP 포트가 없다. 스위치의 **Inbound/Outbound**는 관찰 중인 장비를 기준으로 한 방향이다. ICMP의 **Request/Reply**는 메시지의 종류다. 같은 Echo Request도 Switch0에서는 Inbound와 Outbound로 각각 관찰할 수 있다.

## 5. ARP·ICMP 이벤트 관찰 기록

PC0에서 `arp -a`로 캐시를 확인한다. 이전 Ping의 항목이 남아 있으면 PC0에서 `arp -d`를 실행하고 `arp -a`로 `192.168.0.2` 항목이 사라졌는지 확인한다. Simulation에서 ARP·ICMP를 표시하고 다시 Ping을 실행한다.

아래 시각과 장비는 실습에서 캡처한 Event List에서 옮겼다. 시각은 시뮬레이터 표시값이다.

| 시간(초) | Type | 장비 또는 이동 | 해석 |
| --- | --- | --- | --- |
| 0.000 | ICMP | PC0 | Ping 요청 생성 이벤트 |
| 0.000 | ARP | PC0 | PC1의 MAC 주소를 구하기 위한 ARP 요청 생성 |
| 0.001 → 0.002 | ARP | PC0 → Switch0 → PC1 | ARP 요청 전달 |
| 0.003 → 0.004 | ARP | PC1 → Switch0 → PC0 | ARP 응답 반환 |
| 0.004 | ICMP | PC0 | ARP 응답 이후 PC0에서 ICMP 처리 재개 |

Event List에서 최초 ICMP 행의 `Last Device`가 비어 있고 `At Device`가 `PC0`였다. 이 행은 PC0 내부 이벤트이며 스위치 도착을 의미하지 않는다. 요청이 실제로 링크를 건넜는지는 `Type = ICMP`, `Last Device = PC0`, `At Device = Switch0`인 행으로 확인한다. 위 캡처의 관측 범위는 PC0에서 ICMP 처리가 재개된 시점까지다.

Ping 명령은 ICMP Echo Request를 보내고 Echo Reply의 수신 여부와 왕복 시간(RTT)을 확인한다. 이 실습에서는 요청이 4개 생성됐다. 각 요청은 독립적인 시험이며 TCP 연결 수립이나 중복 ACK와 관련이 없다. `Request timed out`은 해당 요청에 제한 시간 내 응답이 돌아오지 않았다는 명령창 표시다.

## 6. 서브넷 불일치 장애 재현과 복구

| 단계 | PC1 IPv4 설정 | PC0에서 실행한 명령 | 관찰 결과 |
| --- | --- | --- | --- |
| 정상 기준 | `192.168.0.2/24` | `ping 192.168.0.2` | Ping 응답 확인 |
| 장애 재현 | `192.168.1.2/24` | `ping 192.168.1.2` | `Request timed out` 4회 확인 |
| 복구 | `192.168.0.2/24` | `ping 192.168.0.2` | 복구 후 ARP 요청·응답과 후속 ICMP 이벤트를 Simulation에서 확인 |

PC0는 `192.168.0.1/24`를 유지했다. 장애 상태에서는 PC1이 `192.168.1.0/24`에 있고 기본 게이트웨이는 비어 있었다. 케이블과 스위치 연결을 유지했으므로 물리 연결과 별개로 PC0에서 원격 서브넷으로 보낼 경로가 없는 상태를 재현했다. 장애 원인을 좁힐 때는 링크 상태를 본 뒤 양쪽 IP·마스크와 게이트웨이를 확인한다. 타임아웃 문구만으로 장애 원인이 확정되지는 않는다.

## 7. 연결이 안 될 때 점검 순서

| 증상 | 확인할 항목 |
| --- | --- |
| 링크가 올라오지 않는다 | PC와 스위치의 연결 포트, 케이블, 링크 표시 상태를 확인한다. |
| ARP Reply가 보이지 않는다 | 상대 IPv4와 마스크, NIC 연결, 두 포트가 같은 VLAN에 있는지 확인한다. Simulation 필터에 ARP가 표시되는지도 본다. |
| ARP 항목은 있는데 ping이 실패한다 | 캐시의 MAC이 기대한 장비와 일치하는지 보고, Echo Request 도착과 Echo Reply 생성·반환 중 어디까지 진행되는지 확인한다. |
| ARP 이벤트 없이 ping은 성공한다 | 이미 학습된 ARP 항목이 있는지 `arp -a`로 확인한다. |

실습은 PC 두 대와 단일 L2 스위치로 진행했다. 라우터를 통한 서브넷 간 통신은 후속 실습 범위다.

[네트워크 색인](README.md) · [Ethernet·ARP·L2 스위치 개념](03-Ethernet과-ARP-L2스위치-VLAN.md) · [Cisco Packet Tracer PDU 화면 안내](https://tutorials.ptnetacad.net/help/default/mode_simulation_PDUinfo.htm)
