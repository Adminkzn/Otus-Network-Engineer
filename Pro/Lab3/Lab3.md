## Домашнее задание №3
#### OSPF

<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/31.jpg?raw=true">
</p>

Цель:

Настроить OSPF в офисе Москва, разделить сеть на зоны и настроить фильтрацию между зонами.
<br>
<br>
### Маршрутизаторы R14-R15 находятся в зоне 0 - backbone.
<br>

<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/32.jpg?raw=true">
  <br>
  <em>Зона 0</em>
</p>

#### Настройка R15
```cisco
R15#conf t
R15(config)#interface gigabitEthernet 0/0
R15(config-if)#ip ospf 1 area 0
R15(config-if)#exit
R15(config)#interface gigabitEthernet 0/1
R15(config-if)#ip ospf 1 area 0
R15(config-if)#exit
R15(config)#end
R15#write memory
```

#### Настройка R14
```cisco
R14#conf t
R14(config)#interface gigabitEthernet 0/0
R14(config-if)#ip ospf 1 area 0
R14(config-if)#exit
R14(config)#interface gigabitEthernet 0/1
R14(config-if)#ip ospf 1 area 0
R14(config-if)#exit
R14(config)#end
R14#write memory
```

#### Настройка R13
```cisco
R13#conf t
R13(config)#interface gigabitEthernet 0/0
R13(config-if)#ip ospf 1 area 0
R13(config-if)#exit
R13(config)#interface gigabitEthernet 0/1
R13(config-if)#ip ospf 1 area 0
R13(config-if)#exit
R13(config)#end
R13#write memory
```

#### Настройка R12
```cisco
R12#conf t
R12(config)#interface gigabitEthernet 0/0
R12(config-if)#ip ospf 1 area 0
R12(config-if)#exit
R12(config)#interface gigabitEthernet 0/1
R12(config-if)#ip ospf 1 area 0
R12(config-if)#exit
R12(config)#end
R12#write memory
```

<br>
<br>

### Маршрутизаторы R12-R13 находятся в зоне 10. Дополнительно к маршрутам должны получать маршрут по умолчанию.
<br>
<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/33.jpg?raw=true">
  <br>
  <em>Зона 10</em>
</p>

#### Настройка R14
```cisco
R14#conf t
R14(config)#ip route 0.0.0.0 0.0.0.0 10.0.0.18
R14(config)#router ospf 1
R14(config-router)#default-information originate metric 10 metric-type 1
R14(config-router)#end
R14#write memory
```
#### Настройка R15
```cisco
R15#conf t
R15(config)#ip route 0.0.0.0 0.0.0.0 10.0.0.22
R15(config)#router ospf 1
R15(config-router)#default-information originate metric 100 metric-type 1
R15(config-router)#end
R15#write memory
```

#### Настройка R12
```cisco
R12#conf t
R12(config)#ip route 192.168.10.0 255.255.255.0 10.0.0.93
R12(config)#ip route 192.168.10.0 255.255.255.0 10.0.0.101
R12(config)#ip route 10.255.1.0 255.255.255.0 10.0.0.93
R12(config)#ip route 10.255.1.0 255.255.255.0 10.0.0.101
R12(config)#interface range gigabitEthernet 0/0-1
R12(config-if-range)#ip ospf 1 area 10
R12(config-if-range)#exit
R12(config)#router ospf 1
R12(config-router)#redistribute static subnets
R12(config-router)#passive-interface gigabitEthernet 0/0
R12(config-router)#passive-interface gigabitEthernet 0/1
R12(config-router)#exit
R12(config)#end
R12#write memory
```

#### Настройка R13
```cisco
R13#conf t
R13(config)#ip route 192.168.10.0 255.255.255.0 10.0.0.97
R13(config)#ip route 192.168.10.0 255.255.255.0 10.0.0.15
R13(config)#ip route 10.255.1.0 255.255.255.0 10.0.0.97
R13(config)#ip route 10.255.1.0 255.255.255.0 10.0.0.15
R13(config)#interface range gigabitEthernet 0/0-1
R13(config-if-range)#ip ospf 1 area 10
R13(config-if-range)#exit
R13(config)#router ospf 1
R13(config-router)#redistribute static subnets
R13(config-router)#passive-interface gigabitEthernet 0/0
R13(config-router)#passive-interface gigabitEthernet 0/1
R13(config-router)#exit
R13(config)#end
R13#write memory
```

<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/37.jpg?raw=true" width="600">
  <br>
  <em>R12 show ip route</em>
</p>
<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/38.jpg?raw=true" width="600">
  <br>
  <em>R13 show ip route</em>
</p>
<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/39.jpg?raw=true" width="600">
  <br>
  <em>R14 show ip route</em>
</p>
<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/310.jpg?raw=true" width="600">
  <br>
  <em>R15 show ip route</em>
</p>

<br>
<br>

### Маршрутизатор R19 находится в зоне 101 и получает только маршрут по умолчанию.
<br>

<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/311.jpg?raw=true">
  <br>
  <em>Зона 101</em>
</p>

#### Настройка R19
```cisco
R19#conf t
R19(config)#interface gigabitEthernet 0/0
R19(config-if)#ip ospf 1 area 101
R15(config-if)#exit
R19(config)#router ospf 1
R19(config-router)# area 101 stub
R19(config-router)#exit
R19(config)#end
R19#write memory
```
#### Настройка R14
```cisco
R14#conf t
R14(config)#interface gigabitEthernet 0/3
R14(config-if)#ip ospf 1 area 101
R14(config-if)#exit
R14(config)#router ospf 1
R14(config-router)#area 101 stub no-summary
R14(config)#end
R14#write memory
```
<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/312.jpg?raw=true" width="600">
  <br>
  <em>R19 show ip route</em>

<br>
<br>

### Маршрутизатор R20 находится в зоне 102 и получает все маршруты, кроме маршрутов до сетей зоны 101.
<br>

<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/313.jpg?raw=true">
  <br>
  <em>Зона 102</em>
</p>

#### Настройка R20
```cisco
R20#conf t
R20(config)#interface gigabitEthernet 0/0
R20(config-if)#ip ospf 1 area 102
R20(config-if)#exit
R20(config)#end
R20#write memory
```
#### Настройка R15
```cisco
R15#conf t
R15(config)#interface gigabitEthernet 0/3
R15(config-if)#ip ospf 1 area 102
R15(config-if)#exit
R15(config)#ip prefix-list AREA101 seq 5 deny 10.0.0.76/30
R15(config)#ip prefix-list AREA101 seq 10 deny 10.255.0.19/32
R15(config)#ip prefix-list AREA101 seq 20 permit 0.0.0.0/0 le 32
R15(config)#router ospf 1
R15(config-router)#area 102 filter-list prefix AREA101 in
R15(config-if)#exit
R15(config)#end
R15#write memory
```
<br>
<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/315.jpg?raw=true" width="600">
  <br>
  <em>R20 show ip route без filter-list</em>
  <br>
<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/314.jpg?raw=true" width="600">
  <br>
  <em>R20 show ip route c filter-list</em>
<br>
