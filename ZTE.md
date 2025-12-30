## Параметры линии и статистика отключений

`show gpon onu state gpon-olt_1/6/3`  - состояние абонентов на сплиттере  
```cfg
OnuIndex               Admin State  OMCC State   O7 State     Phase State
----------------------------------------------------------------------------
gpon-onu_1/13/5:1      enable       enable       operation    working
gpon-onu_1/13/5:2      enable       disable      unknown      LOS
gpon-onu_1/13/5:3      enable       disable      unknown      OffLine
```
* working - рабочие абоненты
* LOS - горит LOS на модеме
* DyingGasp - ушел по питанию
* Offline - модем выключен

`show pon power onu-rx gpon-olt_1/2/4` - оптические параметры абонетов на сплиттере
```cfg
Onu                 Rx power
------------------------------------
gpon-onu_1/13/5:1   -19.508(dbm)
gpon-onu_1/13/5:2   -24.686(dbm)
```
`show pon power attenuation gpon-onu_1/15/7:2` - оптические параметры ONU (затухание)  
```cfg
           OLT                  ONU              Attenuation
--------------------------------------------------------------------------
 up      Rx :-21.742(dbm)      Tx:2.253(dbm)        23.995(dB)
 down    Tx :3.417(dbm)        Rx:-19.208(dbm)      22.625(dB)
```
`show gpon onu distance gpon_onu_1/5/2:9` - расстояние до клиента 

`show gpon onu baseinfo gpon-olt_1/14/11` - список оборудования по блоку  
```cfg
OnuIndex            Type        Mode    AuthInfo                State
-------------------------------------------------------------------------------
gpon-onu_1/14/11:1  ZTEG-F620   sn      SN:ZTEGCXXXXXXX         ready
gpon-onu_1/14/11:2  ZTEG-F660   sn      SN:ZTEGCXXXXXXX         ready
gpon-onu_1/14/11:3  MA670       sn      SN:DPDP4XXXXXXX         ready
gpon-onu_1/14/11:4  MA670V3-U   sn      SN:DPDPCXXXXXXX         ready
```

`show card` - Состояние плат
```cfg
Rack Shelf Slot CfgType RealType Port  HardVer SoftVer         Status
-------------------------------------------------------------------------------
1    1     0    PRWG    PRWG     0     090301                  INSERVICE
1    1     1    GTGH    GTGHG    16    140901  V4.3P7          INSERVICE
1    1     2    SCXN    SCXN     4     120902  V4.3P7          STANDBY
```
> inservice - все в норме, hwonline - плата зависла.

##  Информация по ONU 

`show gpon onu detail-info gpon-onu_1/8/1:17` - детальная информация по ONU (разрывы и прочее)
```cfg
ONU interface:         gpon-onu_1/6/3:1
  Name:                ONU-3:1
  Type:                MA670
  State:               ready
  Admin state:         enable
  Phase state:         working
  Authentication mode: sn
  SN Bind:             enable with SN check
  Serial number:       DPDPBBAA668
  Password:
  Device ID:
  Description:         ONU-3:1
  Vport mode:          gemport
  DBA Mode:            Hybrid
  ONU Status:          enable
  OMCI BW Profile:     enable
  Line Profile:        N/A
  Service Profile:     N/A
  Alarm Profile:       N/A
  Performance Profile: N/A
  ONU Distance:        5555m
  Online Duration:     232h 19m 43s //Uptime
  FEC:                 none
  1PPS+ToD:            disable
------------------------------------------
       Authpass Time          OfflineTime             Cause
   1   2024-12-03 18:04:38    2024-12-03 18:04:48     DyingGasp
   2   2024-12-03 18:06:20    2024-12-03 21:57:06     DyingGasp
```

Обращать внимание на  Phase state должно быть working.  
> Для ZTE причина по которой модем уходит в оффлайн не всегда соответствует. Может быть DyingGasp при LOS. 

Статусы оффлайна:  
- ONT is reset by ONT command - Ресет с OLT
- ONT is reset by ONT reset button - Ресет с кнопки модема
- LOS - горит LOS на модеме
- DyingGasp - Ушел по питанию

Для многопортовика MDU ZXA10 F820 / F821:  
```cfg
ONU interface:         gpon-onu_1/12/7:2
  Name:                ********
  Type:                F821-P32E8
  State:               ready
  Configured channel:  auto
  Current channel:     1(GPON)
  Admin state:         enable
  Phase state:         DyingGasp
  Config state:        success
  Authentication mode: sn
  SN Bind:             enable with SN check
  Serial number:       ZTEG900XXXXA
  Password:
  Description:         ********
  Vport mode:          gemport
  DBA Mode:            Hybrid
  ONU Status:          enable
  OMCI BW Profile:
  Line Profile:        MDU_ZTE
  Service Profile:     MDU_ZTE
  ONU Distance:        460m
  Online Duration:     0h 0m 0s
  FEC:                 none
  FEC actual mode:     none
  1PPS+ToD:            disable
  Auto replace:        disable
  Multicast encryption:disable
  Multicast encryption current state:N/A
------------------------------------------
       Authpass Time          OfflineTime             Cause
   1   2023-03-27 01:26:17    2023-08-02 07:14:44     DyingGasp
   2   2023-08-02 07:18:11    2024-02-01 11:28:51     LOS
```
### Задействованные порты
`show gpon remote-onu interface eth gpon-onu_1/4/7:18` - задейств. порты [eth/pots/wifi]  
```cfg
Interface:     eth_0/1
Speed status:  full-1000
Operate status:enable  –> должен быть enable
Admin status:  unlock  –> должно быть unlock
Arc:           0
Arc-interval   0
Expect-type:   0
Speed config:  auto
Eth-loop:      disable
Max-frame:     1632
Pause-time:    0
Wiring :       dce
BridgeOrIP:    either
PPPOE-filter:  disable
Power-control: disable
```

### MAC-адреса 
`show mac gpon onu gpon-onu_1/6/3:25` 
```cfg
Total mac address : 2

Mac address      Vlan   Type      Port                         Vc
------------------------------------------------------------------------
3c46.XXXX.1668   1546   Dynamic   gpon-onu_1/6/3:1          vport 1
3c46.XXXX.1668   1222   Dynamic   gpon-onu_1/6/3:1          vport 3
```  

**Показать MAC адреса в реальном времени**
`show mac-real-time gpon onu gpon-onu_1/6/3:25`
```cfg
Total mac address : 3

Mac address      Vlan   Type      Port                         Vc
------------------------------------------------------------------------
f864.XXXX.b3c1   1222   Dynamic   gpon-onu_1/6/3:1         vport 3
7497.XXXX.b481   1000   Dynamic   gpon-onu_1/6/3:1         vport 2
f864.XXXX.b3c0   3341   Dynamic   gpon-onu_1/6/3:1         vport 1
```

### Посмотреть трафик
`show interface gpon-onu_1/4/2:9` посмотреть трафик, скорость, загрузку канала  
```cfg
ONU statistic:
   Input rate :                332 Bps                3 pps
   Output rate:                859 Bps                7 pps
   Input bandwidth throughput :0.0%
   Output bandwidth throughput: N/A
Interface peak rate:
   Input peak rate :           14818459 Bps            11727 pps
   Output peak rate:           28246961 Bps            45669 pps
Total statistic:
  Input:
    Bytes:570473112402         Packets:2622924893
  Output:
    Bytes:2574412910108        Packets:3352992688
```

### PPPoE
`show gpon remote-onu pppoe gpon-onu_1/4/7:18` - статус PPPoE  (проверить сессия поднимается с порта клиента)
```cfg
hostid:             1
  NAT:              enable
  Mode:             auto
  Connect:          always
  Release timer:    1200 (s)
  Username:         170XXXXXXXX0001@beltel.by
  Password:         123456789
  Status:           unconfigured
  Online duration:  0 (s)
```

### Маршрутизация

#### Пинг, трассировка, ARP
**ping с OLT**  
```cfg
PING 10.23.11.101 (10.23.11.101): 56 data bytes
64 bytes from 10.23.11.101: seq=0 ttl=64 time=0.449 ms
```

**Трассировка с OLT**  
traceroute 192.168.5.50
```cfg
traceroute to 192.168.5.50(192.168.5.50),30 hops max,38 byte packets
1 192.168.5.50 0.954 ms 0.473 ms 0.189 ms
```

`show arp` либо 'show arp 10.65.0.1' можно указывать без IP  
```cfg
show arp 
     IP                    Hardware               External Internal
  Address      Age(min)    Address      Interface  VlanID   VlanID
--------------------------------------------------------------------------------
10.65.0.1        0     e8bd.d102.8a60  vlan133      133     N/A
10.65.0.2        -     4cac.0add.e3eb  vlan133      133     N/A
```

#### IP, DNS, Gateway (Маршрутизация) 
`show gpon remote-onu ip-host gpon-onu_1/17/4:1` 
```cfg
Host ID:            1
Host name:          omci_ipv4_pppoe_1
Identify:
IP addres:          0.0.0.0
Mask:               0.0.0.0
Gateway:            0.0.0.0
Primary DNS:        0.0.0.0
Second DNS:         0.0.0.0
DHCP enable:        disable
Ping response:      disable
Traceroute response:disable
MAC address:        28ff.3e53.8c0a
Current IP address: 100.123.16.XX
Current mask:       255.255.255.255
Current gateway:    100.123.0.XX
Current primary DNS:194.158.196.245
Current second DNS: 86.57.255.149
Domain name:

Host ID:            2
HostName:
Identify:
IP:                 0.0.0.0
Mask:               0.0.0.0
Gateway:            0.0.0.0
Primary DNS:        0.0.0.0
Second DNS:         0.0.0.0
DHCP-enable:        true
Ping-response:      true
Traceroute-response:true
MAC:                3c46.453e.AAAA
CurIP:              10.XXX.4.102
CurMask:            255.255.224.0
CurGateway:         10.XXX.0.1
CurPriDNS:          10.AAA.0.14
CurSecDNS:          10.AAA.0.13
DomainName:
```

> Для MA670 не будет отображать корректно данные для интернета, будут стоять 0.0.0.0 при верно настроенном оборудовании!

**Firewall**  
`show gpon remote-onu firewall gpon-onu_1/9/3:18`  
```
State:disable
```

## Конфигурация

Режимы конфигурации:  
1. Global configuration mode  
```
ZXAN#configure terminal
Enter the configuration commands, one per line. End with CTRL/Z.
ZXAN(config)#
```

2. PON configuration mode and configure ONU type  
```
ZXAN(config)#pon
ZXAN(config-pon)#onu-type ZTEG-F820 gpon
```

3. Configure ONU port type  
```
ZXAN(config-pon)#onu-type-if ZTEG-F820 eth_0/1-24
ZXAN(config-pon)#exit
ZXAN(config)#
```

**Посмотреть конфиг ONU**
  
`show onu running config gpon-onu_1/8/6:17` - посмотреть конфиг ONU (сверить пароль услуги) 
```cfg
pon-onu-mng gpon-onu_1/8/6:17
  flow 6 switch switch_0/1
  flow mode 1 tag-filter vid-filter untag-filter discard
  flow mode 6 tag-filter vid-filter untag-filter discard
  flow 1 priority 0 vid 3318
  flow 6 priority 0 vid 182
  gemport 1 flow 1
  gemport 6 flow 6
  switchport-bind switch_0/1 iphost 1
  switchport-bind switch_0/1 iphost 3
  ip-host 3 dhcp-enable true ping-response true traceroute-response true
  pppoe 1 nat enable user 1705010000003@beltel.by password 112233
  vlan-filter-mode iphost 1 tag-filter prio-vid-filter untag-filter discard
  vlan-filter-mode iphost 3 tag-filter prio-vid-filter untag-filter discard
  vlan-filter iphost 1 priority 0 vid 3318
  vlan-filter iphost 3 priority 0 vid 182
  vlan port eth_0/1 mode tag vlan 3318
  veip 1 port udp 1000 host 3
  security-mng 2 state enable ingress-type lan protocol telnet
!
```
`show run interface gpon-onu_1/8/6:17` - Просмотр конфигурацию интерфейса для ONU
```cfg
Building configuration...
!
interface gpon-onu_1/8/6:17
  tcont 1 profile UP-PPPoE-20MB
  tcont 6 profile TR069-UP
  gemport 1 name gemport-1 unicast tcont 1 dir both
  gemport 6 name gem6 unicast tcont 6 dir both
  switchport mode hybrid vport 6
  switchport mode hybrid vport 1
  service-port 1 vport 1 user-vlan 3318 vlan 3318
  service-port 6 vport 6 user-vlan 182 vlan 182
  port-location format dsl-forum sport 1,6
  dhcp-option82 enable sport 6
  dhcp-option82 trust true replace sport 6
  pppoe-plus enable sport 1
  pppoe-plus trust true replace sport 1
  traffic-profile DOWN-PPPOE-40MB vport 1 direction egress
!
end
```

- service — задает параметры сервиса, например подключение к интернет, фактически это создание IP-хоста на ONU.  
- ip-host — включаем на созданном хосте протокол DHCP.  
- security-mng — правила безопасности, разрешающее получить удаленный доступ на ONU.  
- sip-service – привязка к услуге аппарата подключенного в порт pots_0/1.  

Режимы конфигурации портов:  
- Режим "Transparent"  Прозрачный VLAN (Transparent VLAN) в контексте сетей относится к технологии, при которой устройства в сети могут передавать VLAN-теги (например, 802.1Q) без их обработки или изменения коммутатором.
- Режим "Trunk" относится к нескольким VLAN и может принимать и отправлять кадры одновременно в нескольких VLAN. Обычно используется для соединения коммутаторов.
- Режим "Hybrid" в VLAN (Virtual Local Area Network) означает, что порт может одновременно обрабатывать как тегированный, так и нетегированный трафик. 
> Подробнее на [NAG.wiki](https://nag.wiki/display/DOC/01.+VLAN)

### Примеры конфигураций
**Пример конфигурации с IPTV, IMS, Inet(PPPoE)**  
```cfg
pon-onu-mng gpon-onu_1/8/6:16
  voip protocol sip
  flow 2 switch switch_0/1
  flow 3 switch switch_0/1
  flow 6 switch switch_0/1
  flow mode 1 tag-filter vid-filter untag-filter discard
  flow mode 2 tag-filter vid-filter untag-filter discard
  flow mode 3 tag-filter vid-filter untag-filter discard
  flow mode 6 tag-filter vid-filter untag-filter discard
  flow 1 priority 0 vid 3318
  flow 2 priority 4 vid 1000
  flow 3 priority 5 vid 1222
  flow 6 priority 0 vid 182
  gemport 1 flow 1
  gemport 2 flow 2
  gemport 3 flow 3
  gemport 6 flow 6
  switchport-bind switch_0/1 iphost 1
  switchport-bind switch_0/1 iphost 2
  switchport-bind switch_0/1 iphost 3
  ip-host 2 dhcp-enable true ping-response true traceroute-response true
  ip-host 3 dhcp-enable true ping-response true traceroute-response true
  pppoe 1 nat enable user 170500000000001@beltel.by password 123456789
  vlan-filter-mode iphost 1 tag-filter prio-vid-filter untag-filter discard
  vlan-filter-mode iphost 2 tag-filter prio-vid-filter untag-filter discard
  vlan-filter-mode iphost 3 tag-filter prio-vid-filter untag-filter discard
  vlan-filter iphost 1 priority 0 vid 3318
  vlan-filter iphost 2 priority 5 vid 1222
  vlan-filter iphost 3 priority 0 vid 182
  sip-agent 2 proxy-server ims.beltel.by::ims.beltel.by outbound-proxy 10.24.0.9::10.24.0.41 primary-dns 0.0.0.0 tcpudp-port 5060 host 2
  sip-user pots_0/1 sip-agent 2 user-aor +375172010000 username +3752010000@ims.beltel.by password 12345678
  vlan port eth_0/1 mode tag vlan 3318
  vlan port eth_0/2 mode tag vlan 3318
  vlan port eth_0/3 mode tag vlan 3318
  vlan port eth_0/4 mode hybrid def-vlan 1000 def-prio 4
  vlan port eth_0/4 vlan 1000
  dhcp-ip ethuni eth_0/4 from-internet
  multicast vlan add vlanlist 1000
  multicast vlan tag-strip port eth_0/4 enable
  veip 1 port udp 1000 host 3
  security-mng 2 state enable ingress-type lan protocol telnet
!
```
на интерфейсе  
```cfg
Building configuration...
!
interface gpon-onu_1/8/6:16
  tcont 1 profile UP-PPPoE-20MB
  tcont 2 profile UP-IPTV-1MB
  tcont 3 profile UP-VoIP-512KB
  tcont 6 profile TR069-UP
  gemport 1 name gemport-1 unicast tcont 1 dir both
  gemport 2 name gemport-2 unicast tcont 2 dir both
  gemport 3 name gemport-3 unicast tcont 3 dir both
  gemport 6 name gem6 unicast tcont 6 dir both
  switchport mode hybrid vport 1
  switchport mode hybrid vport 2
  switchport mode hybrid vport 3
  switchport mode hybrid vport 6
  service-port 1 vport 1 user-vlan 3318 vlan 3318
  service-port 2 vport 2 user-vlan 1000 vlan 1000
  service-port 3 vport 3 user-vlan 1222 vlan 1222
  service-port 6 vport 6 user-vlan 182 vlan 182
  port-location format dsl-forum sport 1-3,6
  dhcp-option82 enable sport 2-3,6
  dhcp-option82 trust true replace sport 2-3,6
  pppoe-plus enable sport 1
  pppoe-plus trust true replace sport 1
  igmp  fast-leave enable vport 2
  igmp  max-groups 1024 vport 2
  traffic-profile DOWN-PPPOE-40MB vport 1 direction egress
  traffic-profile DOWN-IPTV-20MB vport 2 direction egress
  traffic-profile DOWN-VOIP-320KB vport 3 direction egress
!
end
```

**Пример конфигурации с Видеоконтроль, IMS, Inet(PPPoE)**  
```cfg
pon-onu-mng gpon-onu_1/7/2:12
  voip protocol sip
  flow 3 switch switch_0/1
  flow 6 switch switch_0/1
  flow 10 switch switch_0/1
  flow mode 1 tag-filter vid-filter untag-filter discard
  flow mode 3 tag-filter vid-filter untag-filter discard
  flow mode 6 tag-filter vid-filter untag-filter discard
  flow mode 10 tag-filter vid-filter untag-filter discard
  flow 1 priority 0 vid 1908
  flow 3 priority 5 vid 1221
  flow 6 priority 0 vid 132
  flow 10 priority 4 vid 3336
  gemport 1 flow 1
  gemport 3 flow 3
  gemport 6 flow 6
  gemport 10 flow 10
  switchport-bind switch_0/1 iphost 1
  switchport-bind switch_0/1 iphost 2
  switchport-bind switch_0/1 iphost 3
  ip-host 2 dhcp-enable true ping-response true traceroute-response true
  ip-host 3 dhcp-enable true ping-response true traceroute-response true
  pppoe 1 nat enable user 175000000000001@beltel.by password 12345678
  vlan-filter-mode iphost 1 tag-filter prio-vid-filter untag-filter discard
  vlan-filter-mode iphost 2 tag-filter prio-vid-filter untag-filter discard
  vlan-filter-mode iphost 3 tag-filter prio-vid-filter untag-filter discard
  vlan-filter iphost 1 priority 0 vid 1908
  vlan-filter iphost 2 priority 5 vid 1221
  vlan-filter iphost 3 priority 0 vid 132
  sip-agent 2 proxy-server ims.beltel.by::ims.beltel.by outbound-proxy 10.24.0.9::10.24.0.41 primary-dns 0.0.0.0 tcpudp-port 5060 host 2
  sip-user pots_0/1 sip-agent 2 user-aor +375172010000 username +375172010000@ims.beltel.by password 1234567
  vlan port eth_0/1 mode tag vlan 1908
  vlan port eth_0/2 mode tag vlan 3336 priority 4
  dhcp-ip ethuni eth_0/2 from-internet
  veip 1 port udp 1000 host 3
  security-mng 2 state enable ingress-type lan protocol telnet
!
```

Пример конфигурации Для MA670V3-U  
```cfg
interface gpon-onu_1/15/2:14

  ==Configured by profile: MA670V3-U==
  tcont 1 profile UP-PPPoE-20MB
  tcont 2 profile UP-IPTV-1MB
  tcont 3 profile HomeWiFi-UP
  tcont 4 profile TR069-UP
  tcont 5 profile VoIP-UP
  tcont 6 profile Ohrana-UP
  tcont 7 profile UNIVERSAL
  gemport 1 name gemport-1 tcont 1
  gemport 2 name gemport-2 tcont 2
  gemport 3 name gemport-3 tcont 3
  gemport 4 name gemport-4 tcont 4
  gemport 5 name gemport-5 tcont 5
  gemport 6 name gemport-6 tcont 6
  gemport 7 name gemport-7 tcont 7
  gemport 10 name gemport-10 tcont 7
  ==End==

  service-port 1 vport 1 user-vlan 10 vlan 1785 new-cos 2 egress DOWN-PPPOE-40MB
  service-port 2 vport 2 user-vlan 20 vlan 1000 new-cos 4 egress DOWN-IPTV-20MB
  service-port 4 vport 4 user-vlan 40 vlan 121 new-cos 0
  service-port 5 vport 5 user-vlan 50 vlan 1231 new-cos 5 egress DOWN-VOIP-320KB
  port-identification operator-profile IPTV sport 2
  port-identification operator-profile TR069 sport 4
  dhcpv4-l2-relay-agent enable sport 2
  dhcpv4-l2-relay-agent trust true replace sport 2
  dhcpv4-l2-relay-agent enable sport 4
  dhcpv4-l2-relay-agent trust true replace sport 4
  dhcpv4-l2-relay-agent enable sport 5
  dhcpv4-l2-relay-agent trust true replace sport 5
  igmp fast-leave enable vport 2
!
end
```

### Настройка в router
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/6/7:25
(gpon-onu-mng)#switchport-bind switch_0/1 iphost 1
(gpon-onu-mng)#pppoe 1 nat enable user 176000999990001@beltel.by password 123123123
(gpon-onu-mng)#vlan-filter-mode iphost 1 tag-filter prio-vid-filter untag-filter discard
(gpon-onu-mng)#vlan-filter iphost 1 priority 0 vid 3114
```

Снять PPPoE  
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/6/7:25
(gpon-onu-mng)#pon-on-mng
(gpon-onu-mng)#no pppoe 1
```

### Настройка в bridge
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/6/7:25
(gpon-onu-mng)#no switchport-bind iphost 1
(gpon-onu-mng)#no pppoe 1
(gpon-onu-mng)#no vlan-filter-mode iphost 1
(gpon-onu-mng)#no vlan-filter iphost 1 priority 0 vid 2023
```
> vid 2023 - влан рррое

### Настроить порт на услугу

Сперва проверить конфиг `show onu running config gpon-onu_1/7/4:18` и найти нужный VLAN услуги
```
  ==Configured by profile: ZTEG-F660==
  service PPPoE gemport 1 iphost 1 vlan 10
  service IPTV gemport 2 vlan 20
  service HomeWifi gemport 3 vlan 30
  service TR069 gemport 4 iphost 3 vlan 40
  service VOIP gemport 5 iphost 2 vlan 50
  service Ohrana gemport 6 vlan 60
```

### Настроить 4-й порт
**4-й порт на Internet (vlan может отличаться в зависимости от OLT)**   
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/7/4:18
(gpon-onu-mng)#vlan port eth_0/4 mode tag vlan 10
end
```

**4-й порт на IPTV + multicast**  
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/7/4:18
(gpon-onu-mng)#vlan port eth_0/4 mode tag vlan 20 
(gpon-onu-mng)#vlan port eth_0/4 mode hybrid def-vlan 1000 def-prio 4
(gpon-onu-mng)#dhcp-ip ethuni eth_0/4 from-internet
end
```

**4-й порт на IPTV + multicast(Вариант 2)**  
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/7/4:18
(gpon-onu-mng)#vlan port eth_0/4 mode tag vlan 20 либо (gpon-onu-mng)#vlan port eth_0/4 vlan 1000
(gpon-onu-mng)#vlan port eth_0/4 mode hybrid def-vlan 1000 def-prio 4
(gpon-onu-mng)#dhcp-ip ethuni eth_0/4 from-internet
end
```

**Заблокировать порт 3**  
```cfg
#config t
(config)#pon-onu-mng gpon-onu_1/4/1:2
(gpon-onu-mng)#interface eth eth_0/3 state lock
```

**Разблокировать порт 3**  
```cfg
#config t
(config)#pon-onu-mng gpon-onu_1/4/1:2
(gpon-onu-mng)#interface eth eth_0/3 state unlock
```

> Не забыть добавить Multicast если его нету
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/7/4:18
(gpon-onu-mng)#multicast vlan add vlanlist 1000 – если мультикаста нет вообще
(gpon-onu-mng)#multicast vlan tag-strip port eth_0/4 enable
end
```

**Удалить услугу с 4-го порта**  
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/7/4:18
no vlan port eth_0/4 mode
no vlan port eth_0/4 vlan 1000
end
```

**Снять DHCP с 4-го порта**  
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/7/4:18
dhcp-ip ethuni eth_0/4 from-internet
end
```

**Вернуть DHCP на 4-й порт**  
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/7/4:18
dhcp-ip ethuni eth_0/4 from-onu
end
```

### Выключить/включить логический порт на OLT
**Включить**  
```cfg
#conf t
(config)#interface gpon-onu_1/8/7:1
(config-if)#shutdown   
```
**Выключить**  
```cfg
#conf t
(config)#interface gpon-onu_1/8/7:1
(config-if)#no shutdown 
```

### Выключить/включить порт Ethernet на ONT
```cfg
config t
Enter configuration commands, one per line.  End with CTRL/Z.
pon-onu
pon-onu-mng gpon-onu_1/1/8:5
```
далее выключить интерфейс **eth2**  
`(gpon-onu-mng)# interface eth eth_0/2 state lock`  

либо включить интерфейс **eth2**  
`(gpon-onu-mng)# interface eth eth_0/2 state unlock`

### Option 82
Ошибка Операция не выполнена: не найдена option82 в TR-069! - сделать ресет модема  

`show dhcp-option82 port gpon-onu_1/1/1:1` - проверить активна ли [option 82](https://nag.wiki/pages/viewpage.action?pageId=25107767) на ONU

### TR-69
Если мак ТР на OLT есть, а в управлении не опрашивается, проверить есть ли строчка ниже в конфиге.   
Если ее нет попробовать прописать, и должен ONU опрашиваться после этого.  
```
#conf t
(config)#pon-onu-mng gpon-onu_1/7/4:18
(gpon-onu-mng)veip 1 port udp 1000 host 3
(gpon-onu-mng)reboot
end
```  

## Multicast

**Проверить мультикаст**  
`show gpon remote-onu multicast vlan gpon-onu_1/9/3:18`  
```
multicast vlan:    1000
```

Добавить мультикаст  
```cfg
configure terminal
(config)#igmp mvlan 1000 receive-port gpon-onu_1/4/5:1 vport 2
```

Добавление 1000 VLANa на любой Ethernet-порт модема  
```cfg
configure terminal
(config)#pon-onu-mng gpon-onu_0/0/0:0
(gpon-onu-mng)#vlan port eth_0/4 mode hybrid def-vlan 1000 def-prio 4
(gpon-onu-mng)#vlan port eth_0/4 vlan 1000
(gpon-onu-mng)#dhcp-ip ethuni eth_0/4 from-internet
(gpon-onu-mng)#multicast vlan add vlanlist 1000 – если мультикаста нет вообще
(gpon-onu-mng)#multicast vlan tag-strip port eth_0/4 enable
```

## VLAN

**Показать созданные VLAN на OLT**  
`#show vlan summary`
```
All created vlan num: 44
Details are following:
    1,129,310,359,911,1000,1228,1230,2500-2510,2520,3962
```

**Показать все ONU на которых настроен указанный VLAN**  
`show vlan 1000`  
```cfg
vlanid          :1000
name            :VLAN1000
description     :N/A
multicast-packet:drop-unknown
tpid            :0x8100
vlan connect    :disable
port(untagged):

port(tagged):
  gpon-onu_1/2/1:2,32:2,2:2-3,5,9,19-20:2
  gpon-onu_1/2/2:21,23-25,29-30:2,3:3,5:2
  gpon-onu_1/2/3:6,8-14:2
```

**Удаление Vlan на OLT**  
```cfg
configure terminal
(config)#interface gpon-onu_0/0/0:0
(config-if)#no tcont 0
```

**Удаление Vlan на ONT**  
```cfg
configure terminal
(config)#pon-onu-mng gpon-onu_0/0/0:0
(gpon-onu-mng)#no flow 0
```

## Профиль

Проверка профилей созданных на OLT  
`show traffic-profile`
```
-----------------------------------------------------------------
No. 1 profile : OHRANA
-----------------------------------------------------------------
No. 2 profile : DOWN-VPN
-----------------------------------------------------------------
No. 3 profile : DOWN-MNGMNT
-----------------------------------------------------------------
No. 4 profile : DOWN-VOIP-6MB
-----------------------------------------------------------------
No. 5 profile : HOMEWIFI-DOWN
-----------------------------------------------------------------
No. 6 profile : DOWN-IPTV-20MB
-----------------------------------------------------------------
No. 7 profile : DOWN-VPN-24576
-----------------------------------------------------------------
No. 8 profile : DOWN-PPPOE-40MB
-----------------------------------------------------------------
No. 9 profile : DOWN-VOIP-320KB
```

**Корректировка профиля**  
```cfg
configure terminal
(config)#interface gpon-onu_0/0/0:0
(config-if)#tcont 1 name tcont1 profile UP-PPPoE-50MB
(config-if)#traffic-profile DOWN-PPPOE-100MB vport 1 direction egress
``` 

## VoIP (POTS)

### Статус линии
`show gpon remote-onu voip-linestatus gpon-onu_1/9/3:18`
```cfg

Interface:          pots_0/1
Code used:          PCMU
Service status:     registered
Session type:       none
Call period 1:      0
            2:      0
Call dest address 1:0
                  2:0

Interface:          pots_0/2
Code used:          N/A
Service status:     N/A
Session type:       N/A
Call period 1:      0
            2:      0
Call dest address 1:0
                  2:0
```

### Настроить телефонию вручную 
```cfg
conf t
pon-onu-mng gpon-onu_1/7/4:20
no sip-user pots_0/1
sip-user pots_0/1 sip-agent 2 user-aor +375172421200 username +375172421200@ims.beltel.by password 12345678
sip-user pots_0/2 sip-agent 2 user-aor +375172421202 username +375172421202@ims.beltel.by password 12345678
```

Пример отличия конфигурации для разных OLT
```cfg
sip-user pots_0/1 sip-agent 2 user-aor +375172421202 username +375172421202@ims.beltel.by password 12345678
sip-service pots_0/1 profile VOIP-SIP1 userid +375172421202 username +375172421202@ims.beltel.by password 12345678
```
> Конфиг вводить вручную, копипаста не сработает

Если выдает **Voip-ip not exist, please create first** - Необходимо прописать VoIP сервис.  
```cfg
conf t
pon-onu-mng gpon-onu_1/7/4:20
service VOIP gemport 5 iphost 2 vlan 50
```

### Снять телефонию с порта 
```cfg
(config)#pon-onu-mng gpon-onu_1/6/7:25
(gpon-onu-mng)#no sip-user pots_0/1
``` 

### Двойная регистрация, проверить по ARP таблице
`show arp` либо 'show arp 10.65.0.1' можно указывать без IP  
```cfg
show arp 
     IP                    Hardware               External Internal
  Address      Age(min)    Address      Interface  VlanID   VlanID
--------------------------------------------------------------------------------
10.65.0.1        0     e8bd.d102.8a60  vlan133      133     N/A
10.65.0.2        -     4cac.0add.e3eb  vlan133      133     N/A
```

## Прошивка
`show gpon remote-onu equip gpon-onu_1/2/2:17` - версия ONT 
```cfg
Vendor ID:                 ZTEG 
Version:                   V1.1.01 
SN:                        ZTEGC11F4854 
Admin status:              unlock 
Battery monitor:           false 
Security mode:             aes 
Product code:              0 
Total priority queue num:  64 
Total traffic schedule num:8 
Traffic management option: priority-rate-controlled 
Operate status:            enable 
Equipment ID:              F670LV1.1.01 
OMCC version:              a2 
Security capability:       aes
Model:                     F670LV1.1.01
Survival time:             N/A
Total GEM port num:        256
System uptime:             0
Region code:               N/A
Product SN:                N/A
Chip info:                 0
```
**MA670V3-U**  
```cfg
Vendor ID:           HWTC
Version:             RTL960xu
SN:                  DPDPc56d59e4
Admin status:        unlock
Battery backup:      false
Security mode:       aes
Product code:        0
TotalPrioQueueNum:   127
TotalTrafficSchNum:  31
TrafficMgmtOption:   priority-rate-controlled
OperState:           enable
EquipID:             MA670V3-U
OMCC version:        80
Security capability: aes
Model:               N/A
Survival time:       N/A
TotalGemPortNum:     127
SysUpTime:           216.00 s
Region code:         N/A
```
**MA670V3**  
```
Vendor ID:           DPTC
Version:             RTL960x
SN:                  DPDPc55c1b48
Admin status:        unlock
Battery backup:      false
Security mode:       aes
Product code:        0
TotalPrioQueueNum:   127
TotalTrafficSchNum:  31
TrafficMgmtOption:   priority-rate-controlled
OperState:           enable
EquipID:             MA670V3
OMCC version:        80
Security capability: aes
Model:               N/A
Survival time:       N/A
TotalGemPortNum:     127
SysUpTime:           25.00 s
Region code:         N/A
```

Версии прошивок по моделям:   
- Прошивка: V01.00.40 - MA670V3  
- Прошивка: V06.00.05 - MA670-U  
- Прошивка: V2.0.0P7T9S - F620V2 (AT3)  
  
Проверить прошивку Вариант 2:
`show remote-unit information gpon-olt_1/4/7 17` - (порт указать без двоеточия!) проверить прошивку  
```cfg
RuVendorName : ZTEG
RuType       : F660V5.2
Region 1
Vertag        : V5.2.10P2T5
Commited      : No
Activated     : No
Valid         : Yes
Region 2
Vertag        : V5.2.10P1T22S
Commited      : Yes
Activated     : Yes
Valid         : Yes
```

`show cpe information gpon-olt_1/8/2:15` - проверить прошивку onu (не работает на новых) 

`show gpon remote-onu model gpon-onu_1/2/2:17` - модель ONU  (не работает на новых)
```cfg
Equipment ID:              F670LV1.1.01 
Model:                     F670LV1.1.01
```

`show cpe update-status gpon-olt_1/3/7 31` - проверить статус обновления прошивки   
> onu обновляется автоматически при подключении примерно в течении 5-минут  

`show cpe task` - смотрим есть ли автоматическая прошивка.  
```cfg
Taskname   : ZTEG-F620_type
Status     : Working                              - РАБОТАЕТ
ImageSize  : 5582160
Action     : Update-and-reboot
UpdateMode : Both
ImgLocation: Local
ObjType    : Ne

Taskname   : F660_type
Status     : Aborted                             - ОТКЛЮЧЕНА
ImageSize  : 9050384
Action     : Update-and-reboot
UpdateMode : Bot
```

## Поиск и регистрация ONU
`show gpon onu by sn ZTEGC1B3AAAA` поиск по серийному номеру (найти на блоке)
```cfg
SearchResult
-----------------
gpon-onu_1/6/3:1
``` 
Вариант 2: `show running-config | begin ZTEGC166AAAA` - долго ищет

`show gpon onu baseinfo gpon-olt_1/15/5` - показывает зарегистрированные серийники на порту  
```cfg
OnuIndex            Type        Mode    AuthInfo                State
-------------------------------------------------------------------------------
gpon-onu_1/6/3:1    MA670       sn      SN:DPDP453E1BBB         ready
gpon-onu_1/6/3:2    ZTEG-F660   sn      SN:ZTEGC1FFEAAA         ready
gpon-onu_1/6/3:4    ZTEG-F660   sn      SN:ZTEGC1BC3CCC         ready
```
`show gpon onu uncfg` - незарегистрированные серийники на олт
```cfg
OnuIndex                 Sn                  State
---------------------------------------------------------------------
gpon-onu_1/4/5:1         ZTEGC0522AAA        unknown
gpon-onu_1/16/8:1        ZTEGC1DB0BBB        unknown
```  

`show running-config interface gpon-olt_1/6/3` - список зарегистрированных в конфиге
```cfg
Building configuration...
!
interface gpon-olt_1/6/3
  onu 1 type MA670 sn DPDP453E1AAA
  onu 2 type ZTEG-F660 sn ZTEGC1FFEBBB
!
end
```

`show mac 9813.33f8.AAAA` - поиск по MAC  
```cfg
Total mac address : 3

Mac address      Vlan   Type      Port                         Vc
------------------------------------------------------------------------
3c46.453e.AAAA   1546   Dynamic   gpon-onu_1/6/3:1          vport 1
```

### Регистрация

**Регистрация ONU**  
```cfg
configure terminal
(config)#interface gpon-olt_1/2/2
(config-if)onu 17 type F670L sn ZTEGC11F4854     
exit
``` 

> После такой регистрации нужно вручную прописать конфиг на сервисы ONU **pon-onu-mng** 

**Разрегистрация ONU**
```cfg
configure terminal
(config)#interface gpon-olt_1/12/7
(config-if)#no onu 7
exit
```

**Короткая регистрация (смена SN)**  
```
config t
(config)#interface gpon-onu_x/y/z:a
(config-if)#registration-method sn ZTEGBxxxxx
exit
```

**Поиск петли**  
`show pon-loopback-detection`  

## Wi-fi
`show gpon remote-onu interface wifi gpon-onu_1/17/4:1` - показать статус wifi сетей 

### Cвязка wifi-lan
`pon-onu-mng` нужно добавить `vlan port wifi_0/1 mode tag vlan 3114`

## Сброс и перезагрузка ONT

### Cброс ONT на заводские (Ресет)
```cfg
#config t  
(config)# pon-onu-mng gpon-onu_1/1/8:5  
(gpon-onu-mng)# restore factory
```

### Перезагрузка ONT
```cfg
#config t  
(config)# pon-onu-mng gpon-onu_1/1/8:5  
(gpon-onu-mng)# reboot
```

**Разрешить на WAN интерфейсе ONT доступ к Web-GUI**  
Проверить опцию InternetGatewayDevice.DeviceInfo.X_ZTE-COM_TeleComAccount.Enable по TR чтобы стояло 1 (1 - Разрешен)  

Пример для AT4:  
```cfg
config t
pon-onu-mng gpon_1/1/8:5
(gpon-onu-mng)# security-mng 2 state enable ingress-type lan protocol telnet
```

**разрешить**  
```cfg
config t
pon-onu-mng gpon_1/1/8:5
(gpon-onu-mng)# security-mng 2 ingress-type wan mode permit state enable protocol web
```

**запретить**  
```cfg
config t
pon-onu-mng gpon_1/1/8:5
(gpon-onu-mng)# security-mng 2 ingress-type wan mode permit state disable protocol web
```
