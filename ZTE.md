## Информация по ONU

### Параметры линии и статистика отключений
#### Состояние ONU на сплиттере  

`show gpon onu state gpon-olt_1/6/3`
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

Список оборудования по сплиттеру  
`show gpon onu baseinfo gpon-olt_1/14/11`
```cfg
OnuIndex            Type        Mode    AuthInfo                State
-------------------------------------------------------------------------------
gpon-onu_1/14/11:1  ZTEG-F620   sn      SN:ZTEGCXXXXXXX         ready
gpon-onu_1/14/11:2  ZTEG-F660   sn      SN:ZTEGCXXXXXXX         ready
gpon-onu_1/14/11:3  MA670       sn      SN:DPDP4XXXXXXX         ready
gpon-onu_1/14/11:4  MA670V3-U   sn      SN:DPDPCXXXXXXX         ready
gpon-onu_1/5/9:21   ZXG412D     sn      SN:HWTCXXXXXXXX         ready
```

#### Оптические параметры линии

Подавляющее большинство модулей ZTE GPON OLT B+ используют интерфейс SC/UPC (синий). Крайне важно не подключать разъем SC/APC (зеленый) непосредственно к нему без соответствующего гибридного патч-корда, так как это приведет к высоким вносимым потерям. Если бюджет вашего канала был разработан для класса C+ (32 дБ), модуль B+ (28,5 дБ), скорее всего, приведет потере сигнала (LOS) для ONU. Часто это происходит из-за воздушного зазора в механическом соединении или плохого сопряжения разъема. Модуль ZTE B+ имеет встроенный допуск, но превышение уровня отражения -30 дБ может привести к ошибкам CRC.  

Оптические параметры ONU на сплиттере:  

`show pon power onu-rx gpon-olt_1/2/4` 
```cfg
Onu                 Rx power
------------------------------------
gpon-onu_1/13/5:1   -19.508(dbm)
gpon-onu_1/13/5:2   -24.686(dbm)
```

Возможные варианты использования вместо onu-rx: 
- olt-rx       Show PON OLT Rx power
- olt-tx       Show PON OLT Tx power
- onu-rx       Show PON ONU Rx power
- onu-tx       Show PON ONU Tx power

Оптические параметры между ONU и OLT (затухание)  

`show pon power attenuation gpon-onu_1/15/7:2`
```cfg
           OLT                  ONU              Attenuation
--------------------------------------------------------------------------
 up      Rx :-21.742(dbm)      Tx:2.253(dbm)        23.995(dB)
 down    Tx :3.417(dbm)        Rx:-19.208(dbm)      22.625(dB)
```

#### Статистика отключений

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

Расстояние до клиента  
`show gpon onu distance gpon_onu_1/5/2:9`
```cfg
    Eqd (bit)       Distance(m)
.......................................
213062              4211
```

### Маршрутизация

#### Трафик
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

> 14818459 Bps = 14,818459 Mbps (1 Mbps = 1000000 bps) 

#### MAC-адреса 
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

#### Wi-fi

**Статус сети wi-fi**  
`show gpon remote-onu interface wifi gpon-onu_1/17/4:1` - показать скорость wifi сетей   
`show gpon remote-onu ssid info gpon-onu_1/15/4:6` - показать статус wifi сетей  
`show gpon remote-onu wifi info gpon-onu_1/15/4:6` - текущие настройки wifi  
> Выдает пустые данные на большинстве прошивок включая старые ZTE AT4. Не использовать в работе!  

**Cвязка wifi-lan**  
`pon-onu-mng` нужно добавить `vlan port wifi_0/1 mode tag vlan 3114`  
```cfg
conf t
pon-onu-mng gpon-onu_1/13/11:5
vlan port wifi_0/1 mode tag vlan 3114
```

связка wifi-lan в pon-onu-mng нужно добавить vlan port wifi_0/1 mode tag vlan 3114
> на pon zte 5-1 прошивки должна быть кнопка в тм-ке

Включения связки wifi/lan на С300: 
```cfg
switchport-bind switch_0/1 wifi wifi_0/1
vlan-filter-mode wifi wifi_0/1 tag-filter vid-filter untag-filter discard
vlan-filter wifi wifi_0/1 priority 0 vid 3105 <-влан инета
onu-vlan wifi wifi_0/1 up-mode add up-prio 0 up-vid 3105 down-mode untag
```

> На двухдиапазонном модеме ZTE чтобы устройства видели друг друга ethernet-wifi нужно ОТКЛЮЧАТЬ связку wifi-lan и удалять влан интернета с eth портов.

**Разрешить на WAN интерфейсе ONT доступ к Web-GUI**  
Проверить опцию `InternetGatewayDevice.DeviceInfo.X_ZTE-COM_TeleComAccount.Enable` по TR чтобы стояло 1 (1 - Разрешен)  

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

`show arp` либо `show arp 10.65.0.1` можно указывать без IP  
```cfg
show arp 
     IP                    Hardware               External Internal
  Address      Age(min)    Address      Interface  VlanID   VlanID
--------------------------------------------------------------------------------
10.65.0.1        0     e8bd.d102.8a60  vlan133      133     N/A
10.65.0.2        -     4cac.0add.e3eb  vlan133      133     N/A
```

#### WAN 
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

> Для MA670 не будет отображать корректно данные для интернета, будут стоять 0.0.0.0 даже при верно настроенном оборудовании!

#### Firewall  
`show gpon remote-onu firewall gpon-onu_1/9/3:18`  
```
State:disable
```

Перевести в режим Low
```cfg
conf t
pon-onu-mng gpon-onu_1/8/6:17
firewall enable level low anti-hack disable
security-mgmt 1 state enable protocol web telnet
security-mgmt 2 state enable ingress-type lan protocol telnet
```

## Поиск и регистрация ONU

### Поиск ONU на блоке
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

> Если серийник начинается на TRSR или другие нестандартные значения, возможно оборудование выдано не под ZTE блок. 
Например TS4224 будет стучаться как TRSR25134A20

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

Общий алгоритм Разрегистрация/регистрация вручную:  
1. `show running-config interface gpon-olt_1/9/4` - найти порт абонента, скопировать строчку
2. `show running-config interface gpon-onu_1/9/4:22` - копируем все
3. `show onu running config gpon-onu_1/9/4:22` - копируем все
4. `conf t` -> `interface gpon-olt_1/9/4` -> `no onu 22` - разрегистрация
5. ту строчку, что скопировали в п. 1 прописываем (`onu 11 type ZTEG-F660 sn ZTEGC09E118C`) - регистрация модема
6. `exit` -> `interface gpon-onu_1/9/4:22` -> прописываешь то что скопировали в п. 2
7. `exit` -> `pon-onu-mng gpon-onu_1/9/4:22` -> прописываешь то что скопировали в п. 3 (только в некоторых строчках нужно удалить перенос строк)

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

**Ручная смена line и service профиля для onu на 7 порту**  
```
config t
interface gpon_olt-1/3/1
bind-onu 7 profile line ROUTER-VOIP service ROUTER-VOIP
exit
```  

## Управление ONT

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

`show gpon remote-onu capability gpon-onu_1/15/4:6` - возможности ONU (Какие порты и количество)  
```cfg
T-CONT number:               31
GEM port number:             127
Total priority queue number: 288
Up priority queue number:    248
Down priority queue number:  40
Traffic scheduler number:    31
Traffic management option:   priority&rate controlled
Total UNI number:            6
  Ethernet UNI number:       4    (10GE:0   GE:4   FE:0)
  CES UNI number:            0
  POTS UNI number:           1
  Video UNI number:          0
  WIFI UNI number:           0
  xDSL UNI number:           0
IP host number:              3
IPv6 host number:            0
VEIP number:                 1
Operator ID:                 CUC
CTC spc version:             N/A
CUC spc version:             N/A
ONU type:                    HGU
Tx power supply control:     Tx Rx power control independently
```

### Активировать ONT на порту
**Активировать**  
```cfg
#conf t
(config)#interface gpon-onu_1/8/7:1
(config-if)#no shutdown  
```

**Деактивировать (отключить порт)**  
```cfg
#conf t
(config)#interface gpon-onu_1/8/7:1
(config-if)#shutdown
```
### Аттрибуты eth порта
**Выключить/включить порт Ethernet на ONT**  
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

### Сброс и перезагрузка ONT

Cброс ONT на заводские (Ресет)  
```cfg
#config t  
(config)# pon-onu-mng gpon-onu_1/1/8:5  
(gpon-onu-mng)# restore factory
```

Перезагрузка ONT  
```cfg
#config t  
(config)# pon-onu-mng gpon-onu_1/1/8:5  
(gpon-onu-mng)# reboot
```

### Прошивка
`show gpon remote-onu equip gpon-onu_1/2/2:17` - версия прошивки ONT и upTime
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
**MA670V3-U (RTL960xu)**  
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
**MA670V3 (RTL960x)**  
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
**MA670V3-H (RTL960xh)**  
```
Vendor ID:           HWTC
Version:             RTL960xh
SN:                  DPDPc55609ac
Admin status:        unlock
Battery backup:      false
Security mode:       aes
Product code:        0
TotalPrioQueueNum:   127
TotalTrafficSchNum:  31
TrafficMgmtOption:   priority-rate-controlled
OperState:           enable
EquipID:             MA670V3-H
OMCC version:        80
Security capability: aes
Model:               N/A
Survival time:       N/A
TotalGemPortNum:     127
SysUpTime:           446.00 s
Region code:         N/A
```
ZXG412D AT4 Универсальный
```
Vendor ID:                 HWTC
Version:                   Ver.A
SN:                        HWTC8c0adc03
Admin status:              unlock
Battery monitor:           false
Security mode:             aes
Product code:              0
Total priority queue num:  127
Total traffic schedule num:31
Traffic management option: priority-rate-controlled
Operate status:            enable
Equipment ID:              ZXG412D
OMCC version:              80
Security capability:       aes
Model:                     ZXG412D
Survival time:             N/A
Total GEM port num:        127
System uptime:             2178.00 s
Region code:               N/A
Product SN:                N/A
Chip info:                 0

Версии прошивок по моделям:   
- Прошивка: V01.00.40 - MA670V3  
- Прошивка: V06.00.05 - MA670-U  
- Прошивка: V3.4.102 - ZXG412D (AT4-U)  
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
**MA670V3-U**
```
gpon-onu_1/13/11: 16
RuVendorName : HWTC
RuType       : MA670V3-U
Region 1
Vertag        : V06.00.05
Commited      : Yes
Activated     : Yes
Valid         : Yes
Region 2
Vertag        : V06.00.05
Commited      : No
Activated     : No
Valid         : No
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

## Конфигурация сервисов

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

### Конфигурация ONU
  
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
`show run interface gpon-onu_1/8/6:17` - Просмотр конфигурацию интерфейса для ONU (BANDWIDTH Профиль)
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

**Не отображаются настроенные порты и сервисы с OLT MA670-U на ZTE**  
Для некоторых прошивок (MA670V3-U Vendor ID: HWTC Version: RTL960xu) могут не отображаться полностью все настроенные сервисы, при этом услуги должны работать. Если не работают, то необходимо перерегистрировать заново, и не отключать сервисы (например IPTV) после настройки чтобы не слетел порт-маппинг. 
При этом MA670 в конфиге отображается с профилем ZTEG-F660, и отображаются полностью все настроенные сервисы.

Пример такой конфигурации с IPTV на VLAN 1000:  
```cfg
show onu running config gpon-onu_1/6/3:7
pon-onu-mng gpon-onu_1/6/3:7
  flow 2 switch switch_0/1
  flow 3 switch switch_0/1
  flow 6 switch switch_0/1
  flow mode 1 tag-filter vid-filter untag-filter discard
  flow mode 2 tag-filter vid-filter untag-filter discard
  flow mode 3 tag-filter vid-filter untag-filter discard
  flow mode 6 tag-filter vid-filter untag-filter discard
  flow 1 priority 0 vid 10
  flow 2 priority 4 vid 1000
  flow 3 priority 0 vid 50
  flow 6 priority 0 vid 40
  gemport 1 flow 1
  gemport 2 flow 2
  gemport 3 flow 3
  gemport 6 flow 6
  multicast vlan add vlanlist 1000
  veip 1 port udp 1000 host 3
!
```

`#show service-port interface gpon-onu_1/5/5:17` - настроенные сервисы на ONU  

```cfg
Interface gpon-onu_1/5/5:17
Sport Vport BeginVid EndVid OuterVid InnerVid UserPrio Etype  Vlan Cos SVlan SCos Tls  TlsSVid  Mode PacketFilter Ingress Egress  Queue Status Enable
-----------------------------------------------------------------------------------------------------------------------------------------------------
2     2     20       20     --       --       --       --     1000 4   --    --   --   --       1:1  --           --      DOWN-IP.--    FAIL   YES
4     4     40       40     --       --       --       --     181  0   --    --   --   --       1:1  --           --      --      --    OK     YES
5     5     50       50     --       --       --       --     1221 5   --    --   --   --       1:1  --           --      DOWN-VO.--    FAIL   YES
Sport total number: 3
```

### VLAN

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

### Отключить услугу
Снять PPPoE  
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/6/7:25
(gpon-onu-mng)#pon-on-mng
(gpon-onu-mng)#no pppoe 1
```

**Снять IMS**  
```cfg
conf t
pon-onu-mng gpon-onu_1/3/1:1
no sip-user pots_0/1
no sip-service pots_0/1 - если первый вариант не отработал
```

**Снять IPTV**  
```cfg
conf t
no vlan port eth_0/2 mode
no vlan port eth_0/2 vlan 1000
```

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

**IPTV**

Настройки профиля IPTV под разные блоки:  
- IPTV-20 для блока  Splitter_ZTE_C300M
- IPTV-1000 для блока Splitter_ZTE_C300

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
(gpon-onu-mng)#multicast vlan tag-strip port eth_0/4 enable
end
```

**4-й порт на IPTV + multicast(Вариант 2)**  

```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/7/4:18
(gpon-onu-mng)#vlan port eth_0/4 mode tag vlan 20 либо (gpon-onu-mng)#vlan port eth_0/4 vlan 1000
(gpon-onu-mng)#vlan port eth_0/4 mode hybrid def-vlan 1000 def-prio 4
(gpon-onu-mng)#dhcp-ip ethuni eth_0/4 from-internet
(gpon-onu-mng)#multicast vlan tag-strip port eth_0/4 enable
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

**Перезапуск DHCP клиента на ONU**
```cfg
conf t
(config)#pon-onu-mng gpon-onu_1/2/1:3
(gpon-onu-mng)#ip-host 3 dhcp-enable false ping-response false traceroute-response false
(gpon-onu-mng)#ip-host 3 dhcp-enable true ping-response true traceroute-response true
end
```
> ip-host 1 заменить на соответствующий из конфига ONU (show onu running config)

**Настроить 2-й порт под VPN (ВК)**  
```cfg
#conf t
vlan port eth_0/2 mode tag vlan 100 pri 4
dhcp-ip ethuni eth_0/2 from-internet
end
```

**Настроить 2-й порт под Охрану**  
```cfg
#conf t
vlan port eth_0/2 mode tag vlan 60 pri 5
end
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

**Настройка в router**   
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/6/7:25
(gpon-onu-mng)#switchport-bind switch_0/1 iphost 1
(gpon-onu-mng)#pppoe 1 nat enable user 176000999990001@beltel.by password 123123123
(gpon-onu-mng)#vlan-filter-mode iphost 1 tag-filter prio-vid-filter untag-filter discard
(gpon-onu-mng)#vlan-filter iphost 1 priority 0 vid 3114
```

**Настройка в bridge**  
```cfg
#conf t
(config)#pon-onu-mng gpon-onu_1/6/7:25
(gpon-onu-mng)#no switchport-bind iphost 1
(gpon-onu-mng)#no pppoe 1
(gpon-onu-mng)#no vlan-filter-mode iphost 1
(gpon-onu-mng)#no vlan-filter iphost 1 priority 0 vid 2023
```
> vid 2023 - влан рррое

### IPTV (Multicast)

**Проверить мультикаст**  
`show gpon remote-onu multicast vlan gpon-onu_1/9/3:18` либо `show igmp mvlan 1000` и искать в списке  
```
multicast vlan:    1000
```

> важно: show gpon remote-onu mvlan gpon-onu_1/16/1:7 не отрабатывает и всегда выдает Multicast VLAN: no related data. 

если недоступно (например для vlan tag-20), проверить опцию def-pri в конфиге onu `show onu running config gpon-onu_1/6/1:4`  
```cfg
vlan port eth_0/4 mode hybrid def-vlan 20 def-pri 4
vlan port eth_0/4 vlan 20
dhcp-ip ethuni eth_0/4 from-internet
```

**Добавить мультикаст**  
```cfg
configure terminal
(config)#igmp mvlan 1000 receive-port gpon-onu_1/4/5:1 vport 2
```

**Удалить мультикаст**  
```cfg
configure terminal
(config)#no igmp mvlan 1000 receive-port gpon-onu_1/4/5:1 vport 2
```

**Добавление 1000 VLANa на любой Ethernet-порт модема**  
```cfg
configure terminal
(config)#pon-onu-mng gpon-onu_0/0/0:0
(gpon-onu-mng)#vlan port eth_0/4 mode hybrid def-vlan 1000 def-prio 4
(gpon-onu-mng)#vlan port eth_0/4 vlan 1000
(gpon-onu-mng)#dhcp-ip ethuni eth_0/4 from-internet
(gpon-onu-mng)#multicast vlan add vlanlist 1000 – если мультикаста нет вообще
(gpon-onu-mng)#multicast vlan tag-strip port eth_0/4 enable
```

**Не работает 1 канал**
1. Определить номер линейной платы и порта абонента, с вышеизложенной проблемой. Например 1/9/5.
2. Определить Multicast Group неработающего канала. Например 238.0.2.16 (БТ1).
`show igmp dynamic-member slot 2`
3. Найти все ONU в пределах порта проблемного абонента (1/9/5), которые в данный момент получают мультикаст группу неработающего канала.
`show igmp dy mvlan 1000 group 238.0.2.16`
```cfg
Mvlan 1000 Group 238.0.2.16
gpon-onu_1/9/1:15:2
gpon-onu_1/9/5:18:2
gpon-onu_1/9/6:5:2
gpon-onu_1/9/7:15:2
```
4. Удалить эти ONU из списка портов-получателей IGMP и добавить заново.
**ZXAN(config)#**`no igmp mvlan 1000 receive-port gpon-onu_1/2/8:5 vport 2`
**ZXAN(config)#**`igmp mvlan 1000 receive-port gpon-onu_1/2/8:5 vport 2`

`show igmp dynamic-member slot 16` - активные абоненты по плате  
`show igmp dynamic-member` - посмотреть активных абонентов, показывает кто и что смотрит онлайн  
```cfg
show igmp dynamic-member


Total active group number: 33

-----------------------------------------------------
mvlan: 1000   group: 238.0.2.6
active port num of group: 1

interface: gpon-onu_1/3/6:10:2     filter-mode: exclude

-----------------------------------------------------
mvlan: 1000   group: 238.0.2.17
active port num of group: 2

interface: gpon-onu_1/3/6:4:2      filter-mode: exclude

interface: gpon-onu_1/8/8:5:2      filter-mode: exclude

-----------------------------------------------------
```

### VoIP (POTS)

**Статус линии**  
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

**Снять телефонию**  
```cfg
conf t
pon-onu-mng gpon-onu_1/7/4:20
no sip-user pots_0/1
no sip-service pots_0/1 - если не отработал первый вариант
```

**Настроить телефонию на порт**   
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

**Двойная регистрация**  
Проверить по ARP-кэш таблице `show arp` либо `show arp 10.65.0.1` можно указывать без IP  
```cfg
show arp 
     IP                    Hardware               External Internal
  Address      Age(min)    Address      Interface  VlanID   VlanID
--------------------------------------------------------------------------------
10.65.0.1        0     e8bd.d102.8a60  vlan133      133     N/A
10.65.0.2        -     4cac.0add.e3eb  vlan133      133     N/A
```

**Не работает CallerID. В настройках терминала нужно вручную включить DTMF.**  
> Включение callerID на MA670 (Photonspeak) -  VOIP/Advance/callerID mode - выставить DTMF 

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

## Проверка состояния OLT

Проверить состояние плат (поиск зависших)  
`show card`  
```cfg
Rack Shelf Slot CfgType RealType Port  HardVer SoftVer         Status
-------------------------------------------------------------------------------
1    1     0    PRWG    PRWG     0     090301                  INSERVICE
1    1     1    GTGH    GTGHG    16    140901  V4.3P7          INSERVICE
1    1     2    SCXN    SCXN     4     120902  V4.3P7          STANDBY 
```

`show subcard` (subcard - для плат управления)   
```cfg
Rack Shelf Slot Sub CfgType RealType Status
----------------------------------------------
 1     1    3    1    UCDC/1  HWONLINE
 1     1    4    1    UCDC/1  HWONLINE
```

> inservice - все в норме, hwonline - плата зависла.

Типы модулей:  
> GTGOE = 8 Port (O = Octal), GTGH = 16 Port (H = Hexa), SCXN (Control Module), HUTQ (Uplink Module)  

`show card slotno 12` - состояние платы по слоту
```cfg
Config-Type   : GTGO      Status              : INSERVICE
Real-Type     : GTGOE     Serial-Number       : 272
Port-Number   : 8         BootROM-VER         : V1.2.024 14:17:00
PCB-VER       : 11   Software-VER        : V1.2.:52:53
Cpld-VER      : V1
Phy-Mem-Size  : 256MB     Main-CPU            : PowerPC Processor
Cpu-Usage     : 10%       Cpu-Alarm-Threshold : 100%
Mem-Usage     : 55%       Mem-Alarm-Threshold : 100%
Last restart reason:      Watchdog Unfed
Uptime        : 259 Day , 11 Hours , 16 Minutes , 57 Second
```
> Обращать внимание на последнюю причину перезгрузки платы (Last restart reason)

**Проверить uptime OLT**  
`show system-group`
```cfg
System Description: ZX Version V4.
Started before: 47484 days, 5 hours, 25 minutes
```

**Версии и патчи**  
`show patch-running`  
```cfg
Loc FileName PatchTag OperateTime PatchState
-------------------------------------------------------------------------------
1/1/1 gtgogv125p2t6_r1.pat 2.0 2017-02-14 08:42:34 ACTIVE
1/1/1 gtgogv125p2t6_r3.pat 2.0 2017-02-14 08:42:36 ACTIVE
1/1/4 smxav125p2t6_r4.pat 2.0 2017-02-14 08:41:59 ACTIVE
1/1/4 smxav125p2t6_r5.pat 2.0 2017-02-14 08:41:59 ACTIVE
```

`show version-running`  
```
PhyLoc FileType VerType VerTag BuildTime VerLength
--------------------------------------------------------------------------------
1/1/1 GTGOG MVR V1.2.5P2 2013-09-23 02:11:57 5193224
1/1/1 PM FW V1.2.5P2 2013-09-22 22:22:22 934
1/1/1 GTGOG BT V4.0.0 2013-03-05 14:11:46 524288
1/1/4 SMXA MVR V1.2.5P2 2013-09-23 07:34:16 13989282
1/1/4 SMXA BT V4.0.11 2016-05-11 12:07:39 524288
```

**Информация по модулю (трансиверу)**  
`show interface optical-module-info gpon-olt_1/1/1` - подробная информация по оптическому модулю
```cfg
Optical module information:gpon-olt_1/2/1
Basic-info:
 Vendor-Name    : EOPTOLINK INC
 Vendor-Pn      : EOLSGT35DZTE1DM
 Vendor-Sn      : SH8R868045
 Version-Lev    : 1.0
 Production-Date: 170919
 Module-Type    : SFP/SFP+
 Wavelength     : 1490      (nm)
 Connector      : SC
 OTDR           : NON-OTDR
 OTDR-Version   : N/A
 Fiber-Type     : N/A
 Class          : GPON/C+
 Trans-Distance : 20(km)
 Material-Number: N/A
 Register-Data  : N/A
Diagnostic-info:
 RxPower        : N/A  TxPower      : 4.785(dbm)
 TxBias-Current : 30.566    (mA)
 Laser-Rate   : 25(100Mb/s)
 Temperature    : 30.566    (c)
 Supply-Vol   : 3.249(v)
Alarm-thresh:
 RxPower-Upper    : 3  (dbm)
 RxPower-Lower    : -34(dbm)
 TxPower-Upper    : 9  (dbm)
 TxPower-Lower    : -14(dbm)
 Bias-Upper       : 131(mA)
 Bias-Lower       : 0  (mA)
 Voltage-Upper    : 7  (v)
 Voltage-Lower    : 0  (v)
 Temperature-Upper: 90 (c)
 Temperature-Lower: -45(c)
 Configuration-Module-Class: N/A
```

Некорректно отображаются параметры у некоторых вендоров - это связано с SFP модулями. Если на ZTE в сигнале видно -40db, 0.00db, командой show interface optical-module-info gpon-olt_1/15/13 можно увидеть наименование sfp модуля. Hisense это -40 rx, Ligent Photonics это 0.00, EOPTOLINK INC должны показывать корректно.

> [ZTE GPON](https://www.telecomate.com/ru/zte-gpon-network) OLT B+ SFP обычно потребляет менее 1.5 Вт. Низкое энергопотребление крайне важно для OLT-устройств высокой плотности, таких как C300, которые могут вмещать до 16 сервисных плат, каждая из которых имеет 16 портов.

Модуль GPON B+ работает на длинах волн 1490/1310 нм. XG-PON требует 1577/1270 нм. Для работы обоих протоколов потребуется Соединитель WDM или комплект ZTE[PON-модуль](https://www.telecomate.com/ru/huawei-xpon-module) который объединяет оба трансивера в одном корпусе.

**Загрузка OLT и температура**  

В устаревающих шасси ZXA10 питание объединительной платы SFP-модулей может быть нестабильным. Использование DDM для мониторинга параметра «Напряжение питания» может помочь отличить неисправный трансивер от неисправной платы питания OLT.  

`show processor` - загрузка процессора (CPU)
```cfg
Rack   Shelf    Slot   CPU(5s)   CPU(1m)    CPU(5m)   PhyMem(MB)  Memory
——————————————————————————-
1       1       2       14%       13%       13%       256         55%
1       1       3       19%       21%       21%       1024        16%
1       1       4       14%       12%       12%       256         55%
1       1       5       10%       9%        10%       256         55%
1       1       6       11%       11%       11%       256         55%
1       1       7       9%        11%       11%       256         55%
1       1       8       11%       10%       10%       256         55%
```

`show temperature` - температура по всем платам, либо `show card-temperature` для конкректной платы   
```cfg
Card Temperature:
——————————————-
Slot   Temperature(Celsius scale)
——————————————-
0         N/A.
1         N/A.
2         35
3         32
4         33
5         35
6         36
7         35
8         34
```

`show fan` - параметры вентиляторов охлаждения   
```cfg
FanControlType : temperature-control
TemperatureThreshold : 30 40 50 60 (Celsiur scale)
FanSpeedLevelPercent : 30% 45% 60% 80%
HighTemperatureThreshold : 70 (Celsiur scale)
Environment Temperature : 37 (Celsiur scale)
HighTemperatureProtection : Threshold : N/A.(Celsius scale)
RestartTime: N/A.(Minute)
Upper Fanboard Status : online
Filter Status : normally
Fan SN : Invalid.
System Power : 123(Watt)
Fan Epm : Disable
All fan status:
Upper Fan Tray
-------------------------------------------
fan Speed
-------------------------------------------
1 0
2 0
-------------------------------------------
```

`show clock` - настроенное время
```cfg
08:01:55 Mon Mar 7 2011 utc
```

**Пользователи и сессии**  
`show username` - список всех созданных пользователей  
```cfg
Username Password Privilege Max-sessions
zte dnXspUMqxfJOgln2Hm7Olw== supervisor 16
abc kAFQmDzST7DWlj99KOF/cg== administrator 16
```
> по-умолчанию 4 сессии

`show users` - пользователи онлайн  
```cfg
Line User Idle Server(s) Client
0 con 0 00:41:57 self
66 vty 0 zte 00:25:25 self 10.60.183.147
* 67 vty 1 zte 00:00:00 self 10.60.138.40
```

`show tcp brief` - текущие сессии   
```cfg
TCB Local Address Foreign Address State
955965472 10.63.196.232.23 10.60.138.40.2202 ESTAB
955962928 10.63.196.232.23 10.60.183.147.2128 ESTA
```
### Решение проблем с соединением

**Rogue ONU Interference - Несанкционированные помехи от ONU (Засвет в линию)**  
«Rogue ONU» — это устройство, которое передает сигнал вне отведенного ему временного интервала, фактически «ослепляя» приемник B+ в пакетном режиме. Поскольку приемник B+ обладает высокой чувствительностью (-28 дБм), несанкционированное ONU, передающее сигнал на высокой мощности, может нарушить работу всех 64 пользователей на этом порту. 

**Как устранить неполадки в порту PON, который не обнаруживает ONT на OLT ZTE**  
Сначала проверьте оптическую мощность и состояние сигнала порта PON с помощью команды `show interface gpon-olt_1/1/1 optical`. Нормальная мощность приема должна быть в диапазоне от -8 дБм до -28 дБм. Затем проверьте, не отключен ли порт административно, с помощью команды `show interface gpon-olt_1/1/1 status` — если он отключен, используйте команду `interface gpon-olt_1/1/1`, а затем 'no shutdown'. После этого подтвердите режим регистрации ONU: 'show pon-onu-cfg', чтобы убедиться, что серийный номер (SN) или пароль ONU добавлены. Наконец, протестируйте с заведомо исправным ONU ZTE на конце оптоволоконного кабеля, чтобы выявить проблемы физического уровня.

**Поиск петли**  

Сетевые петли возникают когда между двумя узлами в сети есть несколько путей, в результате чего пакеты данных циркулируют бесконечно.  
Образование петель в сетях ONU может быть вызвано различными факторами, в том числе:  
- Неправильные настройки сетевых устройств могут создавать непреднамеренные пути, приводящие к образованию петель.
- Избыточные и плохие соединения кабелей и коннекторов
- Неисправное оборудование может непреднамеренно создавать петли, пересылая пакеты в невереные направления

Многие современные ONU оснащены встроенными механизмами обнаружения петель. Эти механизмы непрерывно контролируют сеть на наличие признаков петель, таких как дублирующие пакеты или чрезмерный широковещательный трафик. При обнаружении петли ONU может автоматически отключить затронутый порт или отправить оповещение сетевому администратору.

[Протокол Spanning Tree Protocol (STP)](https://www.nsc-com.com/support/more/principle-of-protocols-stp-rstp) является одним из наиболее широко используемых методов предотвращения петель в сетях Ethernet. STP работает путем выявления и блокировки избыточных путей, гарантируя, что между любыми двумя узлами будет только один активный путь. При обнаружении петли STP автоматически отключает избыточный путь, предотвращая возникновение сетевых проблем из-за петли.

Проверить включено ли обнаружение на OLT:  
`show pon-loopback-detection` либо `show loop-detection global`  
```cfg
LoopDetectSwitch:disable
AutoShutdownSwitch:disable
ActiveDetect:disable
AutoCheckTime:10(s)
LoopDetectInterval:120(s) 
```

Поиск Rouge ONU по syslog:  
Найти строчку в syslog **GPON detect faked SN** смотреть какая именно ONU ложит плату (shelf 1 slot 2 olt 4 onu 23 level 6)  


### Профили (traffic)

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

### Особенности конфигурации  

**Option 82**  
Ошибка Операция не выполнена: не найдена option82 в TR-069! - сделать ресет модема  
`show dhcp-option82 port gpon-onu_1/1/1:1` - проверить активна ли [option 82](https://nag.wiki/pages/viewpage.action?pageId=25107767) на ONU

`show logging configure` - Посмотреть настройки для логов (найти сервер syslog)  
```cfg
logging on
logging buffer 200
logging mode fullcycle
logging console notifications
logging level notifications
logging snmplog-save disable
syslog facility local0
syslog severity 6
syslog-server host 168.1.1.1 fport 514 lport 514 alarmlog level notifications cmdlog snmplog get-pdu set-pdu
```

**По умолчанию OLT не отдает по SNMP все необходимые разделы**.  
Их нужно включить:  
```cfg
snmp-server community КОМЬЮНИТИ view allview rw
snmp-server view allview org included
snmp-server view allview internet included
snmp-server view allview mgmt included
snmp-server view allview mib-2 included
snmp-server view allview system included
snmp-server view DefaultView system included
```

**Неверная идентификация интерфейсов ONU на шасси C320 FW v2.1.0**  
Если имена интерфейсов ваших ONU имеют вид onu:25 вместо epon-1/2/3:25, то вам нужно настроить mib-compatibility iftable v2 на вашем OLT.  
Решить данную проблему можно установив правильный режим (v2) индексации интерфейсов. В CLI вашего OLT добавьте в конфигурацию следующую команду:  
```
mib-compatibility iftable v2
```
> Подробное описание почему это происходит и как диагностировать [wiki.userside.eu - FAQ ZTE_OLT](https://wiki.userside.eu/FAQ._%D0%9E%D0%BF%D1%80%D0%BE%D1%81_%D0%BE%D0%B1%D0%BE%D1%80%D1%83%D0%B4%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F_ZTE_OLT)

**Каково максимальное количество ONT, поддерживаемых одним шасси ZTE C320 OLT?**  
Шасси ZTE C320 OLT поддерживает до 2,048 ONT в одном корпусе. Это рассчитывается следующим образом: 8 портов PON на сервисную плату × 16 сервисных слотов × 64 ONT на порт PON (GPON). С платами XGS-PON количество ONT на порт уменьшается до 128 за счет большей полосы пропускания, но общая емкость шасси ONT может превышать 4,000 при использовании смешанных линейных карт.

**Заводские данные ZTE OLT**  
- Заводской IP-адрес любого ZTE OLT C3xx — 136.1.1.100/24.
- Имя пользователя по умолчанию — zte, пароль — zte или ZTEzte123.
- Пароль по умолчанию для режима «enable» — zxr10.