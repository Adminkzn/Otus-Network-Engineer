## Домашнее задание №3
#### OSPF

<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/31.jpg?raw=true">
</p>

Цель:

Настроить OSPF в офисе Москва, разделить сеть на зоны и настроить фильтрацию между зонами.


#### Маршрутизаторы R14-R15 находятся в зоне 0 - backbone.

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
write memory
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
write memory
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
write memory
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
write memory
```

#### Маршрутизаторы R12-R13 находятся в зоне 10. Дополнительно к маршрутам должны получать маршрут по умолчанию.

#### Настройка R12
```cisco
R12#conf t
R12(config)#interface range gigabitEthernet 0/0-1
R12(config-if-range)#ip ospf 1 area 10
R12(config-if-range)#exit
R12(config)#router ospf 1
R12(config-router)#passive-interface gigabitEthernet 0/0
R12(config-router)#passive-interface gigabitEthernet 0/1
R12(config-router)#exit
R12(config)#end
write memory
```

#### Настройка R13
```cisco
R13#conf t
R13(config)#interface range gigabitEthernet 0/0-1
R13(config-if-range)#ip ospf 1 area 10
R13(config-if-range)#exit
R13(config)#router ospf 1
R13(config-router)#passive-interface gigabitEthernet 0/0
R13(config-router)#passive-interface gigabitEthernet 0/1
R13(config-router)#exit
R13(config)#end
write memory
```
