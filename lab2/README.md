
### Итоговая схема

![Топология площадки DC1](./map.png)

  

### 1. Таблица настройки интерфейсов Underlay (Площадка 1: `10.1.0.0/16`)

  

| Девайс | Интерфейс | Назначение / Сосед | IP-адрес / Маска | Параметры L3 и OSPF (Arista EOS) |

| :--- | :--- | :--- | :--- | :--- |

| **Spine-1** | `Loopback0` | Router-ID | `10.1.0.1/32` | `area 0`, `passive-interface` |

| **Spine-1** | `Ethernet1` | P2P → **Leaf-1** | `10.1.8.0/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Spine-1** | `Ethernet2` | P2P → **Leaf-2** | `10.1.8.2/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Spine-1** | `Ethernet3` | P2P → **Leaf-3** | `10.1.8.4/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Spine-2** | `Loopback0` | Router-ID | `10.1.0.2/32` | `area 0`, `passive-interface` |

| **Spine-2** | `Ethernet1` | P2P → **Leaf-1** | `10.1.9.0/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Spine-2** | `Ethernet2` | P2P → **Leaf-2** | `10.1.9.2/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Spine-2** | `Ethernet3` | P2P → **Leaf-3** | `10.1.9.4/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Leaf-1** | `Loopback0` | Router-ID | `10.1.0.17/32` | `area 0`, `passive-interface` |

| **Leaf-1** | `Loopback1` | VTEP Source | `10.1.1.17/32` | `area 0`, `passive-interface` |

| **Leaf-1** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.1/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Leaf-1** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.1/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Leaf-2** | `Loopback0` | Router-ID | `10.1.0.18/32` | `area 0`, `passive-interface` |

| **Leaf-2** | `Loopback1` | VTEP Source | `10.1.1.18/32` | `area 0`, `passive-interface` |

| **Leaf-2** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.3/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Leaf-2** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.3/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Leaf-3** | `Loopback0` | Router-ID | `10.1.0.19/32` | `area 0`, `passive-interface` |

| **Leaf-3** | `Loopback1` | VTEP Source | `10.1.1.19/32` | `area 0`, `passive-interface` |

| **Leaf-3** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.5/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Leaf-3** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.5/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |

| **Leaf-3** | `Ethernet3` | Стык → **Edge-1** | `10.1.4.0/31` | `no switchport`, **без OSPF** (в Overlay / VRF) |

| **Leaf-3** | `Ethernet4` | Стык → **Edge-2 (Вирты)** | `10.1.4.2/31` | `no switchport`, **без OSPF** (в Overlay / VRF) |

  

---

  

### 2. План работ: Настройка Underlay-сети (OSPF Area 0)

  

#### Этап 1. Настройка эталонного коммутатора (`Spine-1`)

- [ ] **Базовая настройка:** Включить глобальную маршрутизацию IPv4 (`ip routing`) и создать `Loopback0` (`10.1.0.1/32`).

- [ ] **P2P-линки (Spine — Leaf):** Перевести аплинки `Ethernet1`–`Ethernet3` в L3 (`no switchport`), выставить `mtu 9100`, тип сети `ip ospf network point-to-point` и назначить подсети `/31` из пула `10.1.8.0/24`:

- К `Leaf-1`: `10.1.8.0/31`

- К `Leaf-2`: `10.1.8.2/31`

- К `Leaf-3`: `10.1.8.4/31`

- [ ] **Процесс OSPF:** Запустить процесс `router ospf 1`, задать `router-id 10.1.0.1`, включить `passive-interface default` (открыв `Ethernet1`–`Ethernet3`) и анонсировать сети `10.1.0.1/32` и `10.1.8.0/24` в `area 0.0.0.0`.

  

#### Этап 2. Тиражирование конфигурации (Copy-Paste на остальные свитчи)

- [ ] **`Spine-2`:** Скопировать шаблон с `Spine-1`, заменив IP-адреса:

-  `Loopback0` / `router-id`: `10.1.0.2/32`

- P2P-линки к `Leaf-1..3`: `10.1.9.0/31`, `10.1.9.2/31`, `10.1.9.4/31` (и анонс `10.1.9.0/24` в OSPF)

- [ ] **`Leaf-1`:** Настроить `Loopback0` (`10.1.0.17/32`), `Loopback1` (`10.1.1.17/32`) и L3-аплинки `Ethernet1` (`10.1.8.1/31`) и `Ethernet2` (`10.1.9.1/31`). Включить оба лупбека и оба `/31` линка в `router ospf 1` (`area 0.0.0.0`).

- [ ] **`Leaf-2`:** Скопировать конфиг `Leaf-1`, заменив последний октет на `.18` / `.3`:

-  `Loopback0`: `10.1.0.18/32` | `Loopback1`: `10.1.1.18/32`

- P2P к `Spine-1`: `10.1.8.3/31` | P2P к `Spine-2`: `10.1.9.3/31`

- [ ] **`Leaf-3` (Border-Leaf):** Скопировать конфиг `Leaf-1`, заменив последний октет на `.19` / `.5`:

-  `Loopback0`: `10.1.0.19/32` | `Loopback1`: `10.1.1.19/32`

- P2P к `Spine-1`: `10.1.8.5/31` | P2P к `Spine-2`: `10.1.9.5/31`

-  *(Стыки с Edge `10.1.4.0/31` и `10.1.4.2/31` в Underlay OSPF не анонсируем — они пойдут в Overlay / VRF).*

  

#### Этап 3. Проверка работы Underlay и ECMP

- [ ] **Соседство OSPF:** На `Spine-1` и `Spine-2` проверить наличие 3 соседей в статусе `FULL` (`show ip ospf neighbor`).

- [ ] **ECMP-маршруты:** На `Leaf-1` проверить таблицу маршрутизации (`show ip route ospf`) — адреса `Loopback0` (`10.1.0.18`, `10.1.0.19`) и `Loopback1` (`10.1.1.18`, `10.1.1.19`) соседних Leaf должны иметь по два равнозначных пути через оба Spine.

- [ ] **Связность VTEP и MTU:** С `Leaf-1` проверить прохождение трафика и Jumbo Frames до VTEP-адресов соседей (`ping 10.1.1.18 source 10.1.1.17 size 9000 df-bit` и `ping 10.1.1.19 source 10.1.1.17 size 9000 df-bit`).

  

---

  

### 3. Общие примеры проверок и результаты

  

Проверка соседей OSPF с `Spine-1` -> в выводе видим 3 соседа (лифа), определяем их по Router-ID (`10.1.0.17`–`10.1.0.19`):<br>
![Соседи OSPF на Spine-1](./spine_1_ospf_neig.png)

  

Проверка достижимости с `OST-LEAF-3` до IP VTEP `OST-LEAF-1` (`10.1.1.17/32`) -> в выводе видим 2 эквивалентных маршрута (ECMP через `Spine-1` и `Spine-2`):<br>
![Маршруты ECMP на Leaf-3](./leaf_3_ospf_route_leaf_1_vtep.png)