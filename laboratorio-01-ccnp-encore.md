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

5. Creamos la vlan 7 como vlan nativa en cada swittch,preferible comenzar de abajo hacia arriba comernzar de sw3 ,sw2 y luego sw1 para configurar las troncales con la vlan nativa

```
vlan 7
name nativa
!
interface range gigabitEthernet 0/1-2
switchport trunk allowed vlan add 7
switchport trunk native vlan 7   // se producira un mismatch de vlan nativa entre los switches
				    esto no afecta al servicio de la red,ni se pierde gestion del switch
				    pero si mostrara logs de mismastch en la consola del switch.
				    para solucionar configurar vlan native en la interface troncal	
```

6.vamos agregar un servidor vlan40 en la fa0/3 del SW1 y fa0/4 del SW3
  pasos
  * asignar la vlan 40 en el puerto de cada switch
  * configurar el servidor dns
  * confgiurar el servidor http

```
servidor DNS ip 192.168.40.40 name www.cloudlab.com address:192.168.40.41
servidor HTTP ip 192.168.40.41 index borramos Cisco Packet Tracer y lo ponemos cloud-lamb
```  	
7. desde una pc validamos ping y 192.168.40.41 y deberiamos acceder a la pagina


![image](https://github.com/user-attachments/assets/bb89f62c-bc6e-46c0-bb38-4fc247eacbfb)

![image](https://github.com/user-attachments/assets/acd3e92b-e0be-4e84-a8c9-49ba4d126df2)

![image](https://github.com/user-attachments/assets/e5c521f2-8dce-4b91-8b5b-37d9a51c9bb7)

![image](https://github.com/user-attachments/assets/46ffc5fb-0df8-45af-b66f-407b196d9df7)

![image](https://github.com/user-attachments/assets/75179899-9cc3-48ec-aba1-55708c0bbbe5)





















































