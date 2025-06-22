> Для huawei если указано в скобках (config-if-gpon-X/X) то необходимо   
предварительно зайти в интерфейс командой `(config)#interface gpon X/X`  

> Предварительно не забыть перейти в привилегированный режим командой `enable`  
 и включить просмотр конфига через `config`

## Параметры линии и статистика отключений

### Проверка рабочих по сплиттеру
`display ont info summary 0/1/7`  
```
  Command is being executed. Please wait
  ------------------------------------------------------------------------------
  In port 0/1/7, the total of ONTs are: 23, online: 19
  ------------------------------------------------------------------------------
  ONT  Run     Last                Last                Last
  ID   State   UpTime              DownTime            DownCause
  ------------------------------------------------------------------------------
  0    online  2025-06-22 08:51:53 2025-06-21 17:12:05 dying-gasp
  1    online  2025-05-19 19:59:24 2025-05-19 18:18:27 LOSi/LOBi
  2    online  2025-05-19 19:59:12 2025-05-19 18:18:33 dying-gasp
    ------------------------------------------------------------------------------
  ONT        SN        Type          Distance Rx/Tx power  Description
  ID                                    (m)      (dBm)
  ------------------------------------------------------------------------------
  0   4857544AAAAAAAAA HG8245Hv5        3273  -17.42/1.88  ONT_NO_DESCRIPTION
  1   4857544BBBBBBBBB HG8245Hv5        3216  -18.01/2.20  ONT_NO_DESCRIPTION
  3   4857544CCCCCCCCC HG8245Hv5        -     -/-          ONT_NO_DESCRIPTION
```
`display ont info 0 16 3 all`  - проверка ЛОС по сплиттеру (Вариант 2)  
```
  -----------------------------------------------------------------------------
  F/S/P   ONT         SN         Control     Run      Config   Match    Protect
          ID                     flag        state    state    state    side
  -----------------------------------------------------------------------------
  0/ 1/7    0  4857544AAAAAAAAA  active      online   normal   match    no
  0/ 1/7    1  485754BBBBBBBBBB  active      online   normal   match    no
  0/ 1/7    2  4857544CCCCCCCCC  active      offline  initial  initial  no
```
`display board 0/0` - количество рабочих на плате  
```
  ---------------------------------------
  Board Name          : H805GPFD
  Board Status        : Normal
  ---------------------------------------

  ------------------------------------------------------------------------------
  Power Status      Power-off cause                    Power-off Time
  ------------------------------------------------------------------------------
  POWER-ON          -                                  -
  ------------------------------------------------------------------------------
  -------------------------------------------------------------
    Port   Port   min-distance   max-distance   Optical-module
           type       (km)           (km)           status
  -------------------------------------------------------------
    0     GPON        0              20             Online
    1     GPON        0              20             Online
    2     GPON        0              20             Online
    3     GPON        0              20             Online
  -------------------------------------------------------------
  -----------------------------------------------------------------------------
  F/S/P   ONT         SN         Control     Run      Config   Match    Protect
          ID                     flag        state    state    state    side
  -----------------------------------------------------------------------------
  0/ 1/0    0  4857544AAAAAAAAA  active      offline  initial  initial  no
  0/ 1/0    1  4857544BBBBBBBBB  active      online   normal   match    no
  0/ 1/0    2  4857544CCCCCCCCC  active      online   normal   match    no
```
## Разрывы соединения
**(config-if-gpon-0/9)**`ont register info-info 6 8` - когда и почему уходил в оффлайн
```
 ------------------------------------------------------------------------------
  Index               : 10
  Auth-type           : SN-auth
  SN                  : 4857544AAAAAAAAA (HWTC-2F659C34)
  TYPE                : 245A
  UpTime              : 2025-06-20 17:45:33+03:00
  DownTime            : -
  DownCause           : -
 ------------------------------------------------------------------------------
  Index               : 9
  Auth-type           : SN-auth
  SN                  : 4857544BBBBBBBBB (HWTC-2F659C34)
  TYPE                : 245A
  UpTime              : 2025-06-19 12:56:39+03:00
  DownTime            : 2025-06-20 15:49:50+03:00
  DownCause           : ONT dying-gasp
```

### Оптические параметры
**(config-if-gpon-0/4)#**`display ont optical-info 9 2` - оптические параметры ONT 
```
  -----------------------------------------------------------------------------
  ONU NNI port ID                        : 0
  Module type                            : GPON
  Module sub-type                        : CLASS B+
  Used type                              : ONU
  Encapsulation Type                     : BOSA ON BOARD
  Optical power precision(dBm)           : 3.0
  Vendor name                            : HUAWEI
  Vendor rev                             : -
  Vendor PN                              : HW-BOB-0002
  Vendor SN                              : 1439E1171AAAA
  Date Code                              : 14-11-09
  Rx optical power(dBm)                  : -17.82
  Rx power current warning threshold(dBm): [-,-]
  Rx power current alarm threshold(dBm)  : [-29.0,-7.0]
  Tx optical power(dBm)                  : 2.04
  Tx power current warning threshold(dBm): [-,-]
  Tx power current alarm threshold(dBm)  : [0.0,5.0]
  Laser bias current(mA)                 : 9
  Tx bias current warning threshold(mA)  : [-,-]
  Tx bias current alarm threshold(mA)    : [2.000,100.000]
  Temperature(C)                         : 42
  Temperature warning threshold(C)       : [-,-]
  Temperature alarm threshold(C)         : [-61,95]
  Voltage(V)                             : 3.300
  Supply voltage warning threshold(V)    : [-,-]
  Supply voltage alarm threshold(V)      : [3.000,3.600]
  OLT Rx ONT optical power(dBm)          : -19.00
  CATV Rx optical power(dBm)             : -
  CATV Rx power alarm threshold(dBm)     : [-,-]
  -----------------------------------------------------------------------------
```
**(config-if-gpon-0/5)#**`display ont optical-info 14 all` - параметры по блоку  
```
  -----------------------------------------------------------------------------
  ONT  Rx power  Tx power  OLT Rx ONT  Temperature  Voltage  Current  Distance
  ID   (dBm)     (dBm)     power(dBm)  (C)          (V)      (mA)     (m)
  -----------------------------------------------------------------------------
    0  -17.35    2.02      -18.10      47           3.320    8        3273
    1  -17.93    2.17      -18.83      51           3.320    7        3216
    2  -16.12    1.99      -17.55      48           3.360    7        3272
```  
**(config)#**`display alarm history alarmparameter 0/6/3 detail` - выявить аб-та который ложит сплиттер  
```
  Now system is searching the alarm, please wait......

  ALARM 3390311 RECOVERY CLEARED 0x2e12a00b SERVICE QUALITY 2025-06-22 08:51:50+03:00
  ALARM NAME  : The dying-gasp of GPON ONTi (DGi) recovers
  SRVEFF      : NSA
  PARAMETERS  : FrameID: 0, SlotID: 1, PortID: 7, ONT ID: 0, Equipment ID:
                HG8245Hv5
  DESCRIPTION : The dying-gasp of ONT recovers
  CAUSE       : The power supply of the ONT recovers from the abnormal state
  ADVICE      : No need to deal with it
  --- END
```

## Информация по ONT
### Полная информация по ONT
**(config-if-gpon-0/4)#**`display ont info 10 23`  
```
 -----------------------------------------------------------------------------
  F/S/P                   : 0/1/7
  ONT-ID                  : 26
  Control flag            : active
  Run state               : online
  Config state            : normal
  Match state             : match
  DBA type                : SR
  ONT distance(m)         : 3209
  ONT last distance(m)    : 3208
  ONT battery state       : not support
  ONT power type          : -
  Memory occupation       : 55%
  CPU occupation          : 1%
  Temperature             : 70(C)
  Authentic type          : SN-auth
  SN                      : 4857544XXXXXXXX (HWTC-2F659C34)
  Management mode         : OMCI
  Software work mode      : normal
  Isolation state         : normal
  ONT IP 0 address/mask   : 10.57.XX.73/19
  Description             : ONT_NO_DESCRIPTION
  Last down cause         : dying-gasp
  Last up time            : 2025-06-20 17:45:34+03:00
  Last down time          : 2025-06-20 15:49:50+03:00
  Last dying gasp time    : 2025-06-20 15:49:50+03:00
  ONT online duration     : 1 day(s), 18 hour(s), 44 minute(s), 41 second(s)
  ONT system up duration  : -
  Type C support          : Not support
  Interoperability-mode   : ITU-T
  Power reduction status  : -
  FEC upstream state      : use-profile-config
  -----------------------------------------------------------------------------
  VoIP configure method   : Default
  -----------------------------------------------------------------------------
  Line profile ID      : 2001
  Line profile name    : line-profile_2001
  -----------------------------------------------------------------------------
  FEC upstream switch :Disable
  OMCC encrypt switch :Off
  Qos mode            :PQ
  Mapping mode        :VLAN
  TR069 management    :Disable
  TR069 IP index      :0
```

### Список MAC
**(config)#**`display mac-address port 0/5/4 ont 9`  
```
  -----------------------------------------------------------------------
   SRV-P BUNDLE TYPE MAC            MAC TYPE F /S /P   VPI  VCI   VLAN ID
   INDEX INDEX
  -----------------------------------------------------------------------
   13048     -  gpon 60f1-XXXX-34ec dynamic  0 /1 /7   2    70       2621
   13047     -  gpon 60f1-XXXX-34e4 dynamic  0 /1 /7   2    5        1237
   13046     -  gpon 60f1-XXXX-34e3 dynamic  0 /1 /7   2    4         130
  -----------------------------------------------------------------------
  Total: 3
  Note: F--Frame, S--Slot, P--Port, F/S/P indicates PW Index for PW,
        A--The MAC address is learned or configured on the aggregation port,
        VPI indicates CM index for DOCSIS,
        v/e--vlan/encap, pritag--priority-tagged,
        ppp--pppoe, ip--ipoe, ip4--ipv4oe, ip6--ipv6oe
```

### Траффик 
**(config-if-gpon-0/2)#**`display ont traffic 9 12`
```
 ----------------------------------------------------------------
  Traffic Information
 ----------------------------------------------------------------
 Up traffic (kbps)          :  0
 Down traffic (kbps)        :  0
 ----------------------------------------------------------------   
``` 

### Маршрутизация 
**(config-if-gpon-0/4)#**`display ont wan-info 10 23` - настр-ки WAN на ONT (Маршрутизация)  
```
  Index                      : 2
  Name                       :
  Service type               : Voip
  Connection type            : IP routed
  IPv4 Connection status     : Connected
  IPv4 access type           : DHCP
  IPv4 address               : 10.XXX.202.231
  Subnet mask                : 255.255.192.0
  Default gateway            : 10.XXX.192.1
  Manage VLAN                : 50
  Manage priority            : 5
  Option60                   : No
  Switch                     : Enable
  MAC address                : 08E8-4F2F-XXXX
  Priority policy            : Specified
  L2 encap-type              : IPoE
  IPv4 switch                : Enable
  IPv6 switch                : Disable
  Prefix                     : -
  Prefix access mode         : Invalid
  Prefix preferred time      : -
  Prefix valid time          : -
  IPv6 Connection status     : Invalid
  IPv6 address               : -
  IPv6 address status        : Invalid
  IPv6 address access mode   : Invalid
  IPv6 address preferred time: -
  IPv6 address valid time    : -
  DS-Lite Mode               : Invalid
  DS-Lite peer address       : -
  ----------------------------------------------------------------
```

### Статус Ethernet портов
**(config-if-gpon-0/9)#**`display ont port state 1 13 eth-port all` - инфа по портам 
```
  --------------------------------------------------------------------------
  ONT-ID   ONT      ONT       Speed(Mbps)   Duplex   LinkState  RingStatus
           port-ID  Port-type
  --------------------------------------------------------------------------
       1         1         GE 1000          full     up         -
       1         2         FE 100           full     up         -
       1         3         FE -             -        down       -
       1         4         FE -             -        down       -
  --------------------------------------------------------------------------
``` 
**(config-if-gpon-0/1)#**`ont remote-ping 0 4 ip-address 10.10.8.8` - пинг с модема

## Конфигурация  
**(config)#**`display current-configuration ont 0/1/0 4` - конфигурация ONT  

### Отключение ethernet-порта
**(config-if-gpon-0/2)#**`ont port attribute 10 18 eth 3 operational-state off` (on включить)

### Отключить DHCP
**(config-if-gpon-0/1)#**`ont ipconfig 0 4 dhcp reset`

## Поиск и регистрация
`display ont info by-sn 48575А4AAAAAAAAA` - поиск по SN
```
-----------------------------------------------------------------------------
  F/S/P                   : 0/1/7
  ONT-ID                  : 26
  Control flag            : active
  Run state               : online
  Config state            : normal
  Match state             : match
  DBA type                : SR
  ONT distance(m)         : 3209
  ONT last distance(m)    : 3208
  ONT battery state       : not support
  ONT power type          : -
  Memory occupation       : 55%
  CPU occupation          : 1%
  Temperature             : 70(C)
  Authentic type          : SN-auth
  SN                      : 4857544AAAAAAAAAA (HWTC-2F659C34)
  Management mode         : OMCI
  Software work mode      : normal
  Isolation state         : normal
  ONT IP 0 address/mask   : 10.57.33.73/19
  Description             : ONT_NO_DESCRIPTION
  Last down cause         : dying-gasp
  Last up time            : 2025-06-20 17:45:34+03:00
  Last down time          : 2025-06-20 15:49:50+03:00
  Last dying gasp time    : 2025-06-20 15:49:50+03:00
  ONT online duration     : 1 day(s), 18 hour(s), 57 minute(s), 43 second(s)
  ONT system up duration  : -
  Type C support          : Not support
  Interoperability-mode   : ITU-T
  Power reduction status  : -
  FEC upstream state      : use-profile-config
  -----------------------------------------------------------------------------
```

`display ont autofind all` - поиск незарегистрированных ONT на блоке
```
   ----------------------------------------------------------------------------
   Number              : 1
   F/S/P               : 0/1/3
   Ont SN              : 4857544383E6AAAA (HWTC-83E6CF9D)
   Password            : 0x00000000000000000000
   Loid                :
   Checkcode           :
   VendorID            : HWTC
   Ont Version         : 167C.A
   Ont SoftwareVersion : V5R019C00S100
   Ont EquipmentID     : HG8245Hv5
   Ont Customized Info : PROVIDERNAME
   Ont autofind time   : 2025-03-26 15:35:08+03:00
   ----------------------------------------------------------------------------
   Number              : 2
   F/S/P               : 0/2/6
   Ont SN              : 485754438DF6AAAA (HWTC-8DF6B29D)
   Password            : 0x00000000000000000000
   Loid                :
   Checkcode           :
   VendorID            : HWTC
   Ont Version         : 167C.A
   Ont SoftwareVersion : V5R019C00S100
   Ont EquipmentID     : HG8245Hv5
   Ont Customized Info : PROVIDERNAME
   Ont autofind time   : 2025-06-06 09:37:48+03:00
   ----------------------------------------------------------------------------
```
`display current-configuration | include 48575А4380F4AAAA` - посмотреть где сидит SN  
`ping 10.165.104.151, display arp 10.165.107.163` - найти модем который поднимает телефонию  

`display location 4cf9-5dd3-1aaa` - найти модем по маку (мак в формате xxxx-xxxx-xxxx)  
`(config)#display mac address all | include 60f1-8a49-aaaa` - поиск по определенному маку  
```
  -----------------------------------------------------------------------
   SRV-P BUNDLE TYPE MAC            MAC TYPE F /S /P   VPI  VCI   VLAN ID
   INDEX INDEX
  -----------------------------------------------------------------------
   13048     -  gpon 60f1-8a49-aaaa dynamic  0 /1 /7   2    70       2621
  -----------------------------------------------------------------------
```

### Разрегистрация ONT
```
(config)#interface gpon 0/1
(config-if-gpon-0/12)#ont delete 3 4
```

### Регистрация ONT
```
(config)#interface gpon 0/0
(config-if-gpon-0/0)#ont delete 0 0
(config-if-gpon-0/0)#ont add 6 31 sn-auth 4857544AAAAAAA omci ont-lineprofile-id 2001 ont-srvprofile-id 1001 desc "ONT_NO_DESCRIPTION"
```

## VLAN  
`display service-port port 0/5/13 ont 14` - список VLAN на ONT 
```
  -----------------------------------------------------------------------------
   INDEX VLAN VLAN     PORT F/ S/ P VPI  VCI   FLOW  FLOW       RX   TX   STATE
         ID   ATTR     TYPE                    TYPE  PARA
  -----------------------------------------------------------------------------
   11348 1237 common   gpon 0/1 /7  26   5     vlan  50         205  205  up
   11383  130 common   gpon 0/1 /7  26   4     vlan  40         204  204  up
  -----------------------------------------------------------------------------
``` 
`display mac-address vlan 1000` - проверка одинаковых MAC  
`display mac-address max-mac-count service-port 3139` - кол-во MAC по влану  
`undo service-port 898` - удалить услугу по индексу VLAN
> (может прервать операцию если остался мультикаст, тогда необх. сперва удалить мультикаст)   

## Профили

`display ont-lineprofile gpon all` - Проверка профилей созданных на OLT
```
  ------------------------------------------------------------------------------
  Profile-ID  Profile-name                                Binding times
  ------------------------------------------------------------------------------
  0           line-profile_default_0                      0
  2001        line-profile_2001                           1795
  4052        VPN-1GB                                     0
  4088        test_IQM                                    1
  6001        MDU_HUAWEI                                  1
  ------------------------------------------------------------------------------
```

`display current-configuration ont 0/0/0 0` - Проверить профиль абонента
```
[MA5600V800R018: 8510]
#
[gpon]
  <gpon-0/4>
 interface gpon 0/4
 ont add 5 18 sn-auth "4857544AAAAAAAA" omci ont-lineprofile-id 2001
 ont-srvprofile-id 1001 desc "ONT_NO_DESCRIPTION"
#
```

Проверка скорости профиля (down)
`display traffic table ip index 201` - (201 заменить на нужный индекс)
```
  ------------------------------------------------
  TD Index               : 201
  TD Name                : PPPoE-DOWN
  Priority               : 2
  Copy Priority          : -
  Mapping Index          : -
  CTAG Mapping Priority  : -
  CTAG Mapping Index     : -
  CTAG Default Priority  : 0
  Priority Policy        : tag-pri
  CIR                    : 204800 kbps
  CBS                    : 38400000 bytes
  PIR                    : 614400 kbps
  PBS                    : 57600000 bytes
  Fix                    : 0 kbps
  CAR Threshold Profile  : -
  Color Mode             : color-blind
  Color Policy           : dei
  Referenced Status      : used
  E2E Mapping Priority   : -
  E2E Mapping Index      : -
  E2E Default Priority   : -
  Yellow WRR Weight      : auto
  Green WRR Weight       : auto
  ------------------------------------------------
```

## Multicast  
`display igmp user service-port 642` - проверка мультикаста по **index**  
`display igmp user online all` - проверка мультикаста на рабочих стб онлайн  
`display multicast flow-statistic vlan 642 ip x.x.x.x` - проверить перенаправление трафика по IP  

### Добавить Multicast  
Предварительно перейти в настройку командой `#btv`     
`(config-btv)#igmp user delete service-port 642` - удалить мультикаст  
`(config-btv)#igmp user modify service-port 642 max-program 4` - добавить мультикаст  

## Перезагрузка и сброс ONT  
`(config-if-gpon-0/13)#ont factory-setting-restore 2 1` - Ресет (Полный сброс)  
`(config-if-gpon-0/13)#ont reset 2 1` - Перезагрузка (не путать со сбросом)    
> Для huawei если указано в скобках (config-if-gpon-X/X) то необходимо   
предварительно зайти в интерфейс командой `(config)#interface gpon X/X`  

> Предварительно не забыть перейти в привилегированный режим командой `enable`  
 и включить просмотр конфига через `config`

## Параметры линии и статистика отключений

### Проверка рабочих по сплиттеру
`display ont info summary 0/1/7`  
```
  Command is being executed. Please wait
  ------------------------------------------------------------------------------
  In port 0/1/7, the total of ONTs are: 23, online: 19
  ------------------------------------------------------------------------------
  ONT  Run     Last                Last                Last
  ID   State   UpTime              DownTime            DownCause
  ------------------------------------------------------------------------------
  0    online  2025-06-22 08:51:53 2025-06-21 17:12:05 dying-gasp
  1    online  2025-05-19 19:59:24 2025-05-19 18:18:27 LOSi/LOBi
  2    online  2025-05-19 19:59:12 2025-05-19 18:18:33 dying-gasp
    ------------------------------------------------------------------------------
  ONT        SN        Type          Distance Rx/Tx power  Description
  ID                                    (m)      (dBm)
  ------------------------------------------------------------------------------
  0   4857544AAAAAAAAA HG8245Hv5        3273  -17.42/1.88  ONT_NO_DESCRIPTION
  1   4857544BBBBBBBBB HG8245Hv5        3216  -18.01/2.20  ONT_NO_DESCRIPTION
  3   4857544CCCCCCCCC HG8245Hv5        -     -/-          ONT_NO_DESCRIPTION
```
`display ont info 0 16 3 all`  - проверка ЛОС по сплиттеру (Вариант 2)  
```
  -----------------------------------------------------------------------------
  F/S/P   ONT         SN         Control     Run      Config   Match    Protect
          ID                     flag        state    state    state    side
  -----------------------------------------------------------------------------
  0/ 1/7    0  4857544AAAAAAAAA  active      online   normal   match    no
  0/ 1/7    1  485754BBBBBBBBBB  active      online   normal   match    no
  0/ 1/7    2  4857544CCCCCCCCC  active      offline  initial  initial  no
```
`display board 0/0` - количество рабочих на плате  
```
  ---------------------------------------
  Board Name          : H805GPFD
  Board Status        : Normal
  ---------------------------------------

  ------------------------------------------------------------------------------
  Power Status      Power-off cause                    Power-off Time
  ------------------------------------------------------------------------------
  POWER-ON          -                                  -
  ------------------------------------------------------------------------------
  -------------------------------------------------------------
    Port   Port   min-distance   max-distance   Optical-module
           type       (km)           (km)           status
  -------------------------------------------------------------
    0     GPON        0              20             Online
    1     GPON        0              20             Online
    2     GPON        0              20             Online
    3     GPON        0              20             Online
  -------------------------------------------------------------
  -----------------------------------------------------------------------------
  F/S/P   ONT         SN         Control     Run      Config   Match    Protect
          ID                     flag        state    state    state    side
  -----------------------------------------------------------------------------
  0/ 1/0    0  4857544AAAAAAAAA  active      offline  initial  initial  no
  0/ 1/0    1  4857544BBBBBBBBB  active      online   normal   match    no
  0/ 1/0    2  4857544CCCCCCCCC  active      online   normal   match    no
```
## Разрывы соединения
**(config-if-gpon-0/9)**`ont register info-info 6 8` - когда и почему уходил в оффлайн
```
 ------------------------------------------------------------------------------
  Index               : 10
  Auth-type           : SN-auth
  SN                  : 4857544AAAAAAAAA (HWTC-2F659C34)
  TYPE                : 245A
  UpTime              : 2025-06-20 17:45:33+03:00
  DownTime            : -
  DownCause           : -
 ------------------------------------------------------------------------------
  Index               : 9
  Auth-type           : SN-auth
  SN                  : 4857544BBBBBBBBB (HWTC-2F659C34)
  TYPE                : 245A
  UpTime              : 2025-06-19 12:56:39+03:00
  DownTime            : 2025-06-20 15:49:50+03:00
  DownCause           : ONT dying-gasp
```

### Оптические параметры
**(config-if-gpon-0/4)#**`display ont optical-info 9 2` - оптические параметры ONT 
```
  -----------------------------------------------------------------------------
  ONU NNI port ID                        : 0
  Module type                            : GPON
  Module sub-type                        : CLASS B+
  Used type                              : ONU
  Encapsulation Type                     : BOSA ON BOARD
  Optical power precision(dBm)           : 3.0
  Vendor name                            : HUAWEI
  Vendor rev                             : -
  Vendor PN                              : HW-BOB-0002
  Vendor SN                              : 1439E1171AAAA
  Date Code                              : 14-11-09
  Rx optical power(dBm)                  : -17.82
  Rx power current warning threshold(dBm): [-,-]
  Rx power current alarm threshold(dBm)  : [-29.0,-7.0]
  Tx optical power(dBm)                  : 2.04
  Tx power current warning threshold(dBm): [-,-]
  Tx power current alarm threshold(dBm)  : [0.0,5.0]
  Laser bias current(mA)                 : 9
  Tx bias current warning threshold(mA)  : [-,-]
  Tx bias current alarm threshold(mA)    : [2.000,100.000]
  Temperature(C)                         : 42
  Temperature warning threshold(C)       : [-,-]
  Temperature alarm threshold(C)         : [-61,95]
  Voltage(V)                             : 3.300
  Supply voltage warning threshold(V)    : [-,-]
  Supply voltage alarm threshold(V)      : [3.000,3.600]
  OLT Rx ONT optical power(dBm)          : -19.00
  CATV Rx optical power(dBm)             : -
  CATV Rx power alarm threshold(dBm)     : [-,-]
  -----------------------------------------------------------------------------
```
**(config-if-gpon-0/5)#**`display ont optical-info 14 all` - параметры по блоку  
```
  -----------------------------------------------------------------------------
  ONT  Rx power  Tx power  OLT Rx ONT  Temperature  Voltage  Current  Distance
  ID   (dBm)     (dBm)     power(dBm)  (C)          (V)      (mA)     (m)
  -----------------------------------------------------------------------------
    0  -17.35    2.02      -18.10      47           3.320    8        3273
    1  -17.93    2.17      -18.83      51           3.320    7        3216
    2  -16.12    1.99      -17.55      48           3.360    7        3272
```  
**(config)#**`display alarm history alarmparameter 0/6/3 detail` - выявить аб-та который ложит сплиттер  
```
  Now system is searching the alarm, please wait......

  ALARM 3390311 RECOVERY CLEARED 0x2e12a00b SERVICE QUALITY 2025-06-22 08:51:50+03:00
  ALARM NAME  : The dying-gasp of GPON ONTi (DGi) recovers
  SRVEFF      : NSA
  PARAMETERS  : FrameID: 0, SlotID: 1, PortID: 7, ONT ID: 0, Equipment ID:
                HG8245Hv5
  DESCRIPTION : The dying-gasp of ONT recovers
  CAUSE       : The power supply of the ONT recovers from the abnormal state
  ADVICE      : No need to deal with it
  --- END
```

## Информация по ONT
### Полная информация по ONT
**(config-if-gpon-0/4)#**`display ont info 10 23`  
```
 -----------------------------------------------------------------------------
  F/S/P                   : 0/1/7
  ONT-ID                  : 26
  Control flag            : active
  Run state               : online
  Config state            : normal
  Match state             : match
  DBA type                : SR
  ONT distance(m)         : 3209
  ONT last distance(m)    : 3208
  ONT battery state       : not support
  ONT power type          : -
  Memory occupation       : 55%
  CPU occupation          : 1%
  Temperature             : 70(C)
  Authentic type          : SN-auth
  SN                      : 4857544XXXXXXXX (HWTC-2F659C34)
  Management mode         : OMCI
  Software work mode      : normal
  Isolation state         : normal
  ONT IP 0 address/mask   : 10.57.XX.73/19
  Description             : ONT_NO_DESCRIPTION
  Last down cause         : dying-gasp
  Last up time            : 2025-06-20 17:45:34+03:00
  Last down time          : 2025-06-20 15:49:50+03:00
  Last dying gasp time    : 2025-06-20 15:49:50+03:00
  ONT online duration     : 1 day(s), 18 hour(s), 44 minute(s), 41 second(s)
  ONT system up duration  : -
  Type C support          : Not support
  Interoperability-mode   : ITU-T
  Power reduction status  : -
  FEC upstream state      : use-profile-config
  -----------------------------------------------------------------------------
  VoIP configure method   : Default
  -----------------------------------------------------------------------------
  Line profile ID      : 2001
  Line profile name    : line-profile_2001
  -----------------------------------------------------------------------------
  FEC upstream switch :Disable
  OMCC encrypt switch :Off
  Qos mode            :PQ
  Mapping mode        :VLAN
  TR069 management    :Disable
  TR069 IP index      :0
```

### Список MAC
**(config)#**`display mac-address port 0/5/4 ont 9`  
```
  -----------------------------------------------------------------------
   SRV-P BUNDLE TYPE MAC            MAC TYPE F /S /P   VPI  VCI   VLAN ID
   INDEX INDEX
  -----------------------------------------------------------------------
   13048     -  gpon 60f1-XXXX-34ec dynamic  0 /1 /7   2    70       2621
   13047     -  gpon 60f1-XXXX-34e4 dynamic  0 /1 /7   2    5        1237
   13046     -  gpon 60f1-XXXX-34e3 dynamic  0 /1 /7   2    4         130
  -----------------------------------------------------------------------
  Total: 3
  Note: F--Frame, S--Slot, P--Port, F/S/P indicates PW Index for PW,
        A--The MAC address is learned or configured on the aggregation port,
        VPI indicates CM index for DOCSIS,
        v/e--vlan/encap, pritag--priority-tagged,
        ppp--pppoe, ip--ipoe, ip4--ipv4oe, ip6--ipv6oe
```

### Траффик 
**(config-if-gpon-0/2)#**`display ont traffic 9 12`
```
 ----------------------------------------------------------------
  Traffic Information
 ----------------------------------------------------------------
 Up traffic (kbps)          :  0
 Down traffic (kbps)        :  0
 ----------------------------------------------------------------   
``` 

### Маршрутизация 
**(config-if-gpon-0/4)#**`display ont wan-info 10 23` - настр-ки WAN на ONT (Маршрутизация)  
```
  Index                      : 2
  Name                       :
  Service type               : Voip
  Connection type            : IP routed
  IPv4 Connection status     : Connected
  IPv4 access type           : DHCP
  IPv4 address               : 10.XXX.202.231
  Subnet mask                : 255.255.192.0
  Default gateway            : 10.XXX.192.1
  Manage VLAN                : 50
  Manage priority            : 5
  Option60                   : No
  Switch                     : Enable
  MAC address                : 08E8-4F2F-XXXX
  Priority policy            : Specified
  L2 encap-type              : IPoE
  IPv4 switch                : Enable
  IPv6 switch                : Disable
  Prefix                     : -
  Prefix access mode         : Invalid
  Prefix preferred time      : -
  Prefix valid time          : -
  IPv6 Connection status     : Invalid
  IPv6 address               : -
  IPv6 address status        : Invalid
  IPv6 address access mode   : Invalid
  IPv6 address preferred time: -
  IPv6 address valid time    : -
  DS-Lite Mode               : Invalid
  DS-Lite peer address       : -
  ----------------------------------------------------------------
```

### Статус Ethernet портов
**(config-if-gpon-0/9)#**`display ont port state 1 13 eth-port all` - инфа по портам 
```
  --------------------------------------------------------------------------
  ONT-ID   ONT      ONT       Speed(Mbps)   Duplex   LinkState  RingStatus
           port-ID  Port-type
  --------------------------------------------------------------------------
       1         1         GE 1000          full     up         -
       1         2         FE 100           full     up         -
       1         3         FE -             -        down       -
       1         4         FE -             -        down       -
  --------------------------------------------------------------------------
``` 
**(config-if-gpon-0/1)#**`ont remote-ping 0 4 ip-address 10.10.8.8` - пинг с модема

## Конфигурация  
**(config)#**`display current-configuration ont 0/1/0 4` - конфигурация ONT  

### Отключение ethernet-порта
**(config-if-gpon-0/2)#**`ont port attribute 10 18 eth 3 operational-state off` (on включить)

### Отключить DHCP
**(config-if-gpon-0/1)#**`ont ipconfig 0 4 dhcp reset`

## Поиск и регистрация
`display ont info by-sn 48575А4AAAAAAAAA` - поиск по SN
```
-----------------------------------------------------------------------------
  F/S/P                   : 0/1/7
  ONT-ID                  : 26
  Control flag            : active
  Run state               : online
  Config state            : normal
  Match state             : match
  DBA type                : SR
  ONT distance(m)         : 3209
  ONT last distance(m)    : 3208
  ONT battery state       : not support
  ONT power type          : -
  Memory occupation       : 55%
  CPU occupation          : 1%
  Temperature             : 70(C)
  Authentic type          : SN-auth
  SN                      : 4857544AAAAAAAAAA (HWTC-2F659C34)
  Management mode         : OMCI
  Software work mode      : normal
  Isolation state         : normal
  ONT IP 0 address/mask   : 10.57.33.73/19
  Description             : ONT_NO_DESCRIPTION
  Last down cause         : dying-gasp
  Last up time            : 2025-06-20 17:45:34+03:00
  Last down time          : 2025-06-20 15:49:50+03:00
  Last dying gasp time    : 2025-06-20 15:49:50+03:00
  ONT online duration     : 1 day(s), 18 hour(s), 57 minute(s), 43 second(s)
  ONT system up duration  : -
  Type C support          : Not support
  Interoperability-mode   : ITU-T
  Power reduction status  : -
  FEC upstream state      : use-profile-config
  -----------------------------------------------------------------------------
```

`display ont autofind all` - поиск незарегистрированных ONT на блоке
```
   ----------------------------------------------------------------------------
   Number              : 1
   F/S/P               : 0/1/3
   Ont SN              : 4857544383E6AAAA (HWTC-83E6CF9D)
   Password            : 0x00000000000000000000
   Loid                :
   Checkcode           :
   VendorID            : HWTC
   Ont Version         : 167C.A
   Ont SoftwareVersion : V5R019C00S100
   Ont EquipmentID     : HG8245Hv5
   Ont Customized Info : PROVIDERNAME
   Ont autofind time   : 2025-03-26 15:35:08+03:00
   ----------------------------------------------------------------------------
   Number              : 2
   F/S/P               : 0/2/6
   Ont SN              : 485754438DF6AAAA (HWTC-8DF6B29D)
   Password            : 0x00000000000000000000
   Loid                :
   Checkcode           :
   VendorID            : HWTC
   Ont Version         : 167C.A
   Ont SoftwareVersion : V5R019C00S100
   Ont EquipmentID     : HG8245Hv5
   Ont Customized Info : PROVIDERNAME
   Ont autofind time   : 2025-06-06 09:37:48+03:00
   ----------------------------------------------------------------------------
```
`display current-configuration | include 48575А4380F4AAAA` - посмотреть где сидит SN  
`ping 10.165.104.151, display arp 10.165.107.163` - найти модем который поднимает телефонию  

`display location 4cf9-5dd3-1aaa` - найти модем по маку (мак в формате xxxx-xxxx-xxxx)  
`(config)#display mac address all | include 60f1-8a49-aaaa` - поиск по определенному маку  
```
  -----------------------------------------------------------------------
   SRV-P BUNDLE TYPE MAC            MAC TYPE F /S /P   VPI  VCI   VLAN ID
   INDEX INDEX
  -----------------------------------------------------------------------
   13048     -  gpon 60f1-8a49-aaaa dynamic  0 /1 /7   2    70       2621
  -----------------------------------------------------------------------
```

### Разрегистрация ONT
```
(config)#interface gpon 0/1
(config-if-gpon-0/12)#ont delete 3 4
```

### Регистрация ONT
```
(config)#interface gpon 0/0
(config-if-gpon-0/0)#ont delete 0 0
(config-if-gpon-0/0)#ont add 6 31 sn-auth 4857544AAAAAAA omci ont-lineprofile-id 2001 ont-srvprofile-id 1001 desc "ONT_NO_DESCRIPTION"
```

## VLAN  
`display service-port port 0/5/13 ont 14` - список VLAN на ONT 
```
  -----------------------------------------------------------------------------
   INDEX VLAN VLAN     PORT F/ S/ P VPI  VCI   FLOW  FLOW       RX   TX   STATE
         ID   ATTR     TYPE                    TYPE  PARA
  -----------------------------------------------------------------------------
   11348 1237 common   gpon 0/1 /7  26   5     vlan  50         205  205  up
   11383  130 common   gpon 0/1 /7  26   4     vlan  40         204  204  up
  -----------------------------------------------------------------------------
``` 
`display mac-address vlan 1000` - проверка одинаковых MAC  
`display mac-address max-mac-count service-port 3139` - кол-во MAC по влану  
`undo service-port 898` - удалить услугу по индексу VLAN
> (может прервать операцию если остался мультикаст, тогда необх. сперва удалить мультикаст)   

## Профили

`display ont-lineprofile gpon all` - Проверка профилей созданных на OLT
```
  ------------------------------------------------------------------------------
  Profile-ID  Profile-name                                Binding times
  ------------------------------------------------------------------------------
  0           line-profile_default_0                      0
  2001        line-profile_2001                           1795
  4052        VPN-1GB                                     0
  4088        test_IQM                                    1
  6001        MDU_HUAWEI                                  1
  ------------------------------------------------------------------------------
```

`display current-configuration ont 0/0/0 0` - Проверить профиль абонента
```
[MA5600V800R018: 8510]
#
[gpon]
  <gpon-0/4>
 interface gpon 0/4
 ont add 5 18 sn-auth "4857544AAAAAAAA" omci ont-lineprofile-id 2001
 ont-srvprofile-id 1001 desc "ONT_NO_DESCRIPTION"
#
```

Проверка скорости профиля (down)
`display traffic table ip index 201` - (201 заменить на нужный индекс)
```
  ------------------------------------------------
  TD Index               : 201
  TD Name                : PPPoE-DOWN
  Priority               : 2
  Copy Priority          : -
  Mapping Index          : -
  CTAG Mapping Priority  : -
  CTAG Mapping Index     : -
  CTAG Default Priority  : 0
  Priority Policy        : tag-pri
  CIR                    : 204800 kbps
  CBS                    : 38400000 bytes
  PIR                    : 614400 kbps
  PBS                    : 57600000 bytes
  Fix                    : 0 kbps
  CAR Threshold Profile  : -
  Color Mode             : color-blind
  Color Policy           : dei
  Referenced Status      : used
  E2E Mapping Priority   : -
  E2E Mapping Index      : -
  E2E Default Priority   : -
  Yellow WRR Weight      : auto
  Green WRR Weight       : auto
  ------------------------------------------------
```

## Multicast  
`display igmp user service-port 642` - проверка мультикаста по **index**  
`display igmp user online all` - проверка мультикаста на рабочих стб онлайн  
`display multicast flow-statistic vlan 642 ip x.x.x.x` - проверить перенаправление трафика по IP  

### Добавить Multicast  
Предварительно перейти в настройку командой `#btv`     
`(config-btv)#igmp user delete service-port 642` - удалить мультикаст  
`(config-btv)#igmp user modify service-port 642 max-program 4` - добавить мультикаст  

## Перезагрузка и сброс ONT  
`(config-if-gpon-0/13)#ont factory-setting-restore 2 1` - Ресет (Полный сброс)  
`(config-if-gpon-0/13)#ont reset 2 1` - Перезагрузка (не путать со сбросом)    
