

### Итоговая схема

![Топология площадки DC1](./map.png)

---
Перед началом работ, сбрасываем конфигурации на всех хостах:
Создаем пустой файл конфига:
```bash touch /mnt/flash/clean.cfg```
Производим замену текущего конфига нашим пустым файлом
```configure replace flash:clean.cfg```

### 1. Схема адресации NET (IS-IS Area `49.0001`, System ID из `Loopback0`)

6-байтный **System ID (`xxxx.xxxx.xxxx`)** формируется из IPv4-адреса `Loopback0` (каждый октет дополняется ведущими нулями до 3 цифр и разбивается на три группы по 4 цифры), а символьное имя устройства передаётся в LSP через расширение Dynamic Hostname (`is-hostname`, TLV 137):

| Девайс | `hostname` / `is-hostname` | `Loopback0` (Router-ID) | System ID | Полный NET (`Area 49.0001`) |
| :--- | :--- | :--- | :--- | :--- |
| **Spine-1** | `ost-spine-1` | `10.1.0.1/32` | `0100.0100.0001` | `49.0001.0100.0100.0001.00` |
| **Spine-2** | `ost-spine-2` | `10.1.0.2/32` | `0100.0100.0002` | `49.0001.0100.0100.0002.00` |
| **Leaf-1** | `ost-leaf-1` | `10.1.0.17/32` | `0100.0100.0017` | `49.0001.0100.0100.0017.00` |
| **Leaf-2** | `ost-leaf-2` | `10.1.0.18/32` | `0100.0100.0018` | `49.0001.0100.0100.0018.00` |
| **Leaf-3** | `ost-leaf-3` | `10.1.0.19/32` | `0100.0100.0019` | `49.0001.0100.0100.0019.00` |

---

### 2. Таблица настройки интерфейсов Underlay (Площадка 1: `10.1.0.0/16`)

| Девайс | Интерфейс | Назначение / Сосед | IP-адрес / Маска | Параметры L3, IS-IS и BFD (Arista EOS) |
| :--- | :--- | :--- | :--- | :--- |
| **Spine-1** | `Loopback0` | Router-ID | `10.1.0.1/32` | `isis enable 1`, `isis passive` |
| **Spine-1** | `Ethernet1` | P2P → **Leaf-1** | `10.1.8.0/31` | `no switchport`, `mtu 9100`, `isis enable 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Spine-1** | `Ethernet2` | P2P → **Leaf-2** | `10.1.8.2/31` | `no switchport`, `mtu 9100`, `isis enable 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Spine-1** | `Ethernet3` | P2P → **Leaf-3** | `10.1.8.4/31` | `no switchport`, `mtu 9100`, `isis enable 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Spine-2** | `Loopback0` | Router-ID | `10.1.0.2/32` | `isis enable 1`, `isis passive` |
| **Spine-2** | `Ethernet1` | P2P → **Leaf-1** | `10.1.9.0/31` | `no switchport`, `mtu 9100`, `isis enable 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Spine-2** | `Ethernet2` | P2P → **Leaf-2** | `10.1.9.2/31` | `no switchport`, `mtu 9100`, `isis enacble 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Spine-2** | `Ethernet3` | P2P → **Leaf-3** | `10.1.9.4/31` | `no switchport`, `mtu 9100`, `isis enable 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-1** | `Loopback0` | Router-ID | `10.1.0.17/32` | `isis enable 1`, `isis passive` |
| **Leaf-1** | `Loopback1` | VTEP Source | `10.1.1.17/32` | `isis enable 1`, `isis passive` |
| **Leaf-1** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.1/31` | `no switchport`, `mtu 9100`, `isis enable 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-1** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.1/31` | `no switchport`, `mtu 9100`, `isis enable 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-2** | `Loopback0` | Router-ID | `10.1.0.18/32` | `isis enable 1`, `isis passive` |
| **Leaf-2** | `Loopback1` | VTEP Source | `10.1.1.18/32` | `isis enable 1`, `isis passive` |
| **Leaf-2** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.3/31` | `no switchport`, `mtu 9100`, `isis enable 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-2** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.3/31` | `no switchport`, `mtu 9100`, `isis enable 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-3** | `Loopback0` | Router-ID | `10.1.0.19/32` | `isis enable 1`, `isis passive` |
| **Leaf-3** | `Loopback1` | VTEP Source | `10.1.1.19/32` | `isis enable 1`, `isis passive` |
| **Leaf-3** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.5/31` | `no switchport`, `mtu 9100`, `isis enable 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-3** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.5/31` | `no switchport`, `mtu 9100`, `isis enable 1`, `isis network point-to-point`, `bfd interval 100 min-rx 100 multiplier 3` |

---

### 3. План работ: Настройка Underlay-сети (IS-IS Area `49.0001`, Level-1 + BFD)

#### Этап 1. Настройка эталонного коммутатора (`Spine-1`)

- [ ] **Базовая настройка:** Включить глобальную маршрутизацию IPv4 (`ip routing`) и создать `Loopback0` (`10.1.0.1/32`) с привязкой к процессу IS-IS в пассивном режиме (`isis enable 1`, `isis passive`).
- [ ] **P2P-линки (Spine — Leaf):** Перевести аплинки `Ethernet1`–`Ethernet3` в L3 (`no switchport`), выставить `mtu 9100`, включить IS-IS (`isis enable 1`), задать тип сети `isis network point-to-point` (без `isis passive`, чтобы поднимались соседства и не проводились выборы DIS), настроить таймеры BFD (`bfd interval 100 min-rx 100 multiplier 3`) и назначить подсети `/31` из пула `10.1.8.0/24`:
  - К `Leaf-1`: `10.1.8.0/31`
  - К `Leaf-2`: `10.1.8.2/31`
  - К `Leaf-3`: `10.1.8.4/31`
- [ ] **Процесс IS-IS и BFD:** Запустить процесс `router isis 1`:
  - Задать NET площадки 1 из адреса `Loopback0` (`10.1.0.1`): `net 49.0001.0100.0100.0001.00`
  - Включить отображение имени (TLV 137): `is-hostname ost-spine-1`
  - Внутри пода гоняем только L1: `is-type level-1` *(при расширении до Multi-Pod пограничные узлы Spine или Border-Leaf переводятся в `level-1-2`)*
  - Включаем маршрутизацию IPv4 и BFD для всех активных IS-IS интерфейсов: `address-family ipv4 unicast` → `bfd default`

#### Этап 2. Раскатка конфигурации на остальные узлы

- [ ] **`Spine-2` (`ost-spine-2`):** Применить конфигурацию с `net 49.0001.0100.0100.0002.00`, `Loopback0` `10.1.0.2/32` и P2P-линками `10.1.9.0/31`, `10.1.9.2/31`, `10.1.9.4/31`.
- [ ] **`Leaf-1` (`ost-leaf-1`):** Применить конфигурацию с `net 49.0001.0100.0100.0017.00`, пассивными `Loopback0` (`10.1.0.17/32`) и `Loopback1` (`10.1.1.17/32`), а также P2P-аплинками `10.1.8.1/31` и `10.1.9.1/31`.
- [ ] **`Leaf-2` (`ost-leaf-2`):** Применить конфигурацию с `net 49.0001.0100.0100.0018.00`, пассивными `Loopback0` (`10.1.0.18/32`) и `Loopback1` (`10.1.1.18/32`), а также P2P-аплинками `10.1.8.3/31` и `10.1.9.3/31`.
- [ ] **`Leaf-3` (`ost-leaf-3`, Border-Leaf):** Применить конфигурацию с `net 49.0001.0100.0100.0019.00`, пассивными `Loopback0` (`10.1.0.19/32`) и `Loopback1` (`10.1.1.19/32`), а также P2P-аплинками `10.1.8.5/31` и `10.1.9.5/31`. *(Стыки с Edge `10.1.4.0/31` и `10.1.4.2/31` в Underlay IS-IS не включаем — они пойдут в Overlay / VRF).*

---

### 4. Конфигурации устройств (Arista EOS)

#### 4.1. `ost-spine-1`

```eos
hostname ost-spine-1
ip routing
!
interface Loopback0
   description Router-ID
   ip address 10.1.0.1/32
   isis enable 1
   isis passive
!
interface Ethernet1
   description P2P -> ost-leaf-1
   mtu 9100
   no switchport
   ip address 10.1.8.0/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
interface Ethernet2
   description P2P -> ost-leaf-2
   mtu 9100
   no switchport
   ip address 10.1.8.2/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
interface Ethernet3
   description P2P -> ost-leaf-3
   mtu 9100
   no switchport
   ip address 10.1.8.4/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
router isis 1
   net 49.0001.0100.0100.0001.00
   router-id ipv4 10.1.0.1
   is-hostname ost-spine-1
   is-type level-1
   !
   address-family ipv4 unicast
      bfd default
```

#### 4.2. `ost-spine-2`

```eos
hostname ost-spine-2
ip routing
!
interface Loopback0
   description Router-ID
   ip address 10.1.0.2/32
   isis enable 1
   isis passive
!
interface Ethernet1
   description P2P -> ost-leaf-1
   mtu 9100
   no switchport
   ip address 10.1.9.0/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
interface Ethernet2
   description P2P -> ost-leaf-2
   mtu 9100
   no switchport
   ip address 10.1.9.2/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
interface Ethernet3
   description P2P -> ost-leaf-3
   mtu 9100
   no switchport
   ip address 10.1.9.4/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
router isis 1
   net 49.0001.0100.0100.0002.00
   is-hostname ost-spine-2
   is-type level-1
   router-id ipv4 10.1.0.2
   !
   address-family ipv4 unicast
      bfd default
```

#### 4.3. `ost-leaf-1`

```eos
hostname ost-leaf-1
ip routing
!
interface Loopback0
   description Router-ID
   ip address 10.1.0.17/32
   isis enable 1
   isis passive
!
interface Loopback1
   description VTEP Source
   ip address 10.1.1.17/32
   isis enable 1
   isis passive
!
interface Ethernet1
   description P2P -> ost-spine-1
   mtu 9100
   no switchport
   ip address 10.1.8.1/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
interface Ethernet2
   description P2P -> ost-spine-2
   mtu 9100
   no switchport
   ip address 10.1.9.1/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
router isis 1
   net 49.0001.0100.0100.0017.00
   is-hostname ost-leaf-1
   is-type level-1
   router-id ipv4 10.1.0.17
   !
   address-family ipv4 unicast
      bfd default
```

#### 4.4. `ost-leaf-2`

```eos
hostname ost-leaf-2
ip routing
!
interface Loopback0
   description Router-ID
   ip address 10.1.0.18/32
   isis enable 1
   isis passive
!
interface Loopback1
   description VTEP Source
   ip address 10.1.1.18/32
   isis enable 1
   isis passive
!
interface Ethernet1
   description P2P -> ost-spine-1
   mtu 9100
   no switchport
   ip address 10.1.8.3/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
interface Ethernet2
   description P2P -> ost-spine-2
   mtu 9100
   no switchport
   ip address 10.1.9.3/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
router isis 1 
	net 49.0001.0100.0100.0018.00 
	is-hostname ost-leaf-2
	is-type level-1 
	router-id ipv4 10.1.0.18
	!
	address-family ipv4 unicast
		bfd default
!
```

### 4.5. ost-leaf-3
```
hostname ost-leaf-3
ip routing
!
interface Loopback0
   description Router-ID
   ip address 10.1.0.19/32
   isis enable 1
   isis passive
!
interface Loopback1
   description VTEP Source
   ip address 10.1.1.19/32
   isis enable 1
   isis passive
!
interface Ethernet1
   description P2P -> ost-spine-1
   no switchport
   ip address 10.1.8.5/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
interface Ethernet2
   description P2P -> ost-spine-2
   no switchport
   ip address 10.1.9.5/31
   bfd interval 100 min-rx 100 multiplier 3
   isis enable 1
   isis network point-to-point
!
router isis 1
   net 49.0001.0100.0100.0019.00
   router-id ipv4 10.1.0.19
   is-hostname ost-leaf-3
   is-type level-1
   !
   address-family ipv4 unicast
      bfd default
```


### ПРОВЕРКИ
Не стартует соседство ISIS:

Первая проверка - это MTU на интах, в PNetLabs словил баг с MTU > 1500 (9100), ни в какую не заводился ISIS без каких либо причин и логов

проверяем типы линков с обоих сторон, они дб одинаковыми в следствие того что для каждого типа используется свой тип IIH (IS-IS Hello PDU)
```
ost-leaf-2#sh isis interface brief

IS-IS Instance: 1 VRF: default

Interface Level IPv4 Metric IPv6 Metric Type           Adjacency
--------- ----- ----------- ----------- -------------- ---------
Loopback1 L1             10          10 loopback       (passive)
Loopback0 L1             10          10 loopback       (passive)
Ethernet2 L1             10          10 point-to-point         0
Ethernet1 L1             10          10 point-to-point         1
```

Проверяем соседство:
```
ost-spine-1#show isis neighbors 
 
Instance  VRF      System Id        Type Interface          SNPA              State Hold time   Circuit Id       
   
1         default  ost-leaf-1       L1   Ethernet1          P2P               UP    27          1B               
   
1         default  ost-leaf-2       L1   Ethernet2          P2P               UP    30          18               
   
1         default  ost-leaf-3       L1   Ethernet3          P2P               UP    26          1A               
```

Проверяем маршруты isis:
```
ost-spine-1#sh ip route isis 

VRF: default
Source Codes:
       C - connected, S - static, K - kernel,
       O - OSPF, IA - OSPF inter area, E1 - OSPF external type 1,
       E2 - OSPF external type 2, N1 - OSPF NSSA external type 1,
       N2 - OSPF NSSA external type2, B - Other BGP Routes,
       B I - iBGP, B E - eBGP, R - RIP, I L1 - IS-IS level 1,
       I L2 - IS-IS level 2, O3 - OSPFv3, A B - BGP Aggregate,
       A O - OSPF Summary, NG - Nexthop Group Static Route,
       V - VXLAN Control Service, M - Martian,
       DH - DHCP client installed default route,
       DP - Dynamic Policy Route, L - VRF Leaked,
       G  - gRIBI, RC - Route Cache Route,
       CL - CBF Leaked Route

 I L1     10.1.0.2/32 [115/30]
           via 10.1.8.1, Ethernet1
           via 10.1.8.5, Ethernet3
 I L1     10.1.0.17/32 [115/20]
           via 10.1.8.1, Ethernet1
 I L1     10.1.0.18/32 [115/20]
           via 10.1.8.3, Ethernet2
 I L1     10.1.0.19/32 [115/20]
           via 10.1.8.5, Ethernet3
 I L1     10.1.1.17/32 [115/20]
           via 10.1.8.1, Ethernet1
 I L1     10.1.1.18/32 [115/20]
           via 10.1.8.3, Ethernet2
 I L1     10.1.1.19/32 [115/20]
           via 10.1.8.5, Ethernet3
 I L1     10.1.9.0/31 [115/20]
           via 10.1.8.1, Ethernet1
 I L1     10.1.9.2/31 [115/20]
           via 10.1.8.3, Ethernet2
 I L1     10.1.9.4/31 [115/20]
           via 10.1.8.5, Ethernet3
```

Проверка bfd пиров:
```
ost-spine-1#show bfd peers 
VRF name: default
-----------------
DstAddr       MyDisc    YourDisc  Interface/Transport    Type           LastUp 
--------- ----------- ----------- -------------------- ------- ----------------
10.1.8.1  3796221299   146290963        Ethernet1(21)  normal   12/28/26 08:21 
10.1.8.3  3369619876  1615204705        Ethernet2(24)  normal   12/28/26 08:25 
10.1.8.5  3123790098  3311049923        Ethernet3(26)  normal   12/28/26 08:21 
```

Детальная инфа по каждому соседу, BFD/таймеры/тип зоны:
```
ost-spine-1#sh isis neighbors detail 
 
Instance  VRF      System Id        Type Interface          SNPA              State Hold time   Circuit Id       
   
1         default  ost-leaf-1       L1   Ethernet1          P2P               UP    25          1B               
   
  Area addresses: 49.0001
  SNPA: P2P
  Router ID: 10.1.0.17
  Advertised Hold Time: 30
  State Changed: 00:09:47 ago at 2026-12-28 08:21:26
  IPv4 Interface Address: 10.1.8.1
  IPv6 Interface Address: none
  Interface name: Ethernet1
  Graceful Restart: Supported 
  BFD IPv4 state is Up
  Supported Address Families: IPv4
  Neighbor Supported Address Families: IPv4
1         default  ost-leaf-2       L1   Ethernet2          P2P               UP    23          18   
```

Проверка связанности между лифами:
```
ost-leaf-1#ping 10.1.1.18 source 10.1.1.17
PING 10.1.1.18 (10.1.1.18) from 10.1.1.17 : 72(100) bytes of data.
80 bytes from 10.1.1.18: icmp_seq=1 ttl=63 time=6.41 ms
80 bytes from 10.1.1.18: icmp_seq=2 ttl=63 time=4.05 ms
80 bytes from 10.1.1.18: icmp_seq=3 ttl=63 time=2.49 ms
80 bytes from 10.1.1.18: icmp_seq=4 ttl=63 time=2.24 ms
80 bytes from 10.1.1.18: icmp_seq=5 ttl=63 time=2.28 ms

--- 10.1.1.18 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 24ms
rtt min/avg/max/mdev = 2.244/3.495/6.408/1.602 ms, ipg/ewma 5.919/4.864 ms

ost-leaf-1#ping 10.1.0.19 source 10.1.0.17
PING 10.1.0.19 (10.1.0.19) from 10.1.0.17 : 72(100) bytes of data.
80 bytes from 10.1.0.19: icmp_seq=1 ttl=63 time=9.32 ms
80 bytes from 10.1.0.19: icmp_seq=2 ttl=63 time=4.27 ms
80 bytes from 10.1.0.19: icmp_seq=3 ttl=63 time=2.56 ms
80 bytes from 10.1.0.19: icmp_seq=4 ttl=63 time=2.72 ms
80 bytes from 10.1.0.19: icmp_seq=5 ttl=63 time=3.39 ms

--- 10.1.0.19 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 34ms
rtt min/avg/max/mdev = 2.560/4.452/9.317/2.506 ms, ipg/ewma 8.387/6.785 ms
ost-leaf-1#ping 10.1.1.19 source 10.1.1.19
ping: bind: Cannot assign requested address
ost-leaf-1#ping 10.1.1.19 source 10.1.1.17
PING 10.1.1.19 (10.1.1.19) from 10.1.1.17 : 72(100) bytes of data.
80 bytes from 10.1.1.19: icmp_seq=1 ttl=63 time=6.30 ms
80 bytes from 10.1.1.19: icmp_seq=2 ttl=63 time=3.48 ms
80 bytes from 10.1.1.19: icmp_seq=3 ttl=63 time=5.10 ms
80 bytes from 10.1.1.19: icmp_seq=4 ttl=63 time=3.22 ms
80 bytes from 10.1.1.19: icmp_seq=5 ttl=63 time=3.00 ms

--- 10.1.1.19 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 24ms
rtt min/avg/max/mdev = 3.001/4.222/6.303/1.276 ms, ipg/ewma 6.117/5.202 ms
ost-leaf-1#
```