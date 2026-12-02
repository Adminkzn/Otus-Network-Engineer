## Домашнее задание №3
#### OSPF

<p align="center">
  <img src="https://github.com/Adminkzn/Otus-Network-Engineer/blob/main/Pro/Lab3/img/31.jpg?raw=true">
</p>

Цель:

Настроить OSPF в офисе Москва, разделить сеть на зоны и настроить фильтрацию между зонами.


#### Маршрутизаторы R14-R15 находятся в зоне 0 - backbone.

Настройка R14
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
Настройка R14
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
