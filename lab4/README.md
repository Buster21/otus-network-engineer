
# Лабораторная работа: Построение Underlay-сети на базе eBGP (Arista EOS)

Перед началом работ сбрасываем конфигурации на всех хостах:

1. Создаем пустой файл конфига в bash:
```bash
bash touch /mnt/flash/clean.cfg
```

2. Производим замену текущего конфига нашим пустым файлом:
```eos
configure replace flash:clean.cfg
```

---

### 1. Схема адресации AS и Loopback

![Топология площадки DC1](./map.png)
![Топология площадки DC1](./map_underlay_l3.png)

Для андерлея используем **eBGP** с 4-байтовыми приватными номерами AS (`4200000000` – `4294967294`).

**Правило нейминга AS:**
`42` + `<0000>` *(номер площадки с ведущими нулями)* + `<0>` *(роль устройства)* + `<000>` *(порядковый номер)*

* **Роли устройств:** Спайны — `0`, Лифы/Блифы — `1`.
* **Порядковый номер:** У всех спайнов площадки AS единая (`000`). У лифов — уникальный номер (`001`, `002`, `003` и т.д.).

| Девайс | `hostname` | BGP AS (Площадка 1) | `Loopback0` (Router-ID) | `Loopback1` (VTEP Source) |
| :--- | :--- | :--- | :--- | :--- |
| **Spine-1** | `ost-spine-1` | `4200010000` | `10.1.0.1/32` | — |
| **Spine-2** | `ost-spine-2` | `4200010000` | `10.1.0.2/32` | — |
| **Leaf-1** | `ost-leaf-1` | `4200011001` | `10.1.0.17/32` | `10.1.1.17/32` |
| **Leaf-2** | `ost-leaf-2` | `4200011002` | `10.1.0.18/32` | `10.1.1.18/32` |
| **Leaf-3** | `ost-leaf-3` | `4200011003` | `10.1.0.19/32` | `10.1.1.19/32` |

---

### 2. Таблица настройки интерфейсов Underlay (Площадка 1: `10.1.0.0/16`)

| Девайс | Интерфейс | Назначение / Сосед | IP-адрес / Маска | Параметры L3 и BFD (Arista EOS) |
| :--- | :--- | :--- | :--- | :--- |
| **Spine-1** | `Loopback0` | Router-ID | `10.1.0.1/32` | Анонсируется в BGP (`network`) |
| **Spine-1** | `Ethernet1` | P2P → **Leaf-1** | `10.1.8.0/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Spine-1** | `Ethernet2` | P2P → **Leaf-2** | `10.1.8.2/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Spine-1** | `Ethernet3` | P2P → **Leaf-3** | `10.1.8.4/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Spine-2** | `Loopback0` | Router-ID | `10.1.0.2/32` | Анонсируется в BGP (`network`) |
| **Spine-2** | `Ethernet1` | P2P → **Leaf-1** | `10.1.9.0/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Spine-2** | `Ethernet2` | P2P → **Leaf-2** | `10.1.9.2/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Spine-2** | `Ethernet3` | P2P → **Leaf-3** | `10.1.9.4/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-1** | `Loopback0` | Router-ID | `10.1.0.17/32` | Анонсируется в BGP (`network`) |
| **Leaf-1** | `Loopback1` | VTEP Source | `10.1.1.17/32` | Анонсируется в BGP (`network`) |
| **Leaf-1** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.1/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-1** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.1/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-2** | `Loopback0` | Router-ID | `10.1.0.18/32` | Анонсируется в BGP (`network`) |
| **Leaf-2** | `Loopback1` | VTEP Source | `10.1.1.18/32` | Анонсируется в BGP (`network`) |
| **Leaf-2** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.3/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-2** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.3/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-3** | `Loopback0` | Router-ID | `10.1.0.19/32` | Анонсируется в BGP (`network`) |
| **Leaf-3** | `Loopback1` | VTEP Source | `10.1.1.19/32` | Анонсируется в BGP (`network`) |
| **Leaf-3** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.5/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |
| **Leaf-3** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.5/31` | `no switchport`, `mtu 9100`, `bfd interval 100 min-rx 100 multiplier 3` |

---

### 3. План работ: Настройка Underlay-сети (eBGP + BFD)

#### Этап 1. Настройка эталонного коммутатора (`Spine-1`)

- [ ] **Базовая настройка:** Включить глобальную маршрутизацию IPv4 (`ip routing`) и создать `Loopback0` (`10.1.0.1/32`).
- [ ] **P2P-линки (Spine — Leaf):** Перевести аплинки `Ethernet1`–`Ethernet3` в L3 (`no switchport`), выставить `mtu 9100`, настроить агрессивные таймеры BFD (`bfd interval 100 min-rx 100 multiplier 3`) и назначить подсети `/31` из пула `10.1.8.0/24`.
- [ ] **Фильтрация анонсов (`prefix-list` / `route-map`):** Разрешить анонсирование только Loopback-подсетей площадки (`10.1.0.0/24` для Router-ID и `10.1.1.0/24` для VTEP), чтобы не засорять таблицу маршрутизации `/31` P2P-линками.
- [ ] **Процесс BGP и BFD:** Запустить `router bgp 4200010000`:
  - Задать `router-id 10.1.0.1` и отключить дефолтную активацию IPv4 unicast для всех соседей (`no bgp default ipv4-unicast`).
  - Включить балансировку ECMP (`maximum-paths 4 ecmp 4`).
  - Создать `peer-group LEAF-UNDERLAY`, включить для нее BFD (`neighbor LEAF-UNDERLAY bfd`) и привязать лифов по их P2P IP-адресам.
  - В `address-family ipv4` активировать `peer-group LEAF-UNDERLAY` и анонсировать `network 10.1.0.1/32`.

#### Этап 2. Раскатка конфигурации на остальные узлы

- [ ] **`Spine-2` (`ost-spine-2`):** Применить аналогичную конфигурацию в той же `AS 4200010000`, с `Loopback0` `10.1.0.2/32` и P2P-линками `10.1.9.0/31`, `10.1.9.2/31`, `10.1.9.4/31`.
- [ ] **`Leaf-1` (`ost-leaf-1`):** Настроить `AS 4200011001`, `Loopback0` (`10.1.0.17/32`), `Loopback1` (`10.1.1.17/32`) и пиринг со спайнами через `peer-group SPINE-UNDERLAY` (оба спайна в `remote-as 4200010000`). Анонсировать оба Loopback-интерфейса в BGP.
- [ ] **`Leaf-2` (`ost-leaf-2`):** Настроить `AS 4200011002`, `Loopback0` (`10.1.0.18/32`), `Loopback1` (`10.1.1.18/32`) и P2P-аплинки `10.1.8.3/31`, `10.1.9.3/31`.
- [ ] **`Leaf-3` (`ost-leaf-3`, Border-Leaf):** Настроить `AS 4200011003`, `Loopback0` (`10.1.0.19/32`), `Loopback1` (`10.1.1.19/32`) и P2P-аплинки `10.1.8.5/31`, `10.1.9.5/31`. *(Стыки с Edge `10.1.4.0/31` и `10.1.4.2/31` в Underlay BGP не включаем — они пойдут в Overlay / VRF).*

---

### 4. Конфигурации коммутаторов (Arista EOS)

#### `ost-spine-1`
```eos
bash touch /mnt/flash/clean.cfg
configure replace flash:clean.cfg
conf t
hostname ost-spine-1
!
service routing protocols model multi-agent
ip routing
!
interface Ethernet1
   description P2P -> ost-leaf-1
   mtu 9100
   no switchport
   ip address 10.1.8.0/31
   bfd interval 100 min-rx 100 multiplier 3
!
interface Ethernet2
   description P2P -> ost-leaf-2
   mtu 9100
   no switchport
   ip address 10.1.8.2/31
   bfd interval 100 min-rx 100 multiplier 3
!
interface Ethernet3
   description P2P -> ost-leaf-3
   mtu 9100
   no switchport
   ip address 10.1.8.4/31
   bfd interval 100 min-rx 100 multiplier 3
!
interface Loopback0
   description Router-ID
   ip address 10.1.0.1/32
!
ip prefix-list PL-UNDERLAY-LOOPBACKS seq 10 permit 10.1.0.0/24 eq 32
ip prefix-list PL-UNDERLAY-LOOPBACKS seq 20 permit 10.1.1.0/24 eq 32
!
route-map RM-UNDERLAY-LOOPBACKS permit 10
   match ip address prefix-list PL-UNDERLAY-LOOPBACKS
!
router bgp 4200010000
   router-id 10.1.0.1
   no bgp default ipv4-unicast
   maximum-paths 4 ecmp 4
   neighbor LEAF-UNDERLAY peer group
   neighbor LEAF-UNDERLAY bfd
   neighbor LEAF-UNDERLAY send-community extended
   neighbor 10.1.8.1 peer group LEAF-UNDERLAY
   neighbor 10.1.8.1 remote-as 4200011001
   neighbor 10.1.8.1 description ost-leaf-1
   neighbor 10.1.8.3 peer group LEAF-UNDERLAY
   neighbor 10.1.8.3 remote-as 4200011002
   neighbor 10.1.8.3 description ost-leaf-2
   neighbor 10.1.8.5 peer group LEAF-UNDERLAY
   neighbor 10.1.8.5 remote-as 4200011003
   neighbor 10.1.8.5 description ost-leaf-3
   !
   address-family ipv4
      neighbor LEAF-UNDERLAY activate
      neighbor LEAF-UNDERLAY route-map RM-UNDERLAY-LOOPBACKS in
      neighbor LEAF-UNDERLAY route-map RM-UNDERLAY-LOOPBACKS out
      network 10.1.0.1/32
!
end
wri
```

#### `ost-spine-2`
```eos
bash touch /mnt/flash/clean.cfg
configure replace flash:clean.cfg
conf t
hostname ost-spine-2
!
service routing protocols model multi-agent
ip routing
!
interface Ethernet1
   description P2P -> ost-leaf-1
   mtu 9100
   no switchport
   ip address 10.1.9.0/31
   bfd interval 100 min-rx 100 multiplier 3
!
interface Ethernet2
   description P2P -> ost-leaf-2
   mtu 9100
   no switchport
   ip address 10.1.9.2/31
   bfd interval 100 min-rx 100 multiplier 3
!
interface Ethernet3
   description P2P -> ost-leaf-3
   mtu 9100
   no switchport
   ip address 10.1.9.4/31
   bfd interval 100 min-rx 100 multiplier 3
!
interface Loopback0
   description Router-ID
   ip address 10.1.0.2/32
!
ip prefix-list PL-UNDERLAY-LOOPBACKS seq 10 permit 10.1.0.0/24 eq 32
ip prefix-list PL-UNDERLAY-LOOPBACKS seq 20 permit 10.1.1.0/24 eq 32
!
route-map RM-UNDERLAY-LOOPBACKS permit 10
   match ip address prefix-list PL-UNDERLAY-LOOPBACKS
!
router bgp 4200010000
   router-id 10.1.0.2
   no bgp default ipv4-unicast
   maximum-paths 4 ecmp 4
   neighbor LEAF-UNDERLAY peer group
   neighbor LEAF-UNDERLAY bfd
   neighbor LEAF-UNDERLAY send-community extended
   neighbor 10.1.9.1 peer group LEAF-UNDERLAY
   neighbor 10.1.9.1 remote-as 4200011001
   neighbor 10.1.9.1 description ost-leaf-1
   neighbor 10.1.9.3 peer group LEAF-UNDERLAY
   neighbor 10.1.9.3 remote-as 4200011002
   neighbor 10.1.9.3 description ost-leaf-2
   neighbor 10.1.9.5 peer group LEAF-UNDERLAY
   neighbor 10.1.9.5 remote-as 4200011003
   neighbor 10.1.9.5 description ost-leaf-3
   !
   address-family ipv4
      neighbor LEAF-UNDERLAY activate
      neighbor LEAF-UNDERLAY route-map RM-UNDERLAY-LOOPBACKS in
      neighbor LEAF-UNDERLAY route-map RM-UNDERLAY-LOOPBACKS out
      network 10.1.0.2/32
!
end
wr
```

#### `ost-leaf-1`
```
bash touch /mnt/flash/clean.cfg
configure replace flash:clean.cfg
conf t
hostname ost-leaf-1
!
service routing protocols model multi-agent
ip routing
!
interface Ethernet1
   description P2P -> ost-spine-1
   mtu 9100
   no switchport
   ip address 10.1.8.1/31
   bfd interval 100 min-rx 100 multiplier 3
!
interface Ethernet2  
description P2P -> ost-spine-2  
mtu 9100  
no switchport  
ip address 10.1.9.1/31  
bfd interval 100 min-rx 100 multiplier 3  
!  
interface Loopback0  
description Router-ID  
ip address 10.1.0.17/32  
!  
interface Loopback1  
description VTEP Source  
ip address 10.1.1.17/32  
!  
ip prefix-list PL-UNDERLAY-LOOPBACKS seq 10 permit 10.1.0.0/24 eq 32  
ip prefix-list PL-UNDERLAY-LOOPBACKS seq 20 permit 10.1.1.0/24 eq 32  
!  
route-map RM-UNDERLAY-LOOPBACKS permit 10  
match ip address prefix-list PL-UNDERLAY-LOOPBACKS  
!  
router bgp 4200011001  
router-id 10.1.0.17  
no bgp default ipv4-unicast  
maximum-paths 4 ecmp 4  
neighbor SPINE-UNDERLAY peer group  
neighbor SPINE-UNDERLAY remote-as 4200010000  
neighbor SPINE-UNDERLAY bfd  
neighbor SPINE-UNDERLAY send-community extended  
neighbor 10.1.8.0 peer group SPINE-UNDERLAY  
neighbor 10.1.8.0 description ost-spine-1  
neighbor 10.1.9.0 peer group SPINE-UNDERLAY  
neighbor 10.1.9.0 description ost-spine-2  
!  
address-family ipv4  
neighbor SPINE-UNDERLAY activate  
neighbor SPINE-UNDERLAY route-map RM-UNDERLAY-LOOPBACKS in  
neighbor SPINE-UNDERLAY route-map RM-UNDERLAY-LOOPBACKS out  
network 10.1.0.17/32  
network 10.1.1.17/32  
!  
end
wr
```
### ost-leaf-2
```
bash touch /mnt/flash/clean.cfg
configure replace flash:clean.cfg
conf t
hostname ost-leaf-2
!
service routing protocols model multi-agent
ip routing
!
interface Ethernet1
   description P2P -> ost-spine-1
   mtu 9100
   no switchport
   ip address 10.1.8.3/31
   bfd interval 100 min-rx 100 multiplier 3
!
interface Ethernet2
   description P2P -> ost-spine-2
   mtu 9100
   no switchport
   ip address 10.1.9.3/31
   bfd interval 100 min-rx 100 multiplier 3
!
interface Loopback0
   description Router-ID
   ip address 10.1.0.18/32
!
interface Loopback1
   description VTEP Source
   ip address 10.1.1.18/32
!
ip prefix-list PL-UNDERLAY-LOOPBACKS seq 10 permit 10.1.0.0/24 eq 32
ip prefix-list PL-UNDERLAY-LOOPBACKS seq 20 permit 10.1.1.0/24 eq 32
!
route-map RM-UNDERLAY-LOOPBACKS permit 10
   match ip address prefix-list PL-UNDERLAY-LOOPBACKS
!
router bgp 4200011002
   router-id 10.1.0.18
   no bgp default ipv4-unicast
   maximum-paths 4 ecmp 4
   neighbor SPINE-UNDERLAY peer group
   neighbor SPINE-UNDERLAY remote-as 4200010000
   neighbor SPINE-UNDERLAY bfd
   neighbor SPINE-UNDERLAY send-community extended
   neighbor 10.1.8.2 peer group SPINE-UNDERLAY
   neighbor 10.1.8.2 description ost-spine-1
   neighbor 10.1.9.2 peer group SPINE-UNDERLAY
   neighbor 10.1.9.2 description ost-spine-2
   !
   address-family ipv4
      neighbor SPINE-UNDERLAY activate
      neighbor SPINE-UNDERLAY route-map RM-UNDERLAY-LOOPBACKS in
      neighbor SPINE-UNDERLAY route-map RM-UNDERLAY-LOOPBACKS out
      network 10.1.0.18/32
      network 10.1.1.18/32
!
end
wr
```
### ost-leaf-3
```
bash touch /mnt/flash/clean.cfg
configure replace flash:clean.cfg
conf t
hostname ost-leaf-3
!
service routing protocols model multi-agent
ip routing
!
interface Ethernet1
   description P2P -> ost-spine-1
   mtu 9100
   no switchport
   ip address 10.1.8.5/31
   bfd interval 100 min-rx 100 multiplier 3
!
interface Ethernet2
   description P2P -> ost-spine-2
   mtu 9100
   no switchport
   ip address 10.1.9.5/31
   bfd interval 100 min-rx 100 multiplier 3
!
interface Loopback0
   description Router-ID
   ip address 10.1.0.19/32
!
interface Loopback1
   description VTEP Source
   ip address 10.1.1.19/32
!
ip prefix-list PL-UNDERLAY-LOOPBACKS seq 10 permit 10.1.0.0/24 eq 32
ip prefix-list PL-UNDERLAY-LOOPBACKS seq 20 permit 10.1.1.0/24 eq 32
!
route-map RM-UNDERLAY-LOOPBACKS permit 10
   match ip address prefix-list PL-UNDERLAY-LOOPBACKS
!
router bgp 4200011003
   router-id 10.1.0.19
   no bgp default ipv4-unicast
   maximum-paths 4 ecmp 4
   neighbor SPINE-UNDERLAY peer group
   neighbor SPINE-UNDERLAY remote-as 4200010000
   neighbor SPINE-UNDERLAY bfd
   neighbor SPINE-UNDERLAY send-community extended
   neighbor 10.1.8.4 peer group SPINE-UNDERLAY
   neighbor 10.1.8.4 description ost-spine-1
   neighbor 10.1.9.4 peer group SPINE-UNDERLAY
   neighbor 10.1.9.4 description ost-spine-2
   !
   address-family ipv4
      neighbor SPINE-UNDERLAY activate
      neighbor SPINE-UNDERLAY route-map RM-UNDERLAY-LOOPBACKS in
      neighbor SPINE-UNDERLAY route-map RM-UNDERLAY-LOOPBACKS out
      network 10.1.0.19/32
      network 10.1.1.19/32
!
end
wr
```



### Проверки
Проверяем со спайнов, установление соседства со всеми лифами (статус Established)
```
ost-spine-1#show bgp summary
BGP summary information for VRF default
Router identifier 10.1.0.1, local AS number 4200010000
Neighbor          AS Session State AFI/SAFI                AFI/SAFI State   NLRI Rcd   NLRI Acc
-------- ----------- ------------- ----------------------- -------------- ---------- ----------
10.1.8.1  4200011001 Established   IPv4 Unicast            Negotiated              2          2
10.1.8.3  4200011002 Established   IPv4 Unicast            Negotiated              2          2
10.1.8.5  4200011003 Established   IPv4 Unicast            Negotiated              2          2
ost-spine-1#
```

```
ost-spine-2#sh bgp sum
BGP summary information for VRF default
Router identifier 10.1.0.2, local AS number 4200010000
Neighbor          AS Session State AFI/SAFI                AFI/SAFI State   NLRI Rcd   NLRI Acc
-------- ----------- ------------- ----------------------- -------------- ---------- ----------
10.1.9.1  4200011001 Established   IPv4 Unicast            Negotiated              2          2
10.1.9.3  4200011002 Established   IPv4 Unicast            Negotiated              2          2
10.1.9.5  4200011003 Established   IPv4 Unicast            Negotiated              2          2
ost-spine-2#
```

Проверка на лифе маршрутов от соседей
```
ost-leaf-1#show ip route bgp 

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

 B E      10.1.0.1/32 [200/0]
           via 10.1.8.0, Ethernet1
 B E      10.1.0.2/32 [200/0]
           via 10.1.9.0, Ethernet2
 B E      10.1.0.18/32 [200/0]
           via 10.1.8.0, Ethernet1
           via 10.1.9.0, Ethernet2
 B E      10.1.0.19/32 [200/0]
           via 10.1.8.0, Ethernet1
           via 10.1.9.0, Ethernet2
 B E      10.1.1.18/32 [200/0]
           via 10.1.8.0, Ethernet1
           via 10.1.9.0, Ethernet2
 B E      10.1.1.19/32 [200/0]
           via 10.1.8.0, Ethernet1
           via 10.1.9.0, Ethernet2

ost-leaf-1#


ost-leaf-1#show bgp neighbors 10.1.8.0 advertised-routes 
BGP routing table information for VRF default
Router identifier 10.1.0.17, local AS number 4200011001
Route status codes: s - suppressed contributor, * - valid, > - active, E - ECMP head, e - ECMP
                    S - Stale, c - Contributing to ECMP, b - backup, L - labeled-unicast, q - Queued for advertisement
                    % - Pending best path selection
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI Origin Validation codes: V - valid, I - invalid, U - unknown
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  AIGP       LocPref Weight  Path
 * >      10.1.0.2/32            10.1.8.1              -       -          -       -       4200011001 4200010000 i
 * >      10.1.0.17/32           10.1.8.1              -       -          -       -       4200011001 i
 * >      10.1.1.17/32           10.1.8.1              -       -          -       -       4200011001 i
ost-leaf-1#

ost-leaf-1#show bgp neighbors 10.1.8.0 received-routes 
BGP routing table information for VRF default
Router identifier 10.1.0.17, local AS number 4200011001
Route status codes: s - suppressed contributor, * - valid, > - active, E - ECMP head, e - ECMP
                    S - Stale, c - Contributing to ECMP, b - backup, L - labeled-unicast
                    % - Pending best path selection
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI Origin Validation codes: V - valid, I - invalid, U - unknown
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  AIGP       LocPref Weight  Path
 * >      10.1.0.1/32            10.1.8.0              -       -          -       -       4200010000 i
 * >Ec    10.1.0.18/32           10.1.8.0              -       -          -       -       4200010000 4200011002 i
 * >Ec    10.1.0.19/32           10.1.8.0              -       -          -       -       4200010000 4200011003 i
 * >Ec    10.1.1.18/32           10.1.8.0              -       -          -       -       4200010000 4200011002 i
 * >Ec    10.1.1.19/32           10.1.8.0              -       -          -       -       4200010000 4200011003 i
ost-leaf-1#
```