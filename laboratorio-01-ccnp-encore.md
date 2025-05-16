**LABORATORIO DE CAPA3**

tareas:

* crear vlan 
* crear vtp
   * dominio
   * password
   * modo
* crear troncal
* crear subinterfaces en el router
* crear servidor dhcp en el router

1. Router
```
hostname R1
interface gi0/0.1
encapsulation dotq1 1 
ip address 192.168.1.1 255.255.255.0
! 
interface gi0/0.10
encapsulation dotq1 10
ip address 192.168.10.1 255.255.255.0
! 
interface gi0/0.20
encapsulation dotq1 20
ip address 192.168.20.1 255.255.255.0
!
interface gi0/0.30
encapsulation dotq1 30
ip address 192.168.30.1 255.255.255.0
!
interface gi0/0.40
encapsulation dotq1 40
ip address 192.168.40.1 255.255.255.0
!
interface gi0/0
no shutdown
!  
ip dhcp pool lan1
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 192.168.40.40
!   
ip dhcp pool lan10
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 192.168.40.40
!    
ip dhcp pool lan20
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 192.168.40.40
! 
ip dhcp pool lan30
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 192.168.40.40
!     
ip dhcp pool lan40
network 192.168.40.0 255.255.255.0
default-router 192.168.40.1
dns-server 192.168.40.40
!       
ip dhcp excludeda-address 192.168.1.1
ip dhcp excludeda-address 192.168.10.1
ip dhcp excludeda-address 192.168.20.1
ip dhcp excludeda-address 192.168.30.1
ip dhcp excludeda-address 192.168.40.1
!
```
2. Switch 1

```
hostname SW1
vla 10
name vlan10
!
vlan 20
name vlan20
!
vlan 30
name vlan30
!
vlan 40
name vlan40
!
vtp domain cisco
vtp password cisco
vtp mode server 
!
interface range gi0/1-2
switchport mode trunk
switchport nonegotiate //
exit
!
interface fa0/1
swithcport mode access
switchport access vlan 10
!
```

3. Switch 2

```
hostname SW2
!
vtp domain cisco
vtp password cisco
vtp mode client
!
interface range gi0/1-2
switchport mode trunk
switchport nonegotiate //
exit
!
interface fa0/1
swithcport mode access
switchport access vlan 10
!
```

4. Switch 3
```
hostname SW3
!
vtp domain cisco
vtp password cisco
vtp mode client
!
interface range gi0/1-2
switchport mode trunk
switchport nonegotiate //buenas practicas
exit
!
interface fa0/1
swithcport mode access
switchport access vlan 10
!
```

























































