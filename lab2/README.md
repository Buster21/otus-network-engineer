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
| **Leaf-1** | `Loopback0` | Router-ID | `10.1.0.11/32` | `area 0`, `passive-interface` |
| **Leaf-1** | `Loopback1` | VTEP Source | `10.1.1.11/32` | `area 0`, `passive-interface` |
| **Leaf-1** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.1/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |
| **Leaf-1** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.1/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |
| **Leaf-2** | `Loopback0` | Router-ID | `10.1.0.12/32` | `area 0`, `passive-interface` |
| **Leaf-2** | `Loopback1` | VTEP Source | `10.1.1.12/32` | `area 0`, `passive-interface` |
| **Leaf-2** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.3/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |
| **Leaf-2** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.3/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |
| **Leaf-3** | `Loopback0` | Router-ID | `10.1.0.13/32` | `area 0`, `passive-interface` |
| **Leaf-3** | `Loopback1` | VTEP Source | `10.1.1.13/32` | `area 0`, `passive-interface` |
| **Leaf-3** | `Ethernet1` | P2P → **Spine-1** | `10.1.8.5/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |
| **Leaf-3** | `Ethernet2` | P2P → **Spine-2** | `10.1.9.5/31` | `no switchport`, `mtu 9100`, `ip ospf network point-to-point`, `area 0` |
| **Leaf-3** | `Ethernet3` | Стык → **Edge-1** | `10.1.4.0/31` | `no switchport`, **без OSPF** (в Overlay / VRF) |
| **Leaf-3** | `Ethernet4` | Стык → **Edge-2 (Вирты)** | `10.1.4.2/31` | `no switchport`, **без OSPF** (в Overlay / VRF) |

---

### 2. План работ: Настройка Underlay-сети (OSPF Area 0)

#### Этап 1. Настройка эталонного коммутатора (`Spine-1`)
- [ ] Включить глобальную маршрутизацию IPv4 (`ip routing`).
- [ ] Создать `Loopback0` (`10.1.0.1/32`).
- [ ] Перевести аплинки `Ethernet1`–`Ethernet3` в L3 (`no switchport`), выставить `mtu 9100`, тип сети `ip ospf network point-to-point` и назначить подсети `/31` из пула `10.1.8.0/24`.
- [ ] Запустить процесс `router ospf 1`, задать `router-id 10.1.0.1`, включить `passive-interface default` (открыв `Ethernet1`–`Ethernet3`) и анонсировать сети `10.1.0.1/32` и `10.1.8.0/24` в `area 0.0.0.0`.

#### Этап 2. Тиражирование конфигурации (Copy-Paste на остальные свитчи)
- [ ] **`Spine-2`:** Скопировать шаблон с `Spine-1`, заменив `Loopback0` / `router-id` на `10.1.0.2/32`, а P2P-линки и анонс `network` — на пул `10.1.9.0/24`.
- [ ] **`Leaf-1`:** Настроить `Loopback0` (`10.1.0.11/32`), `Loopback1` (`10.1.1.11/32`) и L3-аплинки `Ethernet1` (`10.1.8.1/31`) и `Ethernet2` (`10.1.9.1/31`). Включить оба лупбека и оба `/31` линка в `router ospf 1` (`area 0.0.0.0`).
- [ ] **`Leaf-2`:** Скопировать конфиг `Leaf-1`, заменив лупбеки на `10.1.0.12/32` и `10.1.1.12/32`, а линки — на `10.1.8.3/31` и `10.1.9.3/31`.
- [ ] **`Leaf-3` (Border-Leaf):** Скопировать конфиг `Leaf-1`, заменив лупбеки на `10.1.0.13/32` и `10.1.1.13/32`, а линки — на `10.1.8.5/31` и `10.1.9.5/31`. Дополнительно настроить L3-интерфейсы `Ethernet3` (`10.1.4.0/31`) и `Ethernet4` (`10.1.4.2/31`) в сторону Edge без добавления их в OSPF.

#### Этап 3. Проверка работы Underlay и ECMP
- [ ] **Соседство OSPF:** На `Spine-1` и `Spine-2` проверить наличие 3 соседей в статусе `FULL` (`show ip ospf neighbor`).
- [ ] **ECMP-маршруты:** На `Leaf-1` проверить таблицу маршрутизации (`show ip route ospf`) — адреса `Loopback0` и `Loopback1` соседних Leaf должны иметь по два равнозначных пути через оба Spine.
- [ ] **Связность VTEP и MTU:** С `Leaf-1` проверить прохождение трафика и Jumbo Frames до VTEP-адресов соседей (`ping 10.1.1.12 source 10.1.1.11 size 9000 df-bit`).


  
  

### План работ: Настройка Underlay-сети (OSPF Area 0)

  

#### Этап 1. Настройка эталонного коммутатора (`Spine-1`)

- [ ] **Loopback-интерфейс:** Создать `Loopback 0` с адресом `10.1.0.1/32`.

- [ ] **P2P-линки (Spine — Leaf):** Перевести порты в L3 (`no switchport`), включить Jumbo Frames (`mtu 9100`), настроить тип сети `point-to-point` и назначить адреса `/31`:

- К `Leaf-1`: `10.1.8.0/31`

- К `Leaf-2`: `10.1.8.2/31`

- К `Leaf-3`: `10.1.8.4/31`

- [ ] **Процесс OSPF:** Запустить процесс OSPF (например, `router ospf 1`), жестко задать `router-id 10.1.0.1`, включить в `area 0` интерфейс `Loopback 0` (в режиме `passive-interface`) и все P2P-интерфейсы.

  

#### Этап 2. Тиражирование конфигурации (Copy-Paste на остальные свитчи)

- [ ] **`Spine-2`:** Скопировать шаблон с `Spine-1`, заменив IP-адреса:

-  `Loopback 0` / `router-id`: `10.1.0.2/32`

- P2P-линки к `Leaf-1..3`: `10.1.9.0/31`, `10.1.9.2/31`, `10.1.9.4/31`

- [ ] **`Leaf-1`:** Применить шаблон с двумя лупбеками и аплинками к спайнам:

-  `Loopback 0` / `router-id`: `10.1.0.11/32` (добавить в `area 0`, `passive-interface`)

-  `Loopback 1` (VTEP): `10.1.1.11/32` (добавить в `area 0`, `passive-interface`)

- P2P к `Spine-1`: `10.1.8.1/31` | P2P к `Spine-2`: `10.1.9.1/31` (`network point-to-point`, `area 0`)

- [ ] **`Leaf-2`:** Скопировать конфиг `Leaf-1`, заменив последний октет на `.12` / `.3`:

-  `Loopback 0`: `10.1.0.12/32` | `Loopback 1`: `10.1.1.12/32`

- P2P к `Spine-1`: `10.1.8.3/31` | P2P к `Spine-2`: `10.1.9.3/31`

- [ ] **`Leaf-3` (Border-Leaf):** Скопировать конфиг `Leaf-1`, заменив последний октет на `.13` / `.5`:

-  `Loopback 0`: `10.1.0.13/32` | `Loopback 1`: `10.1.1.13/32`

- P2P к `Spine-1`: `10.1.8.5/31` | P2P к `Spine-2`: `10.1.9.5/31`

-  *(Стыки с Edge `10.1.4.0/31` и `10.1.4.2/31` в Underlay OSPF не анонсируем — они пойдут в Overlay/VRF).*

  

#### Этап 3. Проверка работы Underlay и ECMP

- [ ] **Соседство OSPF:** На `Spine-1` и `Spine-2` проверить, что поднялись по 3 соседства в статусе `FULL` (`show ip ospf neighbor`).

- [ ] **Таблица маршрутизации:** На `Leaf-1` убедиться, что маршруты до `Loopback 0` (`10.1.0.12`, `10.1.0.13`) и `Loopback 1` (`10.1.1.12`, `10.1.1.13`) выучены по OSPF с двумя равнозначными путями (ECMP через оба спайна).

- [ ] **Связность VTEP (Data Plane):** С `Leaf-1` выполнить `ping 10.1.1.12 source 10.1.1.11` и `ping 10.1.1.13 source 10.1.1.11` (дополнительно проверить прохождение Jumbo Frames с флагом `df-bit` и размером пакета `8972` или `9000` байт).


### Общие примеры проверок и результаты

Проверка соседей OSPF с SPINE-1 -> в выводе видим 3 соседа (лифа), опредили их по Router-ID (вообще по хорошему тут задавать все такие вид router_id OST-LEAF-ID ... так будет проще понимать без компиляции ИП - ИМЯ )
![Топология площадки DC1](./spine_1_ospf_neig.png)

Проверка достижимости с OST-LEAF-3 (для примера) до IP VTEP OST-LEAF-1, в выводе видим 2 эквивалентных маршрута (через SPINE-1 и SPINE-2)
![Топология площадки DC1](./leaf_3_ospf_route_leaf_1_vtep.png)