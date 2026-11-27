Перед началом работы следует перейти из пользовательского в привилегированный режим командой `enable`, 
затем перейти в режим конфигурации через `config` 

> Для Huawei если указано в скобках (config-if-gpon-X/X) то необходимо   
предварительно зайти в интерфейс командой `(config)#interface gpon X/X`  

Просмотреть историю использованных за сеанс команд `display history-command`   
> CLI поддерживает две команды для вызова справки: команда “help” и “?”  

## Информация по ONT

**(config-if-gpon-0/4)#**`display ont info 10 23` либо `#display ont info 0 7 10 23` (без входа в интерфейс)
```cfg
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

> Log Last Uptime - последний запуск ONT (uptime)

При нормальной работе должны быть выставлены:  
``` 
 Control flag : active // ONU активна на OLT  
 Run state : online // ONU в сети, если oofline проблема с линией или ONU
 Config state : normal // Если failed то проблема с конфигом
 Match state : match   // Если failed профиль связанный с ONT, не соответствует фактическим возможностям ONT.
```

Когда состояние конфигурации не выполняется, состояние работы отключено или состояние соответствия не соответствует:  
- Если флаг управления (Control flag) деактивирован, выполните команду ont active для активации ONU.
- Если Run state offline, возможно оборудование выключено либо повреждена физическая линия или оптический модуль. 
- Если состояние конфигурации (onfig state) не выполняется, возможно сконфигурированные возможности ONU превышают фактические возможности. В этом случае выполните команду display ont failed-configuration в режиме диагностики (diagnose), чтобы проверить причину сбоя.
- Если ONU Match state failed то профиль связанный с ONT не соответствует фактическим возможностям. В этом случае выполните команду display ont capability, чтобы узнать фактические возможности ONU, а затем выберите один из следующих режимов для изменения конфигурации ONU. Создайте соответствующий профиль ONU в соответствии с фактическими возможностями ONU, а затем выполните команду ont modify для изменения данных конфигурации ONU. Измените профиль ONU в соответствии с фактическими возможностями ONU и сохраните изменения. 

### Параметры линии и статистика отключений

#### Состояние ONT по сплиттеру
`display ont info summary 0/1/7`  
```cfg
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
  1   4857544CCCCCCCCC HG8245H-256M     -     -/-          ONT_NO_DESCRIPTION
  2   54525352AAAAAAAA TS-4224          2938  -14.25/1.54  ONT_NO_DESCRIPTION
  3   44504450AAAAAAAA MA670V3-H        2908  -/-          ONT_NO_DESCRIPTION
  4   48575443AAAAAAAA ZXG412D          2108  -/-          ONT_NO_DESCRIPTION   
```
- Dying-gasp (DGI) Питание ONT ненормальное или ONT выключен  
- LOFi (потеря кадра ONUi) - канал данных не может передавать данные, нет связи с ONT
- LOSi/LOBi (потеря сигнала ONUi) - OLT не получить оптический сигнал от ONT  
- LOS (потеря сигнала) - Оптоволокно сломано, имеет плохой контакт или OLT не может получить сигнал с модема  
- [LOAi (Loss of Acknowledgement message with ONT ID)](https://gponsolution.com/ploam-message-with-onti-loai-occurs.html) - Проблема с ONT либо с каналом передачи  
- LOAMi/LOPCi — Потеря служебных сообщений PLOAM или канала связи с абонентским терминалом (ONT/ONU).
- [SFi](https://info.support.huawei.com/hedex/api/pages/EDOC1100331202/FEM1012J/08/resources/en-us_alarmref_0000001147697400.html) - Проблема с ONT, или каналом передачи
- [LCDGi](https://info.support.huawei.com/hedex/api/pages/EDOC1100413634/FEN1022J/02/resources/en-us_alarmref_0000001147537590.html) - Неверное разграничение заголовка GEM-кадра.  
- link-down - проблема возможна с терминалом, ОРШ, ОРК, портом и.т.д. Начинать с проверки оконечного терминала.     
 
`display ont info 0 16 3 all`  - проверка ЛОС по сплиттеру (Вариант 2)  
```cfg
  -----------------------------------------------------------------------------
  F/S/P   ONT         SN         Control     Run      Config   Match    Protect
          ID                     flag        state    state    state    side
  -----------------------------------------------------------------------------
  0/ 1/7    0  4857544AAAAAAAAA  active      online   normal   match    no
  0/ 1/7    1  485754BBBBBBBBBB  active      online   normal   match    no
  0/ 1/7    2  4857544CCCCCCCCC  active      offline  initial  initial  no
```

**Просмотр полной информации о порте ADSL**  
**(config)**`display interface adsl 0/14/1`  
```cfg
 Adsl  0/14/ 1 is up
  The ADSL link is active
  Description : -
  Bind line-profile No.342      2SD_i
  Bind alarm-profile No.1       DEFVAL
  Bind no ext-profile
  Bind no dynamic-profile
  Hardware is ATU-C
  Last up time                           : 2025-07-11    13:02:54.710
  Last down time                         : 2025-07-11    13:02:28.80
  Current operational mode               : G992.5-Annex A
  Current downstream Rate (kbps)         : 8161
  Current upstream Rate (kbps)           : 257
  Total count of line training           : 0
  Total up stream cells num (cell)       : 40361931
  Total up stream packets num (packet)   : 14750364
  Total down stream cells num (cell)     : 79998980
  Total down stream packets num (packet) : 199750044
  Total down stream packets num discarded
  Due to congestion (packet)             : 30236

  PVC   0/33
  PVC encapsulation                      : Bridge LLC
  Flow type                              : -
  Flow para                              : -
  Rx-cttr                                : 6
  Tx-cttr                                : 6
  VLAN                                   : 1750
  Max mac-address learning count         : 255
  Up stream cells num (cell)             : 16108
  Up stream packets num (packet)         : 6750
  Down stream cells num (cell)           : 6462380
  Down stream packets num (packet)       : 3144678

  PVC   5/38
  PVC encapsulation                      : Bridge LLC
  Flow type                              : -
  Flow para                              : -
  Rx-cttr                                : 6
  Tx-cttr                                : 6
  VLAN                                   : 136
  Max mac-address learning count         : 255
  Up stream cells num (cell)             : 2897224
  Up stream packets num (packet)         : 1108512
  Down stream cells num (cell)           : 14697445
  Down stream packets num (packet)       : 7261267
```
> Больше информации на примере команды [display dsl interface](https://info.support.huawei.com/hedex/api/pages/EDOC1100331435/AEM10132/04/resources/dc/display_dsl_interface_shdsl_view.html)  

**Просмотреть статус всех интерфейсов DSL на DLSAM**  
**(config)**`display dsl all interface`
```cfg
 --------------------------------------------------------------
 DSL driver and PHY status
      Line0:
      Training status                      : Showtime
      Transmission mode                    : VDSL2
      VDSL2 profile                        : Profile 17a
      Line status                          : No Defect
      Downstream max. attainable rate(Kbps): 142372
      Upstream max. attainable rate(Kbps)  : 63853
      Downstream actual net data rate(Kbps): 60016
      Upstream actual net data rate(Kbps)  : 20013
      Downstream SNR margin(dB)            : 28.8
      Upstream SNR margin(dB)              : 31.9
      Downstream attenuation(dB)           : 0.0
      Upstream attenuation(dB)             : 0.0
      Downstream output power(dBm)         : 14.5
      Upstream output power(dBm)           : -6.4
      Downstream total cells               : 1348781845
      Upstream total cells                 : 0
      Downstream data cells                : 0
      Upstream data cells                  : 0
      Downstream bit errors                : 0
      Upstream bit errors                  : 0
      Total drop cells                     : 0
      Downstream total ES count            : 60
      Upstream total ES count              : 0
      Downstream total SES count           : 59
      Upstream total SES count             : 0
      Downstream total UAS count           : 849
      Upstream total UAS count             : 849
      Total AS count                       : 86128

      Line1:
      Training status                      : Showtime
      Transmission mode                    : VDSL2
      VDSL2 profile                        : Profile 17a
      Line status                          : No Defect
      Downstream max. attainable rate(Kbps): 145984
      Upstream max. attainable rate(Kbps)  : 64009
      Downstream actual net data rate(Kbps): 60016
      Upstream actual net data rate(Kbps)  : 20013
      Downstream SNR margin(dB)            : 28.0
      Upstream SNR margin(dB)              : 32.4
      Downstream attenuation(dB)           : 0.0
      Upstream attenuation(dB)             : 0.0
      Downstream output power(dBm)         : 13.1
      Upstream output power(dBm)           : -6.5
      Downstream total cells               : 1360438742
      Upstream total cells                 : 0
      Downstream data cells                : 0
      Upstream data cells                  : 0
      Downstream bit errors                : 0
      Upstream bit errors                  : 0
      Total drop cells                     : 0
      Downstream total ES count            : 59
      Upstream total ES count              : 0
      Downstream total SES count           : 56
      Upstream total SES count             : 0
      Downstream total UAS count           : 683
      Upstream total UAS count             : 683
      Total AS count                       : 86230

 Line capability
      Bitswap                              : On
      SRA                                  : Off
      Trellis coding                       : On

 Board version
      vendor ID                            : 0xB5 0 "BDCM" 0 0
      vendor serial                        : 10000000000000000000000000000000
      Board ID                             : 963168MBV_17A
      Software version                     : 4.12L.08
      Bootloader (CFE) version             : 1.0.38-112.118
      DSL PHY and driver version           : A2pvbF038j.d24h
      Build timestamp                      : 20170706_1814

 ATU-C version                                                                                                               
      vendor ID                            : BDCM:0x938f                                                                     
      vendor number                        : 0x938f  
 -------------------------------------------------------------- 
```

#### Разрывы соединения
**(config-if-gpon-0/9)**`display ont register info 6 8` - когда и почему уходил в оффлайн
```cfg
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

**Проверка разрывов DSL на DSLAM**  
`(config)#display statistics performance 0/9/20 last-24hours` (либо current-24hours)  
Count of line initialization attempts: 0 - число указывает количество разрывов  

**Предупреждения c ONT (для GPON)**  
**(config-if-gpon-0/1)#**`display ont alarm-state 7 26`
```
  ---------------------------------------------------------------------
  F/S/P              : 0/1/7
  ---------------------------------------------------------------------
  ONT ID             : 26
  Active Alarm List  :
  (1)The loss of signals occurs on the ethernet port of the ONT(ETH
      Port ID:1)
  (2)The loss of signals occurs on the ethernet port of the ONT(ETH
      Port ID:2)
  ---------------------------------------------------------------------
```

#### Оптические параметры
**(config-if-gpon-0/4)#**`display ont optical-info 9 2` - оптические параметры ONT 
```cfg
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
```cfg
  -----------------------------------------------------------------------------
  ONT  Rx power  Tx power  OLT Rx ONT  Temperature  Voltage  Current  Distance
  ID   (dBm)     (dBm)     power(dBm)  (C)          (V)      (mA)     (m)
  -----------------------------------------------------------------------------
    0  -17.35    2.02      -18.10      47           3.320    8        3273
    1  -17.93    2.17      -18.83      51           3.320    7        3216
    2  -16.12    1.99      -17.55      48           3.360    7        3272
```  
**(config)#**`display alarm history alarmparameter 0/6/3 detail` - выявить аб-та который ложит сплиттер  
```cfg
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

**(config-if-gpon-0/1)**`#display port state 7` - Проверить статус порта на сплиттере (all просмотреть все)  
```cfg
 ----------------------------------------------------------------------------
  Port Information
  ----------------------------------------------------------------------------
  F/S/P                        0/1/7
  Port state                   Online
  Last down cause              LOS
  Last up time                 2025-05-19 19:59:09+03:00
  Last down time               2025-05-19 18:21:22+03:00
  Port energy-saving flag      No
  xPON MAC chipset state       Normal
  Signal detect                Normal
  Available bandwidth(Kbps)    993032
  Illegal rogue ONT            Inexistent
  ----------------------------------------------------------------------------
  Optical Module State
  ----------------------------------------------------------------------------
  Optical Module status        Online
  Laser state                  Normal
  TX fault                     Normal
  Temperature(C)               47
  TX Bias current(mA)          29
  Supply Voltage(V)            3.20
  TX power(dBm)                5.10
``` 

**DSL Просмотр пар-ров поступающих на модем**  
```
(config)#interface adsl 0/14
(config-if-adsl-0/14)#display line operation 1  
```

```cfg
 ----------------------------------------------------------
 Channel mode                              : Interleaved
 Downstream channel bit swap               : Enable
 Upstream channel bit swap                 : Enable
 Trellis mode                              : Enable
 Standard in port training                 : G992.3-Annex L
 Downstream channel rate(Kbps)             : 380              - скорость порта down
 Downstream max. attainable rate(Kbps)     : 543              - max скорость down   
 Downstream channel SNR margin(dB)         : 6.5              - сигнал/шум down
 Downstream interleaved channel delay(ms)  : 6
 Downstream channel attenuation(dB)        : 39.7             - затухание down
 Downstream total output power(dBm)        : 16.8             - сигнал down
 Upstream channel rate(Kbps)               : 418              - скорость порта up
 Upstream max. attainable rate(Kbps)       : 469              - max скорость up
 Upstream channel SNR margin(dB)           : 8.5              - сигнал/шум up
 Upstream interleaved channel delay(ms)    : 6
 Upstream channel attenuation(dB)          : 37.2             - затухание up
 Upstream total output power(dBm)          : 10.7             - сигнал up
 ----------------------------------------------------------
```
> модуляция должна стоять G992.5 : G.dmt.bisplus

**Вторичные параметры ADSL**

| Затухание сигнала (Line Attenuation):                 | Уровень шума (SNR Margin):                                     | Сигнал-шум SN Margin (Signal или Noise Margin или Signal-to-Noise Ratio(SNR)): |   
|----------------------------------------------------------|------------------------------------------------------|----------------------------------------------------------------------------|
| до 20 dB — отличная линия                                | от −65 dB до −50 dB — линия отличная                 | до 6 dB — плохая линия, присутствуют проблемы синхронизации                |   
| от 20 dB до 40 dB — рабочая линия                        | от −51 dB до −35 dB — хорошая линия                  | от 7 dB до 10 dB — возможны сбои                                           |   |   |
| от 40 dB до 50 dB — возможны сбои                        | от −36 dB до −20 dB — работа с периодическими сбоями | от 11 dB до 20 dB — хорошая линия, без проблем с синхронизацией            |   
| от 50 dB до 60 dB — периодически пропадает синхронизация | от −19 dB и выше — работа оборудования невозможна    | от 20 dB до 28 dB — очень хорошая линия                                    |   
| от 60 dB и выше — оборудование работать не будет         |                                                      | от 29 dB — отличная линия                                                  |

Проверить плата annex-B или annex-А:  
`display current-configuration section dev` - ADE - анекс-А, ADB - анекс-Б   

### Маршрутизация 

#### Трафик 

По конкретному VLAN:  
`display traffic service-port 555` - где 555 индекс сервис порта (display service-port)  

Весь траффик:  
**(config-if-gpon-0/2)#**`display ont traffic 9 12`
  
Up traffic - upstream traffic - исходящий сетевой трафик  
Down traffic - downstream traffic - входящий сетевой трафик  

```cfg
 ----------------------------------------------------------------
  Traffic Information
 ----------------------------------------------------------------
 Up traffic (kbps)          :  24792
 Down traffic (kbps)        :  1047
 ----------------------------------------------------------------   
``` 
> kbps 24792 = 24,79 mbps 

#### WAN и таблица хостов

**(config-if-gpon-0/4)#**`display ont wan-info 10 23` - настройки WAN на ONT (Маршрутизация)  
```cfg
  Index                      : 1
  Name                       : 1_TR069_R_VID_40
  Service type               : Tr069
  Connection type            : IP routed
  IPv4 Connection status     : Connected
  IPv4 access type           : DHCP
  IPv4 address               : 10.150.XXX.201
  Subnet mask                : 255.255.224.0
  Default gateway            : 10.150.XXX.1
  Manage VLAN                : 40
  Manage priority            : 0
  Multicast VLAN             : -
  NAT switch                 : Disable
  Option60                   : No
  Switch                     : Enable
  MAC address                : A008-6FF0-A399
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
 ---------------------------------------------------------------------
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
  Index                      : 3
  Name                       : 3_IPTV_B_VID_20
  Service type               : IPTV
  Connection type            : IP bridged
  IPv4 Connection status     : Connected
  IPv4 access type           : Invalid
  IPv4 address               : -
  Subnet mask                : -
  Default gateway            : -
  Manage VLAN                : 20
  Manage priority            : 4
  Multicast VLAN             : 20
  NAT switch                 : Disable
  Option60                   : No
  Switch                     : Enable
  MAC address                : --------------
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
  ---------------------------------------------------------------------
  Index                      : 4
  Name                       : 4_INTERNET_R_VID_10
  Service type               : Internet
  Connection type            : IP routed
  IPv4 Connection status     : Connected
  IPv4 access type           : PPPoE
  IPv4 address               : 100.126.XXX.149
  Subnet mask                : 255.255.255.255
  Default gateway            : 100.126.XXX.1
  Manage VLAN                : 10
  Manage priority            : 2
  Multicast VLAN             : -
  NAT switch                 : Enable
  Option60                   : No
  Switch                     : Enable
  MAC address                : A008-6FF0-A39C
  Priority policy            : Specified
  L2 encap-type              : PPPoE
  IPv4 switch                : Enable
  IPv6 switch                : Enable
  Prefix                     : -
  Prefix access mode         : PrefixDelegation
  Prefix preferred time      : -
  Prefix valid time          : -
  IPv6 Connection status     : Disconnected
  IPv6 address               : -
  IPv6 address status        : Invalid
  IPv6 address access mode   : None
  IPv6 address preferred time: -
  IPv6 address valid time    : -
  DS-Lite Mode               : Off
  DS-Lite peer address       : -
  ---------------------------------------------------------------------
  Index                      : 5
  Name                       : 5_INTERNET_B_VID_30
  Service type               : Internet
  Connection type            : IP bridged
  IPv4 Connection status     : Connected
  IPv4 access type           : Invalid
  IPv4 address               : -
  Subnet mask                : -
  Default gateway            : -
  Manage VLAN                : 30
  Manage priority            : 1
  Multicast VLAN             : -
  NAT switch                 : Disable
  Option60                   : No
  Switch                     : Enable
  MAC address                : --------------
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
  ---------------------------------------------------------------------
```

В бридже:  
```cfg
 ---------------------------------------------------------------------
  F/S/P                      : 0/10/12
  ONT ID                     : 13
  ---------------------------------------------------------------------
  Index                      : 1
  Name                       : 1_TR069_R_VID_40
  Service type               : Tr069
  Connection type            : IP routed
  IPv4 Connection status     : Connected
  IPv4 access type           : DHCP
  IPv4 address               : 10.155.XXX.192
  Subnet mask                : 255.255.224.0
  Default gateway            : 10.155.XXX.1
  Primary DNS                : 10.254.0.14
  Secondary DNS              : 10.254.0.13
  Manage VLAN                : 40
  Manage priority            : 0
  Multicast VLAN             : -
  NAT switch                 : Disable
  Option60                   : No
  Switch                     : Enable
  MAC address                : 3C78-43EA-005A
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
  IPv6 Primary DNS           : -
  IPv6 Secondary DNS         : -
  IPv6 Multicast VLAN        : -
  IPv6 address status        : Invalid
  IPv6 address access mode   : Invalid
  IPv6 address preferred time: -
  IPv6 address valid time    : -
  DS-Lite Mode               : Invalid
  DS-Lite peer address       : -
  ---------------------------------------------------------------------
  Index                      : 2
  Name                       : 2_VOIP_R_VID_50
  Service type               : Voip
  Connection type            : IP routed
  IPv4 Connection status     : Connected
  IPv4 access type           : DHCP
  IPv4 address               : 10.198.XXX.246
  Subnet mask                : 255.255.192.0
  Default gateway            : 10.198.192.1
  Primary DNS                : -
  Secondary DNS              : -
  Manage VLAN                : 50
  Manage priority            : 5
  Multicast VLAN             : -
  NAT switch                 : Disable
  Option60                   : No
  Switch                     : Enable
  MAC address                : 3C78-43EA-005B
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
  IPv6 Primary DNS           : -
  IPv6 Secondary DNS         : -
  IPv6 Multicast VLAN        : -
  IPv6 address status        : Invalid
  IPv6 address access mode   : Invalid
  IPv6 address preferred time: -
  IPv6 address valid time    : -
  DS-Lite Mode               : Invalid
  DS-Lite peer address       : -
  ---------------------------------------------------------------------
  Index                      : 3
  Name                       : 3_IPTV_B_VID_20
  Service type               : IPTV
  Connection type            : IP bridged
  IPv4 Connection status     : Connected
  IPv4 access type           : Invalid
  IPv4 address               : -
  Subnet mask                : -
  Default gateway            : -
  Primary DNS                : -
  Secondary DNS              : -
  Manage VLAN                : 20
  Manage priority            : 4
  Multicast VLAN             : 20
  NAT switch                 : Disable
  Option60                   : No
  Switch                     : Enable
  MAC address                : --------------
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
  IPv6 Primary DNS           : -
  IPv6 Secondary DNS         : -
  IPv6 Multicast VLAN        : -
  IPv6 address status        : Invalid
  IPv6 address access mode   : Invalid
  IPv6 address preferred time: -
  IPv6 address valid time    : -
  DS-Lite Mode               : Invalid
  DS-Lite peer address       : -
  ---------------------------------------------------------------------
  Index                      : 4
  Name                       : 4_INTERNET_B_VID_10
  Service type               : Internet
  Connection type            : IP bridged
  IPv4 Connection status     : Connected
  IPv4 access type           : Invalid
  IPv4 address               : -
  Subnet mask                : -
  Default gateway            : -
  Primary DNS                : -
  Secondary DNS              : -
  Manage VLAN                : 10
  Manage priority            : 2
  Multicast VLAN             : -
  NAT switch                 : Enable
  Option60                   : No
  Switch                     : Enable
  MAC address                : --------------
  Priority policy            : Specified
  L2 encap-type              : PPPoE
  IPv4 switch                : Enable
  IPv6 switch                : Disable
  Prefix                     : -
  Prefix access mode         : Invalid
  Prefix preferred time      : -
  Prefix valid time          : -
  IPv6 Connection status     : Invalid
  IPv6 address               : -
  IPv6 Primary DNS           : -
  IPv6 Secondary DNS         : -
  IPv6 Multicast VLAN        : -
  IPv6 address status        : Invalid
  IPv6 address access mode   : Invalid
  IPv6 address preferred time: -
  IPv6 address valid time    : -
  DS-Lite Mode               : Invalid
  DS-Lite peer address       : -
  ---------------------------------------------------------------------
  Index                      : 5
  Name                       : 5_INTERNET_B_VID_30
  Service type               : Internet
  Connection type            : IP bridged
  IPv4 Connection status     : Connected
  IPv4 access type           : Invalid
  IPv4 address               : -
  Subnet mask                : -
  Default gateway            : -
  Primary DNS                : -
  Secondary DNS              : -
  Manage VLAN                : 30
  Manage priority            : 1
  Multicast VLAN             : -
  NAT switch                 : Disable
  Option60                   : No
  Switch                     : Enable
  MAC address                : --------------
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
  IPv6 Primary DNS           : -
  IPv6 Secondary DNS         : -
  IPv6 Multicast VLAN        : -
  IPv6 address status        : Invalid
  IPv6 address access mode   : Invalid
  IPv6 address preferred time: -
  IPv6 address valid time    : -
  DS-Lite Mode               : Invalid
  DS-Lite peer address       : -
```

#### Статические маршруты
Проверить ip *TR-69*   
**(config-if-gpon-0/13)#**`display ont routing-table static-route 11 2` 
```cfg
 -----------------------------------------------------------------------------
 Destination ip address  : 10.254.0.0
 Destination subnet mask : 255.255.0.0
 Gateway ip address      : 10.59.128.1
 Domain name             : -
 Wan name                : 1_TR069_R_VID_40
 -----------------------------------------------------------------------------
 Total: 1
```
Более подробно:  
**(config-if-gpon-0/4)#**`display ont ipconfig 9 13`
```cfg
  --------------------------------------------------------------------
  ONT IP host index        : 0
  ONT config type          : Configuration file
  ONT IP                   : 10.141.69.207
  ONT subnet mask          : 255.255.224.0
  ONT gateway              : 10.141.64.1
  ONT primary DNS          : 10.254.0.14
  ONT slave DNS            : 10.254.0.13
  ONT MAC                  : 4857-0291-F2A2
  ONT manage VLAN          : -
  ONT manage priority      : -
  Dscp mapping table index : -
  --------------------------------------------------------------------
```

**Политики маршрутизации**  
**(config-if-gpon-0/13)#**`display ont routing-table policy-route 11 2`  
```cfg
 -----------------------------------------------------------------------------
 Policy route type  : SourcePhyPort
 Physical port name : -
 Vender class ID    : -
 Ether type         : -
 Wan name           : 1_TR069_R_VID_40
 -----------------------------------------------------------------------------
 Policy route type  : SourcePhyPort
 Physical port name : -
 Vender class ID    : -
 Ether type         : -
 Wan name           : 2_VOIP_R_VID_50
 -----------------------------------------------------------------------------
 Policy route type  : SourcePhyPort
 Physical port name : LAN4
 Vender class ID    : -
 Ether type         : -
 Wan name           : 3_IPTV_B_VID_20
 -----------------------------------------------------------------------------
 Policy route type  : SourcePhyPort
 Physical port name : SSID2
 Vender class ID    : -
 Ether type         : -
 Wan name           : 5_INTERNET_B_VID_30
 -----------------------------------------------------------------------------
 Policy route type  : SourcePhyPort
 Physical port name : LAN1,LAN2,LAN3,SSID1
 Vender class ID    : -
 Ether type         : -
 Wan name           : 4_INTERNET_R_VID_10
 -----------------------------------------------------------------------------
 Total: 5
```

#### Список MAC
**(config)#**`display mac-address port 0/5/4 ont 9`  
```cfg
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

**Для ADSL**  
**(config)#**`display mac-address adsl 0/5/4` либо `display mac-address port 0/5/4`   

**Просмотр IP-адреса, закрепленного за MAC-адресом модема или приставки**  
`#display arp dynamic | include 0 /0 /0`  
или   
`display arp dynamic | include 0000.0000.0000`  

**Ограничение маков на ADSL (Кол-во доступных МАСов)**  
**(config)#**`mac-address max-mac-count adsl 0/0/0 vpi 0 vci 0 0`  

#### WLAN
> Статус wlan и каналы практически никогда не отображаются, работает только на старых оригинальных прошивках HUAWEI

**(config-if-gpon-0/13)#**`display ont wlan-info 11 2` - статус WLAN
```cfg
  ------------------------------------------------------------------------------
  F/S/P                    : 0/13/11
  ONT ID                   : 2
  The total number of SSID : 2
  ------------------------------------------------------------------------------
  SSID Index               : 1
  SSID                     : test123
  Wireless Standard        : IEEE 802.11b/g/n
  Administrative state     : enable
  Operational state        : up
  Maximum associate number : 32
  Current associate number : 0
  ------------------------------------------------------------------------------
  SSID Index               : 2
  SSID                     : byfly WIFI
  Wireless Standard        : IEEE 802.11b/g/n
  Administrative state     : enable
  Operational state        : up
  Maximum associate number : 8
  Current associate number : 0
  ------------------------------------------------------------------------------
```
Maximum associate number : 32 - Максимальное кол-во устройств  
Current associate number : 0 - текущее кол-во подключенных устройств  
  
**(config-if-gpon-0/13)#**`display ont wlan-status 11 2` - состояние каналов и кол-во подключенных точек

```cfg
 Command is being executed. Please wait
  -----------------------------------------------------------------------------
  Channel Information:
  -----------------------------------------------------------------------------
  Channel Num                     : 1
  AP ID                           : ONU
  AP Number                       : 0
  Interference degree             : 4
  -----------------------------------------------------------------------------
  Channel Num                     : 2
  AP ID                           : ONU
  AP Number                       : 3
  Interference degree             : 7
  -----------------------------------------------------------------------------
  Channel Num                     : 13
  AP ID                           : ONU
  AP Number                       : 3
  Interference degree             : 3
  -----------------------------------------------------------------------------
  Statistics of SSID:
  -----------------------------------------------------------------------------
```

#### Пинг, трассировка, ARP

**Пинг с OLT**  
`ping 10.165.107.163`  

> ping [ ip ] [ -a source-ip-address | -c count | -d | { -f | ignore-mtu } | -h ttl-value | -nexthop nexthop-ip-address | -i interface-type interface-number | -m time | -n | -name | -p pattern | -q | -r | { -s packetsize | -range [ min min-size | max max-size | step step-size ] * } | -system-time | -t timeout | -tos tos-value | -v | -vpn-instance vpn-instance-name ] * host [ ip-forwarding ]

Пинг с указанием количества запросов (например 10)     
```cfg
ping -c 10 10.164.197.139
  PING 10.164.197.139: 56  data bytes, press CTRL_C to break
    Reply from 10.164.197.139: bytes=56 Sequence=1 ttl=63 time=33 ms
    Reply from 10.164.197.139: bytes=56 Sequence=2 ttl=63 time=3 ms
    Reply from 10.164.197.139: bytes=56 Sequence=3 ttl=63 time=4 ms
    Reply from 10.164.197.139: bytes=56 Sequence=4 ttl=63 time=4 ms
    Reply from 10.164.197.139: bytes=56 Sequence=5 ttl=63 time=4 ms
    Reply from 10.164.197.139: bytes=56 Sequence=6 ttl=63 time=4 ms
    Reply from 10.164.197.139: bytes=56 Sequence=7 ttl=63 time=3 ms
    Reply from 10.164.197.139: bytes=56 Sequence=8 ttl=63 time=4 ms
    Reply from 10.164.197.139: bytes=56 Sequence=9 ttl=63 time=3 ms
    Reply from 10.164.197.139: bytes=56 Sequence=10 ttl=63 time=4 ms

  --- 10.164.197.139 ping statistics ---
    10 packet(s) transmitted
    10 packet(s) received
    0.00% packet loss
    round-trip min/avg/max = 3/6/33 ms
```

**ARP с OLT**  
`display arp 10.165.107.163` или `display arp all`   

**Просмотр IP-адреса, закрепленного за MAC-адресом модема или приставки**  
`#display arp dynamic | include 0 /0 /0`  
или   
`display arp dynamic | include 0000.0000.0000`  

```cfg
IP Address      MAC Address    VLAN ID F /S /P  ONT Type    VPN-Instance
10.203.103.169  d880-3971-1111 3956    0 /3 /15 18  Dynamic
10.203.103.199  d880-39c7-2222 3956    0 /4 /0  24  Dynamic
10.203.96.1     a08c-f88a-3333 3956    0 /17/0  -   Dynamic
```

**Трассировка с OLT**  
`tracert -q 5 10.10.0.10`  
`tracert ipv6 -q 5 2001:db8:100::3` - для ipv6  

> [tracert](https://support.huawei.com/enterprise/en/doc/EDOC1100117312) [ -a source-ip-address | -f first-TTL | -m max-TTL | -p port | -q nqueries | -w timeout ] * host  

**Пинг с модема**  
**(config-if-gpon-0/1)#**`ont remote-ping 0 4 ip-address 10.10.8.8`  
```cfg
  -----------------------------------------
  ONT remote-ping information
  -----------------------------------------
  F/S/P                : 0/ 4/5
  ONT-ID               : 16
  ONT IP Index         : 0
  IP address of ping   : 192.168.100.200
  Transmit packets     : 4
  Receive packets      : 4
  Lost packets         : 0
  Lost packets ratio(%): 0
  Min delay(ms)        : 72
  Max delay(ms)        : 280
  Average delay(ms)    : 157
  Error Code           : -
  -----------------------------------------
```

## Поиск и регистрация

### Проблемы с регистрацией

Наиболее распространенная проблема На PON-ветке возникла растяжка оптического волокна, из-за чего получили критическое проседания оптических уровней, меньшее значение -30 dBm, хотя чувствительность напрямую зависит от производителя ONU, его оптического модуля. Также показателем проблем регистрации ONU может быть недоступность определенных команд из стороны OLT.

> OLT не обнаруживает ONU или ONU не может зарегистрироваться, когда мощность rX ONU слишком высока или слишком слаба. Убедитесь, что мощность rX ONU находится в нужном диапазоне (-8~ -27 дБм)

Из типичных проблем взаимодействия OLT <-> ONU может быть вариант, когда ONU без всяких на то причин зависает в процессе регистрации (когда проверено что линия в порядке и SFP-модуль работает корректно). Отсортируем в порядке убывания наиболее вспомогательные действия для решения этой проблемы:
- Перезагрузка удаленно
- Физическая перезагрузка ONU, если первый пункт не сработал.
- Удаление ONU с OLT и принудительная перерегистрация ONU.

### Поиск ONT по SN либо MAC
`display ont info by-sn 48575А4AAAAAAAAA` - поиск по SN
```cfg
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
```cfg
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
   Ont autofind time   : 2024-03-26 15:35:08+03:00
   ----------------------------------------------------------------------------
   Number              : 3
   F/S/P               : 0/1/11
   Ont SN              : 48575443FF92BBBB (HWTC-FF927822)
   Password            : 0x00000000000000000000
   Loid                :
   Checkcode           :
   VendorID            : HWTC
   Ont Version         : 323.A
   Ont SoftwareVersion : V3R013C10S118
   Ont EquipmentID     : 245A
   Ont Customized Info : -
   Ont autofind time   : 2024-07-07 15:01:30+03:00
   ----------------------------------------------------------------------------
   Number              : 11
   F/S/P               : 0/12/0
   Ont SN              : 48575443CC4GGGG (HWTC-CC471783)
   Password            : 0x00000000000000000000
   Loid                :
   Checkcode           :
   VendorID            : HWTC
   Ont Version         : 6B4.E
   Ont SoftwareVersion : V3R016C10S150
   Ont EquipmentID     : HG8245H-256M
   Ont Customized Info : BELTELECOM
   Ont autofind time   : 2024-12-24 12:54:49+03:00
   ----------------------------------------------------------------------------
```
> Если стучится без указания прошивки например VendorID: 0x00000000 или undefinded проблема с ONT, попробовать сресетить  

`display current-configuration | include 48575А4380F4AAAA` - посмотреть где сидит SN    

`display location 4cf9-5dd3-1aaa` - найти модем по маку (мак в формате xxxx-xxxx-xxxx)  
`(config)#display mac address all | include 60f1-8a49-aaaa` - поиск по определенному маку  
```cfg
  -----------------------------------------------------------------------
   SRV-P BUNDLE TYPE MAC            MAC TYPE F /S /P   VPI  VCI   VLAN ID
   INDEX INDEX
  -----------------------------------------------------------------------
   13048     -  gpon 60f1-8a49-aaaa dynamic  0 /1 /7   2    70       2621
  -----------------------------------------------------------------------
```

Проверить нет ли ONU с ошибочной конфигурацией
```
diagnose
display ont failed-configuration 0/1/7 all
quit
```

Проверить профиль с которым зарегистрировали ONT. (Строчка Service profile name)  
```cfg
(config)interface gpon 0/1
(config-if-gpon-0/11)#display ont info 7 7
```
Например:  
```
Service profile ID   : 1025
Service profile name : TS-4224
```

### Регистрация ONT

При подключении нового абонентского устройства оно будет отображаться в не активированном состоянии. Необходимо добавить ONT и назначить необходимые сервисы:  

```cfg
(config)#interface gpon 0/0
(config-if-gpon-0/0)#ont delete 2 3
(config-if-gpon-0/0)#ont add 2 3 sn-auth 4857544AAAAAAA omci ont-lineprofile-id 2001 ont-srvprofile-id 1001 desc "ONT_NO_DESCRIPTION"
```

> цифра 3 означает ID ONT и указывается следующей по очередности после добавленных в конфиге ONT, список занятых ID можно увидеть набрав команду отображающую конфигурации display current-configuration (для каждого gpon порта свои ID ONT).

После добавления ONT необходимо настроить служебный порт, что бы трафик пошел сквозь onu в Интернет.  
Можно посмотреть по конфигу соседней ONT например `display current-configuration ont 0/5/13 10`  
и оттуда копируем сервис-порт нужного VLAN, например:   

```
service-port 9518 vlan 3334 gpon 0/5/13 ont 10 gemport 1 multi-service
user-vlan 10 tag-transform translate inbound traffic-table index 201 outbound
traffic-table index 201) 
```

копируем полностью строчку для нужного нам **VLAN 3334**, удаляем номер сервис-порта, и изменяем номер **ont 10** на номер **ont 14** текущего абонента
```cfg
(config)#service-port vlan 3334 gpon 0/5/13 ont 14 gemport 1 multi-service
user-vlan 10 tag-transform translate inbound traffic-table index 201 outbound
traffic-table index 201  
```

**Разрегистрация ONT**  
```cfg
(config)#interface gpon 0/1
(config-if-gpon-0/12)#ont delete 3 4
```

**Смена ONT без перерегистрации (Короткая)**
```cfg
(config)#interface gpon <frame>/<slot>
ont modify <port> <ont-id> sn "new-sn"
```

> на olt huawei можно поменять зарегистрированный sn без полной перерегистрации (все настроенные услуги service-port останутся)

## Управление ONT  

### Статус Ethernet портов

**(config-if-gpon-0/9)#**`display ont port state 1 13 eth-port all` - информация по портам, какие задействованы.
```cfg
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
> display ont port state 1 13 pots-port all - проверить порты FXS

**Ограничение скорости на порту**  
```cfg
(config-if-gpon-0/15)#ont port attribute 10 2 eth 1 speed 100 duplex full           - включение
(config-if-gpon-0/15)#ont port attribute 10 2 eth 1 speed auto-neg duplex auto-neg  - отключение
```

Пример проблемы с подключением:  
- 10 full может быть устройство в режиме ожидания (выключено) либо проблема с физикой подключения 
- 10 half проблема с физикой подключения (полудуплекс - передача идет по одному каналу на разных частотах в обоих направлениях)  

> По умолчанию используется режим авто-согласования (auto-negotiation)

```cfg
  --------------------------------------------------------------------------
  ONT-ID   ONT      ONT       Speed(Mbps)   Duplex   LinkState  RingStatus
           port-ID  Port-type
  --------------------------------------------------------------------------
      26         1         GE 10            full     up         -
      26         2         GE 10            half     up         -
      26         3         GE -             -        down       -
      26         4         GE -             -        down       -
  --------------------------------------------------------------------------
```

> Если отображается пустая таблица на 8 портов на обычном 4-х портовом модеме значит нет связи с ONT  

### Атрибуты ethernet порта
**(config-if-gpon-0/2)#**`display ont port attribute 10 18 eth 3` Посмотреть статус порта
```cfg
  ----------------------------------------------------------------------------
  ONT ONT     ONT       Auto-neg Speed  Duplex Port   Flow    Native Priority
      port    port-type          (Mbps)        switch control VLAN
  ----------------------------------------------------------------------------
  17  3       ETH       enable   auto   auto   on     off     1      0
  ----------------------------------------------------------------------------
```

**Отключение ethernet порта**  
**(config-if-gpon-0/2)#**`ont port attribute 10 18 eth 3 operational-state off` (on включить)

### Перезагрузка и сброс ONT  

Ресет (Полный сброс)  
`(config-if-gpon-0/13)#ont factory-setting-restore 2 1`  

Перезагрузка ONT  
`(config-if-gpon-0/13)#ont reset 2 1`

> Если нету маков TR-069, то удаленный сброс и перезагрузка работать не будут.  

### Активировать ONT на порту (активировать порт)
```cfg
(config-interface-gpon-0/0)#ont activate 1 2 - Активировать  
(config-interface-gpon-0/0)#ont deactivate 1 2 - Деактивировать  
```

### Ограничение скорости на порту  
```cfg
(config-if-gpon-0/15)#ont port attribute 10 2 eth 1 speed 100 duplex full           - включение
(config-if-gpon-0/15)#ont port attribute 10 2 eth 1 speed auto-neg duplex auto-neg  - отключение
```

### Прошивка

**(config)#**`display ont version 11 1` - проверить прошивку
```cfg
  --------------------------------------------------------------------------
  F/S/P                    : 0/16/11
  ONT-ID                   : 1
  Vendor-ID                : HWTC
  ONT Version              : RTL960xh
  Product-ID               : 0
  Equipment-ID             : MA670V3-H
  Main Software Version    : V06.00.05
  Standby Software Version : V06.00.01
  OntProductDescription    :
  Support XML Version      :
  Ont MAC                  : -
  Ont Equipment SN         : -
  --------------------------------------------------------------------------
```

Для MA670V3-U: (Для блока Huawei отображается как Photonspeak при опросе прошивке по TR)   
```cfg
  Vendor-ID                : HWTC
  ONT Version              : RTL960xu
  Product-ID               : 0
  Equipment-ID             : MA670V3-U
  Main Software Version    : V06.00.05
```

Для TS-4224:  
```cfg
  Vendor-ID                : HWTC
  ONT Version              : TS-4224
  Product-ID               : 0
  Equipment-ID             : TS-4224
  Main Software Version    : V4.0.0-241126
```

Для AT-4 ПЮРК ZXG412D:  
```
  Vendor-ID                : HWTC
  ONT Version              : Ver.A
  Product-ID               : 0
  Equipment-ID             : ZXG412D
  Main Software Version    : V3.4.102
  Standby Software Version : V3.4.102
```

`display ont load state 0/1/7 26` - проверить статус заливки конфига, если цифр нет конфиг залит  
```cfg
 -----------------------------------------------------------------------------
  F/S/P         : 0/1/7
  ONT ID        : 26
  Load state    : -
  Load progress : -
  Description   : Initial state
 -----------------------------------------------------------------------------
  Fragment num           : -
  Current fragment index : -
 -----------------------------------------------------------------------------
```

## Конфигурация сервисов  

### Конфигурация ONU
При ручном добавлении ONU к OLT необходимо привязать профиль ONU. Профиль ONU определяет тип и количество портов ONU, а также некоторые атрибуты GPON.
Заполните правильные значения, которые поддерживает ONU. Если вы не знаете, сколько tcont и gemport поддерживает ONU, вы можете использовать значения по умолчанию. Их достаточно для всех служб.

**(config)#**`display current-configuration ont 0/2/14 0` - конфигурация ONT  
Общая часть для всех конфигураций, содержит информацию для регистрации (Меняется серийный, слот и порт ONT) 
```cfg
[gpon]
  <gpon-0/2>
 interface gpon 0/2
 ont add 14 0 sn-auth "4450445XXXXXXXXX" omci ont-lineprofile-id 2001 ont-srvprofile-id 1001 desc "ONT_NO_DESCRIPTION"
```

> не забывать разделять секции знаком # и return в конце конфига

```
#
[bbs-config]
  <bbs-config>
  >>> Your config here <<<
#
return
```

Расширенные возможности фильтрации вывода:
- `display current-configuration | include vlan 123` - Найти по конкретному  
- `display current-configuration | exclude 123` - Найти все вхождения кроме указанного   
- `display current-configuration | begin vlan 123` - Найти по первому вхождению  
- `display current-configuration | include vlan | count` - Подсчитать сколько вхождений в конфиге 
> (VLAN заменить на интересующий параметр в конфиге)  

Система позволяет использовать | **count** для отображения количества строк, | **section** для отображения вывода команды по разделам после использования режима фильтрации, | **ignore-case **для сопоставления строки символов без учета регистра и | no-more для отображения отфильтрованной выходной информации только на одном экране. | **count**, | **section**, | **ignore-case** и | **no-more** могут работать вместе со следующими режимами фильтрации.

Подробнее:  
- [displaying-the-command-output](https://support.huawei.com/enterprise/en/doc/EDOC1000041694/d8a0608f/displaying-the-command-output)  
- [display-current-configuration syntax](https://support.huawei.com/enterprise/en/doc/EDOC1100064353/32b784cf/display-current-configuration)  


### VLAN  

Справка VLAN:  
- [Базовые определения VLAN](https://github.com/ins1x/OLT/wiki/GPON-Terms#vlan)  
- [FAQ-How to create and configure VLANs on the ONTs Ethernet ports](https://support.huawei.com/enterprise/en/knowledge/EKB1001120528)

**Просмотр VLAN**

`display service-port port 0/5/13 ont 14` - список VLAN на ONT (Проверка влана на порту)
```cfg
  -----------------------------------------------------------------------------
   INDEX VLAN VLAN     PORT F/ S/ P VPI  VCI   FLOW  FLOW       RX   TX   STATE
         ID   ATTR     TYPE                    TYPE  PARA
  -----------------------------------------------------------------------------
   11348 1237 common   gpon 0/1 /7  26   5     vlan  50         205  205  up
   11383  130 common   gpon 0/1 /7  26   4     vlan  40         204  204  up
  -----------------------------------------------------------------------------
``` 

`display service-port 11348` - статистика по конкретному индексу.
```cfg
 -------------------------------------------------------------
  Index               : 11348
  VLAN ID             : 1237
  VLAN attr           : common
  Port type           : gpon
  F/S/P               : 0/1/7
  ONT ID              : 26
  GEM port index      : 5
  Flow type           : vlan
  Flow para           : 50
  TX                  : 205
  Inbound table name  : VoIP-DOWN
  RX                  : 205
  Outbound table name : VoIP-DOWN
  Admin status        : enable
  State               : up
  Label               : -
  Priority            : -
  PVC bundle          : no
  Max MAC count       : 1023
  Tag transform       : translate
  Description         :
  Remote description  :
  Service-port bundle : -
  Cos                 : -
  Car-Group           : -
  Static MAC          :
  IP address          :
  Stat. performance   : disable
  Subscriber ID       : -
  MAC authen          : no
  -------------------------------------------------------------
```

`display mac-address vlan 1000` - проверка одинаковых MAC  
```cfg
  -----------------------------------------------------------------------
   SRV-P BUNDLE TYPE MAC            MAC TYPE F /S /P   VPI  VCI   VLAN ID
   INDEX INDEX
  -----------------------------------------------------------------------
       -     -  eth  845b-XXXX-616b dynamic  0 /17/0 A -    -        1000
       -     -  eth  c8c4-XXXX-b258 dynamic  0 /17/0 A -    -        1000
       -     -  eth  a49b-XXXX-f9ba dynamic  0 /17/0 A -    -        1000
   11407     -  gpon 585f-XXXX-9848 dynamic  0 /1 /7   28   2        1000
   17704     -  gpon 00e1-XXXX-0a9b dynamic  0 /1 /0   13   2        1000
   11035     -  gpon d071-XXXX-147d dynamic  0 /1 /2   8    2        1000
```

`undo service-port 898` - удалить услугу по индексу 

`display mac-address max-mac-count service-port 3139` - кол-во MAC по влану
```cfg
  --------------------------------------------------------------------------
   SRV-P TYPE  F /S /P  VPI  VCI   VLAN ID FLOWTYPE   FLOWPARA    LEARNABLE
   INDEX                                                          MAC NUMBER
  --------------------------------------------------------------------------
   11348 gpon  0 /1 /7  26   5        7777 vlan       50                1023
  --------------------------------------------------------------------------
```  
> (может прервать операцию если остался мультикаст, тогда необх. сперва удалить мультикаст)   

`display service-port all sort-by vlan` - Показать все индексы с сортировкой по Vlan (можно включит сортировку по port)  
```cfg
  Switch-Oriented Flow List
  -----------------------------------------------------------------------------
   INDEX VLAN VLAN     PORT F/ S/ P VPI  VCI   FLOW  FLOW       RX   TX   STATE
         ID   ATTR     TYPE                    TYPE  PARA
  -----------------------------------------------------------------------------
       2  130 common   gpon 0/5 /10 4    4     vlan  40         204  204  down
       4  130 common   gpon 0/5 /10 6    4     vlan  40         204  204  up
       8  130 common   gpon 0/5 /10 8    4     vlan  40         204  204  up
      10  130 common   gpon 0/5 /10 9    4     vlan  40         204  204  up
      12  130 common   gpon 0/5 /10 10   4     vlan  40         204  204  down
      14  130 common   gpon 0/5 /10 12   4     vlan  40         204  204  down
      20  130 common   gpon 0/5 /10 14   4     vlan  40         204  204  up
```

`#display vlan all` -  Проверка какие есть VLAN на DSLAM (ADSL/VDSL)
```cfg
  ---------------------------------------------------------
  VLAN   Type      Attribute  STND-Port NUM   SERV-Port NUM
  ---------------------------------------------------------
     1   MUX       common                 4               0
   120   smart     common                 1               0
   136   smart     common                 1             646
   308   smart     common                 1             153
   499   smart     common                 1               1
   911   smart     common                 1               0
  1000   smart     common                 1             242
```

Вариант 2  
`display current-configuration section vlan` - просмотр списка созданных vlan на dslam (ADSL/VDSL)  

**Добавление VLAN**

**Добавление VLAN на PON**   
**(config)#**`service-port 2587 inbound traffic-table index 210 outbound traffic-table index 210`  

или  

```cfg
(config)#service-port 9518 vlan 3334 gpon 0/5/13 ont 10 gemport 1 multi-service user-vlan 10 tag-transform translate inbound traffic-table index 201 outbound traffic-table index 201  
```

**Посмотреть service-port на ADSL**  
`display service-port port 0/14/5` - где 5 порт где сидит абон
```
   INDEX VLAN VLAN     PORT F/ S/ P VPI  VCI   FLOW  FLOW       RX   TX   STATE
         ID   ATTR     TYPE                    TYPE  PARA
  -----------------------------------------------------------------------------
       3 1000 common   adl  0/14/5  1    34    -     -          100  100  up
      53  130 common   adl  0/14/5  5    38    -     -          6    6    up
      72 1526 common   adl  0/14/5  0    33    -     -          100  100  up
     157 1236 common   adl  0/14/5  2    35    -     -          100  100  up
  -----------------------------------------------------------------------------
```

**Добавление VLAN на ADSL (Не включается улсуга byfly на DSL)**  
**(config)**`service-port vlan 3189 adsl 0/5/33 vpi 0 vci 33 rx-cttr 100 tx-cttr 100`  
vlan 3189 сверить по соседям или на DSLAM, для byfly vpi 0 vci 33 и rx-cttr 100 tx-cttr 100. Сверять по соседям через `display service-port`   

**Удаление VLAN на ADSL**  
**(config)#**`undo service-port vlan 0000 adsl 0/0/0`  

Если не удаляется 1000 Vlan:  
```cfg
(config)#btv
(config-btv)#igmp user delete port 0/0/0
(config)#undo service-port vlan 0000 adsl 0/0/0
```

**Добавление VLAN на VDSL**  
```cfg
(config)#service-port vlan 129 vdsl mode ptm 0/0/29 multi-service user-vlan 40 tag-transform translate inbound traffic-table index 6 outbound traffic-table index 6 
```
ИЛИ
```
(config)#service-port vlan 129 vdsl mode ptm 0/0/29 multi-service user-vlan 40 rx-cttr 6 tx-cttr 6
```

На 5600T:
```cfg  
(config)#service-port vlan 1799 vdsl mode ptm 0/0/28 multi-service user-vlan 10 tag-transform translate inbound traffic-table index 6 outbound traffic-table index 6 - на станции  
```
На 5600:  
```cfg
(config)#service-port vlan 1799 vdsl mode ptm 0/0/28 multi-service user-vlan 10 rx-cttr 6 tx-cttr 6 
- на ткш (смотреть GEM-порты, на разные вланы они разные)
```

```cfg
service-port vlan xxxx vdsl mode ptm x/x/x multi-service user-vlan xx rx-cttr x tx-cttr x
service-port vlan 1227 vdsl mode ptm 0/16/3 multi-service user-vlan 50 tag-transform translate inbound traffic-table index 6 outbound traffic-table index 6
```

``` cfg
ATC_221_62_MA5600T(config-mvlan1000)#igmp multicast-vlan member service-port 5435
service-port vlan 1503 vdsl mode ptm 0/1/11 multi-service user-vlan 10 tag-transform translate inbound traffic-table index 6 outbound traffic-table index 6
```

**Если не прописывается VLAN на порту DSL**
```
>enable
#diagnose
(diagnose)%%display free-vcl 0/0/0
(diagnose)%%display free-vpl 0/0/0 
(diagnose)%%undo free-vcl vlid 0000
```

**Настройка VLAN на всей плате**  
`(config)#multi-service-port vlan 0000 board 0 (номер платы) vpi 0 vci 0 rx-ct tr 0 tx-cttr 0`  

**Прописать VLAN на плате мультисервисом ADSL**  
`multi-service-port vlan 125 adsl 0/11 0-63 vpi 5 vci 38 rx-cttr 6 tx-cttr 6`

### Отключить сервис
`display service-port port 0/1/2 ont 3` - список сервисов

> Может потребоваться предварительно удалить сервис-порты  

`(config)#undo service-port 578` и так каждую услугу их списка (Перед удалением список сохранить!   

Если выдает ошибку, и сервис не отключается   
```cfg
Failure: The service virtual port can not be deleted, because it is used by
```
На примере индекса 578 удалить сервис порт:  
```
btv
igmp user delete service-port 578
quit
undo service-port 578
```

### IPTV (Multicast)  
Найти нужный service port (ориентироваться на VLAN ID)  
`display service-port port 0/14/13 ont 2`  
```cfg
  Switch-Oriented Flow List
  -----------------------------------------------------------------------------
   INDEX VLAN VLAN     PORT F/ S/ P VPI  VCI   FLOW  FLOW       RX   TX   STATE
         ID   ATTR     TYPE                    TYPE  PARA
  -----------------------------------------------------------------------------
    4914  150 common   gpon 0/14/13 2    4     vlan  40         204  204  up
    4915 1517 common   gpon 0/14/13 2    1     vlan  10         201  201  up
    4917 1230 common   gpon 0/14/13 2    5     vlan  50         205  205  up
   11911 1000 common   gpon 0/14/13 2    2     vlan  20         202  202  up
   17748  315 common   gpon 0/14/13 2    3     vlan  30         203  203  up
  -----------------------------------------------------------------------------
```

`display igmp user service-port 11911` - проверка мультикаста по **index** (Available programs: 3 - на 3 СТБ)  
```cfg
  User                       : 0/14/13/11911
  State                      : offline
  Authentication             : no-auth
  Quick leave                : MAC-based
  IGMP flow ID               : 11911
  Video flow ID              : 11911
  Log switch                 : enable
  Bind profiles              : -
  IGMP version               : IGMP v3
  Current version            : IGMP v3
  IGMP IPv6 version          : IGMP IPv6 v2
  Current IGMP IPv6 version  : IGMP IPv6 v2
  Available programs         : 3
  Global leave               : disable
  User max bandwidth         : no-limit
  Used bandwidth(kbps)       : -
  Used bandwidth
  to max bandwidth(%)        : -
  Total video bandwidth      : -
  Mcast video bandwidth      : -
  Reserved unicast
  bandwidth(kbps)            : 0
  Information of latest watched video
  -----------------------------------------------------------------------
  Time                       : -
  VLAN                       : -
  Group address              : -
  Source address             : -
  -----------------------------------------------------------------------
```

Если STB будет активна и будет работать, внизу будет отображать информацию о транслируемой программе  
```cfg
display igmp user service-port 63
  User                       : 0/4/8/63
  State                      : online
  Authentication             : no-auth
  Quick leave                : MAC-based
  IGMP flow ID               : 63
  Video flow ID              : 63
  Log switch                 : enable
  Bind profiles              : -
  IGMP version               : IGMP v3
  Current version            : IGMP v2
  IGMP IPv6 version          : IGMP IPv6 v2
  Current IGMP IPv6 version  : IGMP IPv6 v2
  Available programs         : 3
  Global leave               : disable
  User max bandwidth         : no-limit
  Used bandwidth(kbps)       : -
  Used bandwidth
  to max bandwidth(%)        : -
  Total video bandwidth      : -
  Mcast video bandwidth      : -
  Reserved unicast
  bandwidth(kbps)            : 0
  Information of latest watched video
  -----------------------------------------------------------------------
  Time                       : 2026-02-13 01:35:28+03:00
  VLAN                       : 1000
  Group address              : 238.0.2.161
  Source address             : -
  -----------------------------------------------------------------------
  Active program list
  ---------------------------------------------------------------------------
  Program name     VLAN  IP/MAC           State           Start time
  ---------------------------------------------------------------------------
  PROGRAM-18       1000  238.0.2.19       watching        2026-02-13
                                                          11:17:35+03:00
  ---------------------------------------------------------------------------
  Total: 1
```

> Иногда встречается залипание мультикаста когда у аб-та несколько стб. По умолчанию 3 мультикаста и когда превышается количество канал может залипнуть на стб. Можно добавить +2-3 мультикаста. (лимит 16-32 в зависимости от конфигурации OLT).

для ADSL просмотр активных мультикастов:  
`#display igmp user port 0/9/15`  

`display igmp user online all` - все активные мультикасты онлайн (сколько абонентов iptv на онлайн на данный момент)
```cfg
  Command:
          display igmp user all
  Command is being executed. Please wait...
  ------------------------------------------------------------------------------
  User port  Bind     State   Auth    Quick     IGMP    Video   Log    Available
             profiles                 leave     flow ID flow ID switch programs
  ------------------------------------------------------------------------------
  0/1/0/18284    -    offline no-auth MAC-based 18284   18284   enable  3
  0/1/1/11012    -    offline no-auth MAC-based 11012   11012   enable  3
  0/1/2/17602    -    offline no-auth MAC-based 17602   17602   enable  3
  0/1/2/11021    -    online  no-auth MAC-based 11021   11021   enable  3
  0/1/2/11035    -    offline no-auth MAC-based 11035   11035   enable  3
  0/1/2/11063    -    offline no-auth MAC-based 11063   11063   enable  3
  0/1/2/11028    -    offline no-auth MAC-based 11028   11028   enable  3
```

`display igmp user port 0/0/0` - Посмотреть количество мультикастов на DSL  
```cfg
  User                       : 0/14/1
  State                      : offline
  Authentication             : no-auth
  Quick leave                : immediate
  IGMP Interface             : 1/34
  IGMP flow Type             : -
  IGMP flow Parameter        : -
  Video Interface            : 1/34
  Video flow Type            : -
  Video flow Parameter       : -
  Log switch                 : enable
  Bind profiles              : -
  IGMP version               : IGMP V3
  Available programs         : 2
  Mode                       : snooping
  Process After Auth Fail    : discard
  Used bandwidth(kbps)       : -
  Used bandwidth
  to assigned bandwidth(%)   : -
  quick leave time(0.1s)     : 0
  Note : IGMP Interface--VPI/VCI or VLAN ID or EPON ID or ETH and GEMPORT ID.
The 'auto' means VPI/VCI autosense.
```

`display igmp uplink-port all` - показать настройки мультикаста на OLT
```cfg
  ----------------------------------------------------------------------------
   Port  | VLAN |  IGMP   | IGMP V2 router  | IGMP IPv6 | IGMP IPv6 V1 router
         |      | version | present timer(s)| version   | present timer(s)
  ----------------------------------------------------------------------------
  0/17/0    1000    V2          0                V2           0
  ----------------------------------------------------------------------------
```

`display igmp program vlan 1000` - Быстрый просмотр мультикаста для опред. ТВ-программы
```cfg
  ------------------------------------------------------------------------------
  Index| Create |      IP       |     Program      |User |VLAN |Prejoin|Priority
       | flag   |    address    |       name       |num  | ID  |       |
  ------------------------------------------------------------------------------
   0       S     238.0.2.1        PROGRAM-0         0     1000  disable    7
   1       S     238.0.2.2        PROGRAM-1         3     1000  disable    7
   2       S     238.0.2.3        PROGRAM-2         1     1000  disable    7
   3       S     238.0.2.4        PROGRAM-3         2     1000  disable    7
   4       S     238.0.2.5        PROGRAM-4         0     1000  disable    7
   5       S     238.0.2.6        PROGRAM-5         4     1000  disable    7
   6       S     238.0.2.7        PROGRAM-6         1     1000  disable    7
   7       S     238.0.2.8        PROGRAM-7         1     1000  disable    7
```

Проверить перенаправление трафика для программы multicast в режиме реального времени  
(IP брать с таблицы выше, для конкретной программы)   

`display multicast flow-statistic vlan 1000 ip 238.0.2.1`  
```cfg
  Multicast flow statistic result: 8736(kbps)
```

**Добавить Multicast**    

**Добавить мультикаст на PON**  
```cfg
(config)#btv
(config-btv)#igmp user add service-port 642 no-auth
```

**Прописать мультикаст на 4 STB**  
```cfg
(config)#btv
(config-btv)#igmp user modify service-port 642 max-program 4
```

**Добавить мультикаст на ADSL**  
```cfg
(config)#btv
(config-btv)#igmp user add port 0/0/0 adsl 1 34 no-auth
```

**Обновить мультикаст на PON**  
```cfg
(config)multicast-vlan 1000
(config-mvlan1000)#igmp multicast-vlan member service-port 1179
```
> Применять если услуга активна но несколько программ из всех работают при просмотре, либо черный экран

**Удалить Multicast**  
Предварительно перейти в настройку командой `#btv`     
`(config-btv)#igmp user delete service-port 642`  

### VoIP (POTS)

На Huawei телефония вручную с OLT не настраивается в отличие от ZTE.  
При поиске двойной регистрации обращать внимание на Original IP address, User agent, и Register time = 3600.  

```cfg
Для Huawei в поле User agent будет отображаться модель и прошивка модема например: User agent = HUAWEI-EchoLife HG8245H-256M/V3
Однако для TS-4224 и MA670: User agent = eXosip/3.6.0
```

**Найти модем который поднимает телефонию через ARP**  
```shell
ping 10.165.104.151
display arp 10.165.107.163
```

**Проверить состояние POTS(FXS) портов**
**(config-if-gpon-0/9)#**`display ont port state 1 13 pots-port all`
```cfg
  ------------------------------------------------------------------------------
   Port Physical Admin  Hook    Session    Service     Call          Service
   ID   State    State  State   Type       State       State         Codec
  ------------------------------------------------------------------------------
   1    Normal   Unlock OnHook  Idle       InService   Idle          G711U
   2    Normal   Unlock OnHook  Idle       LocalBlock  Deactivated   G711U
  ------------------------------------------------------------------------------
```

При звонке Call State меняется на Ringing когда идет дозвон, в разговоре меняется на InCall  
```cfg
 2    Normal   Unlock OnHook  TwoWay     InService   Ringing       G711A
 2    Normal   Unlock OffHook TwoWay     InService   InCall        G711U
```

Проблема с регистрацией (RegisterFail)  
```cfg
 1    Normal   Unlock OnHook  Idle       AutoBlock   RegisterFail  G711U
```
На двух-диапазонных терминалах статус не отображается и выдает при нормальной работе:  

Для TS-4224:  
```cfg
  ------------------------------------------------------------------------------
   Port Physical Admin  Hook    Session    Service     Call          Service
   ID   State    State  State   Type       State       State         Codec
  ------------------------------------------------------------------------------
   1    Normal   Unlock OnHook  Idle       -           -             Reserved
  ------------------------------------------------------------------------------
```

Для MA670-U:  
```
  ------------------------------------------------------------------------------
   Port Physical Admin  Hook    Session    Service     Call          Service
   ID   State    State  State   Type       State       State         Codec
  ------------------------------------------------------------------------------
   1    Normal   Unlock OnHook  Idle       -           -             G711A
  ------------------------------------------------------------------------------
```

**Проверить конфигурацию service-port под POTS:**  
Найти в таблице сервисов нужный индекс командой (config)#`display service-port port 0/13/9 ont 1`  
по VLAN ID и вывести по конкретному INDEX `display service-port 13673`  
```cfg
  -------------------------------------------------------------
  Index               : 13673
  VLAN ID             : 1225
  VLAN attr           : common
  Port type           : gpon
  F/S/P               : 0/13/9
  ONT ID              : 1
  GEM port index      : 5
  Flow type           : vlan
  Flow para           : 50
  TX                  : 205
  Inbound table name  : VoIP-DOWN
  RX                  : 205
  Outbound table name : VoIP-DOWN
  Admin status        : enable
  State               : up
  Label               : -
  Priority            : -
  PVC bundle          : no
  Max MAC count       : 1023
  Tag transform       : translate
  Description         :
  Remote description  :
  Service-port bundle : -
  Cos                 : -
  Car-Group           : -
  Static MAC          :
  IP address          :
  Stat. performance   : disable
  Subscriber ID       : -
  MAC authen          : no
  -------------------------------------------------------------
  Note: F--Frame, S--Slot, P--Port
        v/e--vlan/encap
        Dvlan--double vlan
        pritag--priority-tagged,
        ppp--pppoe, ip--ipoe, ip4--ipv4oe, ip6--ipv6oe
        docs--docsis, CM--cable modem
```
> Обращать внимание на поле State должно быть в статусе Up, и Tag transform режим translate.  

**Подробная статистика по статусу POTS для всего сплиттера:**  
`display ont pots state 0/14/2`
```cfg
  ------------------------------------------------------------------------------
  Port  ONT  Pots  Physical  Hook     Admin       Service
  ID    ID   ID    State     State    State       State
  ------------------------------------------------------------------------------
  2     0    1     Normal    OnHook   Unlock      Registered
  2     0    2     Normal    OnHook   Unlock      Registered
  2     1    1     Normal    OnHook   Unlock      Registered
  2     1    2     Normal    OnHook   Unlock      Initial
  2     2    1     Normal    OnHook   Unlock      Initial
  2     2    2     Normal    OnHook   Unlock      Initial
  2     3    1     Normal    OnHook   Unlock      Initial
  2     3    2     Normal    OnHook   Unlock      Initial
  2     4    1     Normal    OnHook   Unlock      Initial
  2     4    2     Normal    OnHook   Unlock      Initial
  2     5    1     Normal    OnHook   Unlock      Registered
  2     5    2     Normal    OnHook   Unlock      Registered
  2     6    1     Normal    OnHook   Unlock      RegFail-Timeout
  2     6    2     Normal    OnHook   Unlock      RegFail-Timeout
  ------------------------------------------------------------------------------
  Physical State: Normal          (14),   Fail           (0),    Invalid (0)
  Hook State    : OnHook          (14),   OffHook        (0),    Invalid (0)
  Admin State   : Unlock          (14),   Lock           (0),
                  Shutdown        (0),    Invalid        (0)
  Service State : Registered      (5),    InSession      (0),
                  RegFail-ICMP    (0),    InvFail-ICMP   (0),
                  RegFail-TCP     (0),    InvFail-TCP    (0),
                  RegFail-Auth    (0),    InvFail-Auth   (0),
                  RegFail-Timeout (2),    InvFail-Timeout(0),
                  RegFail-Server  (0),    InvFail-Server (0),
                  DisabledBySwitch(0),    Initial        (7),
                  PortNotconfigure(0),    ConfigDone     (0),
                  Invalid         (0)
  ------------------------------------------------------------------------------
```

Не подымается телефония на ADSL:  
`service-port vlan 1277 adsl 0/9/26 vpi 2 vci 35 rx-cttr 100 tx-cttr 100` - прописать VLAN  
`(config)#dhcp option82 service-port 0/14/38 vpi 2 vci 35 enable` - прописать опцию 82  

**Не работает CallerID. В настройках терминала нужно вручную включить DTMF.**  
> Включение callerID на MA670 (Photonspeak) -  VOIP/Advance/callerID mode - выставить DTMF 

### DHCP

**Отключить DHCP**  
**(config-if-gpon-0/1)#**`ont ipconfig 0 4 dhcp reset`

## Проверка состояния OLT

Показать доступные (установленные) карты в OLT:  
**(config)#**`display board 0`
```cfg
  -------------------------------------------------------------------------
  SlotID  BoardName  Status          SubType0 SubType1    Online/Offline
  -------------------------------------------------------------------------
  0       H805GPFD   Auto_find                        
  1       H806GPFD   Auto_find                        
  2       H801MCUD   Active_normal   CPCA             
  3     
  4       H801MPWC   Normal                           
  5     
  -------------------------------------------------------------------------
```

Состояние платы на OLT:  
`display board 0/0`   
```cfg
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
> Board Status должнен быть в состоянии Normal или Active_normal.  

Расшифровка обозначений для плат: https://gponsolution.com/huawei-olt-board-list-details.html   

**Проверка онлайн абонентов на плате ADSL**  
`display adsl port state 0/10`  
```cfg
  ----------------------------------------------------------------------
  Port         Status           Line_Profile   Alm_Profile   Ext_Profile
  ----------------------------------------------------------------------
     0         Activated                 408             1            --
     1         Activated                 342             1            --
     2         Activating                610             1            --
     3         Activating                674             1            --
     4         Activating               1002             1            --
     5         Activating                610             1            --
```
Расшифровка статуса:  
- [Activated](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_access/en/content/access/14_IP_address_fails_to_be_obtained_through_DHCP_dialup/trouble_511156.html) - Порт находится в активированном состоянии (DSL горит)
- Activating - Порт находится в активированном состоянии (DSL не горит)
- Deactivated - Порт находится в деактивированном состоянии

**Перезапуск платы**  
При необходимости перезагрузить плату можно командой `board reset 0/0`
> ВАЖНО! Перезапуск прерывает доступ к услуге для всех абонентов на плате!!

Посмотреть нагрузку на CPU и температуру:  
```cfg
display temperature 0/1
display cpu 0/1
```
Информация о версии и патчах:  
```cfg
display version
display patch all
display io-packetfile information
```

**Отключить всех абонентов по сплиттеру**  

Отключить интерфейс на OLT  
```cfg
(config-if-gpon-0/15)#shutdown
```
> Отключит все ONT подключенные на этот порт!  

Включить интерфейс на OLT  
```cfg
(config-if-gpon-0/15)#undo shutdown 3
```  

### Профили

Для реализации различных моделей предоставления услуг вводится понятие сервисной модели. Сервисная модель предоставления услуг определяет общие принципы построения каналов передачи через GEM-порт внутри OLT. Используются следующие типы профилей:
- **DBA Profile (Dynamic Bandwidth Allocation)** Алгоритм динамического распределения полосы пропускания **(DBA)** представляет собой механизм для быстрого перераспределения полосы пропускания на основании требований службы текущего пользователя. Позволяет задать скорость для исходящего от пользователя трафика.
- **ONT Line Profile** Позволяет задать **TCONT** контейнеры, привязать к нему **GEM порты**  и задать сопоставление **vlan** и **GEM портов**.
- **ONU Service Profile**  Предназначен для определения параметров ONT (количество и тип портов, привязка VLAN к портам ONT(Назначить **VLAN** в порты ONT можно отдельно из раздела interface GPON)

`display ont-lineprofile gpon all` - Line profile Проверка профилей созданных на OLT
```cfg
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

`display ont-srvprofile gpon all` - Service profile  
```cfg
  -----------------------------------------------------------------------------
  Profile-ID  Profile-name                                Binding times
  -----------------------------------------------------------------------------
  0           srv-profile_default_0                       1
  1001        srv-profile_1001                            4403
  1025        TS-4224                                     239
  -----------------------------------------------------------------------------
  Total: 3
```

- Index (или ID): Уникальный номер профиля (например, от 10 до 99).
- Name: Название профиля (для удобства, например, 10Mbps).
- CIR (Committed Information Rate): Гарантированная скорость (указывается в Кбит/с).
- CBS (Committed Burst Size): Размер гарантированного пакета (обычно равен (MTU times 10), в байтах).
- PIR (Peak Information Rate): Максимальная (пиковая) скорость. 
- PBS (Peak Burst Size): Максимальный размер пакетов.
> Важно: если PIR не указать, OLT автоматически установит ее равной (2 times CIR).  

[Example configuring dba](https://support.huawei.com/enterprise/en/doc/EDOC1100096325/d1df9f04/example-for-configuring-an-ap5510-w-gp-to-go-online)

`display dba-profile all` либо `display dba-profile all detail`-  DBA (Dynamic Bandwidth Allocation) Profiles   
```cfg
  ----------------------------------------------------------------------------
  Profile-ID   type   Bandwidth      Fix        Assure        Max        Bind
                     compensation    (kbps)     (kbps)        (kbps)     times
  ----------------------------------------------------------------------------
           0      3           No          0       8192         20480         1
           1      1           No       5120          0             0         6
           2      1           No       1024          0             0         1
           3      4           No          0          0         32768         0
           4      1           No    1024000          0             0         0
           5      1           No      32768          0             0         0
           6      1           No     102400          0             0         0
           7      2           No          0      32768             0         0
           8      2           No          0     102400             0         0
           9      3           No          0      32768         65536         0
         101      4           No          0          0        307200         4
         102      2           No          0       1024             0         3
         103      4           No          0          0         20480         0
         104      5           No       1024       1024          5120         5
         105      1           No       1024          0             0         4
         106      1           No       1024          0             0         3
         110      3           No          0       1024        204800         3
         401      4           No          0          0        307200         1
         402      2           No          0      12288             0         1
         405      1           No       6144          0             0         1
         406      1           No       1024          0             0         1
         407      3           No          0       1024        204800         1
         408      1           No       8192          0             0         1
         409      3           No          0       1024         10240         1
         452      3           No          0       1024       1024000         1
  ----------------------------------------------------------------------------
  Total: 3
```

`display dba-profile profile-id 101` - (101 id профиля из таблицы выше)  
```cfg
  -----------------------------------------------------------------
  Profile-name :            PPPoE-UP
  Profile-ID:               101
  type:                     4
  Bandwidth compensation:   No
  Fix-delay:                No
  Fix(kbps):                0
  Assure(kbps):             0
  Max(kbps):                307200
  Additional-bandwidth:     -
  Best-effort-priority:     0
  Best-effort-weight:       128
  bind-times:               4
  -----------------------------------------------------------------
```

`display traffic table ip from-index 0` IP Traffic Profiles  
```
  Command:
          display traffic table ip from-index 0
  ---------------------------------------------------------------------------
   TID CIR      CBS        PIR      PBS        Pri Copy-policy     Pri-Policy
       (kbps)   (bytes)    (kbps)   (bytes)
  ---------------------------------------------------------------------------
     0 1024     34768      2048     69536        6 -                  tag-pri
     1 2496     81872      4992     163744       6 -                  tag-pri
     2 512      18384      1024     36768        0 -                  tag-pri
     3 576      20432      1152     40864        2 -                  tag-pri
     4 64       4048       128      8096         4 -                  tag-pri
     5 2048     67536      4096     135072       0 -                  tag-pri
     6 off      off        off      off          0 -                  tag-pri
   201 204800   38400000   614400   57600000     2 -                  tag-pri
   202 20480    643024     51200    1284048      4 -                  tag-pri
   203 1024     657360     20480    657360       1 -                  tag-pri
   204 off      off        off      off          0 -                  tag-pri
   205 2048     34768      2048     67536        5 -                  tag-pri
   206 64       4048       256      10192        5 -                  tag-pri
   210 102400   19200000   512000   38400000     3 -                  tag-pri
   221 off      off        off      off          4 -                  tag-pri
   222 5120     165840     5120     165840       4 -                  tag-pri
   223 10240    329680     10240    329680       4 -                  tag-pri
   224 51200    1640400    51200    1640400      4 -                  tag-pri
   225 102400   3278800    102400   3278800      4 -                  tag-pri
   226 204800   6555600    204800   6555600      4 -                  tag-pri
   514 10304    333753     10304    333753       5 -                  tag-pri
   525 off      off        off      off          5 -                  tag-pri
   526 off      off        off      off          3 -                  tag-pri
   529 off      off        off      off          1 -                  tag-pri
   588 8192     264144     8192     264144       4 -                  tag-pri
  ---------------------------------------------------------------------------
  Total Num : 25
```

`display current-configuration ont 0/0/0 0` - Проверить профиль абонента
```cfg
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
```cfg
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

**ADSL профили**

В ADSL-подключениях профили «fast - быстрый» и «interleaved - чередующийся» означают различные настройки коррекции ошибок и задержки. Быстрый режим отдаёт приоритет меньшей задержке для приложений реального времени, но более подвержен ошибкам на зашумлённых линиях. Чередующийся режим добавляет задержку для повышения стабильности и уменьшения количества ошибок за счёт переупорядочивания битов данных, что делает его более удобным для общего использования в Интернете и более устойчивым к помехам на линии.  

**Создание профиля fast**  
```cfg
(config)#adsl line-profile quickadd 000 basic-para all trellis 1 bitswap 1 1 channel fast adapt at-startup snr 6 0 31 6 0 31 rate 32 0000 32 000 name XXXX
```

**Создание профиля interleaved**  
```cfg
(config)#adsl line-profile quickadd 000 basic-para all trellis 1 bitswap 1 1 channel interleaved 6 6 adapt at-startup snr 6 0 31 6 0 31 rate 32 0000 32 000 name XXXX
```

**Если на порту вытягивает не выше 3550 Мб с interleaved профилем**  
Проверяем есть ли extline профиль:  
```cfg
(config)#interface adsl 0/0
(config-if-adsl-0/4)#display port state 0
```

Удаляем с конкретного порта:  
```cfg
(config)#interface adsl 0/0
(config-if-adsl-0/4)#undo extline-config 0
```

Пример конфигурации профиля:  
```cfg
#display board 0/28 - смотрим номер профиля абонента, например 686
#display adsl line-profile 686  - смотрим, какой профиль у абона, например Unlim4096+VOIP_i
#display current-configuration | begin line-profile - все профили на дсламе, надо найти нужный тебе
#config
(config)#interface adsl 0/28
(config-if-adsl-0/28)#deactivate 17 - номер порта
(config-if-adsl-0/28)#activate 17 profile-index 319 прописать индекс нужного профиля
```

### Поиск шпиона по плате

Вывести список алармов. При выводе можно попробовать сразу включить код ошибки (0x2e324021):
```cfg
display alarm history all | include 0x2e314021
```

команда, которая локализует модем вредитель
```cfg
anti-rogueont autodetect on
```

Далее снова вывести список алармов и найти запись о вредоносном модеме.
```cfg
display alarm history all | include 0x2e314022
```
Выведет такую строчку лога:
```
ALARM 659738 FAULT WARNING 0x2e314022 EQUIPMENT 2019-12-06 09:17:56+03:00 - НАЙДЕН МОДЕМ ВРЕДИТЕЛЬ.
```

``` cfg
display alarm history all
```
пролистать до нужного аларма, в примере ALARM 659738  

```cfg
ALARM 659738 FAULT WARNING 0x2e314022 EQUIPMENT 2019-12-06 09:17:56+03:00
ALARM NAME : The ONT is rogue ONT
SRVEFF : SA
PARAMETERS : FrameID: 0, SlotID: 9, PortID: 12, ONT ID: 22
DESCRIPTION : The optical transceiver of ONT always send signal, it is a
rogue ONT
CAUSE : The optical transceiver of ONT always send signal
ADVICE : (1) Isolate the ONT
(2) Replace the ONT
--- END
``` 

ПОСЛЕ ЭТОГО ОБЯЗАТЕЛЬНО СРАЗУ ОТКЛЮЧИТЬ поиск модема!!  
```
anti-rogueont autodetect off
```

Вывести список алармов. При выводе можно попробовать сразу включить код ошибки (0x2e324021):
```cfg
A062UL67(config)#display alarm history all
ALARM 657491 FAULT MAJOR 0x2e314021 EQUIPMENT 2019-12-05 19:55:23+03:00
ALARM NAME : There are illegal incursionary rogue ONTs under the port
SRVEFF : SA
PARAMETERS : FrameID: 0, SlotID: 9, PortID: 12
DESCRIPTION : There are illegal incursionary rogue ONTs under the port, it
will interrupt service of other ONT(s)
CAUSE : There is illegal incursionary rogue ONT under the port
ADVICE : Detect rogue ont manually, and then replace it
—- END
```

`anti-rogueont autodetect on` (команда, которая локализует модем вредитель)  

Далее снова вывести список алармов (A062UL67#display alarm history all) и найти запись о вредоносном модеме.  
> ПОСЛЕ ЭТОГО ОБЯЗАТЕЛЬНО СРАЗУ ОТКЛЮЧИТЬ поиск модема anti-rogueont autodetect off.
```cfg
ALARM 659738 FAULT WARNING 0x2e314022 EQUIPMENT 2019-12-06 09:17:56+03:00 - НАЙДЕН МОДЕМ ВРЕДИТЕЛЬ.
ALARM NAME : The ONT is rogue ONT
SRVEFF : SA
PARAMETERS : FrameID: 0, SlotID: 9, PortID: 12, ONT ID: 22
DESCRIPTION : The optical transceiver of ONT always send signal, it is a
rogue ONT
CAUSE : The optical transceiver of ONT always send signal
ADVICE : (1) Isolate the ONT
(2) Replace the ONT
--- END
```

**Также можно проверить**

```cfg
A8M262-A062UL67(config-if-gpon-0/15)#display port state 0
Port Information
F/S/P 0/15/0
Port state Online
Last down cause LOS
Last up time 2021-05-08 16:15:07+03:00
Last down time 2021-05-08 16:14:59+03:00
Port energy-saving flag No
xPON MAC chipset state Normal
Signal detect Normal
Available bandwidth(Kbps) 1077968
!!! ******** Illegal rogue ONT Existent ******************!!!!!!!!!!!!!
Вот эта штука говорит про "модем-вредитель".
Раньше там было Illegal rogue ONT Existent - было все плохо
Сейчас Illegal rogue ONT Inexistent - модемы заработали
```

`display rogueont 0 3 12 all`  

### Особенности конфигурации
**Option 82** 
[Option 82](https://support.huawei.com/enterprise/en/doc/EDOC1000178170/8dbfb62b/optional-configuring-strategies-for-processing-option-82-information-on-a-dhcp-relay-agent) - это опция протокола DHCP, которая используется для информирования DHCP-сервера о том, от какого DHCP-ретранслятора и через какой его порт был получен запрос. Данная опция применяется для привязки IP-адреса к определенному порту коммутатора.
На коммутаторах SNR DHCP Option 82 может использоваться как с функционалом DHCP Snooping (ip dhcp snooping information option), так и с DHCP Relay (ip dhcp relay information option).

> Важно! Одновременно включать DHCP Snooping Information Option и DHCP Relay Information Option нельзя!

Option 82 состоит из двух suboptions:  
- Agent Circuit ID - содержит информацию о том, с какого порта пришел запрос на коммутатор;
- Agent Remote ID - идентификатор самого коммутатора.

**Проверить option 82 на OLT**
`display dhcp option82 config`
```cfg
  DHCP option82 is enabled
  Maximum length of DHCP packet is 900 bytes
  DHCP Sub-Option7 is disabled
  DHCP Sub-Option90 is disabled
  DHCP option82 transparent user-vlan: -
```

**Проверить option-82 на сервисном порту для ONT**  
`display dhcp option82 service-port 26111`  
```cfg
  -------------------------------------------------------------------------
  Service-  F /S /P   VPI   VCI   Flow        Flow           Option82
  portID                          Type        Para
  -------------------------------------------------------------------------
     26111  0 /15/9   8     5     vlan        50             Enable
  -------------------------------------------------------------------------
```
> Узнать сервисный порт командой `display service-port port 0/15/9 ont 8`

**Включить option82 на сервисном порту для ONT**  
`dhcp option82 service-port 26111 enable`  
> не поможет при ошибке привязки к порту - Операция не выполнена: не найдена option82 в TR-069!

**NTP**  
Проверить статус NTP сервера (синхронизация времени) `display ntp-service status` и `display ntp-service sessions`  

**Заводские настройки**  
Заводской IP-адрес любого Huawei SmartAX MA5608T — 10.11.104.2/24.  
Имя пользователя по умолчанию — root, пароль — admin. Для прошивки R017 и более поздних версий пароль пользователя root — admin123.  

**Расшифровка названий прошивки**  
Пример обозначения Huawei OLT MA5801 R22SPH207 C10  
- MA/EA 5800/5801 — модель оборудования
- V100 — Версия продукта
- R019/20/21/22 — номер крупного релиза
- C00/10/12 — код кастомизации
- SPC/SPH/HP — тип сборки (Основной софт/Плановый патч/Экстренный патч)

**Увеличение времени сессии**  
`idle-timeout 10` - изменить тайм-аут сессии в минутах  
`undo idle-timeout` - вернуть стандартное значение (по-умолчанию 5 минут)
