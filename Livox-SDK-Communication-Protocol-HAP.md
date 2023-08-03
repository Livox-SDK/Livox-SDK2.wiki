# Livox HAP SDK 通讯协议


| 版本记录 |          |                                          |
| ---------------- | -------- | ------------------------------------------------------------ |
| **时间** | **版本** | **描述** |
| 20220519 | v1.0 | 初始化版本 |
| 20220530 | v1.1 | 1.合并状态与参数key_value信息字段<br />2.信息推送命令支持推送雷达参数信息及状态信息 |
| 20220602 | v1.2 | 1.增加log相关命令 |
| 20220622 | v1.3 | 1.56000端口仅支持广播发现命令，广播发现命令ack新增当前雷达的控制指令字段 |
| 20220628 | v1.4 | 1. 更新工作状态描述 |
| 20220629 | v1.4.1 | 1. key value list 增加 firmware type 新键值 |
| 20220914 | v1.4.2 | 1. 增加status_code |
| 20230113 | v1.4.3 | 1. 修改0x0300命令对应数据字段信息 |
| 20230310 | v1.4.4 | 更正部分参数存储flash行为说明 |
| 20230331 | v1.4.5 | 1.修改雷达推送消息0x102支持的key值<br />2.添加窗口加热key值<br />3.添加log配置key |
| 20230803 | v1.4.6 | 1.更新雷达推送key值0x800D对应的故障码的解析页面， 固件V15.01.05.15和V15.01.05.08版本故障码解析做了区分 |

<div style="page-break-after: always;"></div>

[TOC]

<div style="page-break-after: always;"></div>

# 1 协议概述

## 1.1 数据类型

上位机和雷达之间有两种类型的数据协议，功能分别如下：

**采样数据协议：**

- 点云数据；

- IMU数据

  详见 [点云&IMU数据协议](#23-数据类型) 

**控制指令协议：**

- 配置和查询雷达的参数、雷达复位；

- 雷达状态推送、查询；

- 升级相关;

  详见 [指令详解](#4-指令详解) 
  

两种协议都被封装在UDP的数据段中，协议数据为**小端序**。

## 1.2 雷达工作状态

![](./images/hap_state_machine.png)

状态切换逻辑说明：

1. 正在自检 状态耗时5s，正在启动 状态耗时最长10s；
2. 虚线状态（自检状态、电机启动、电机停止、错误状态）为用户不可主动切换的目标状态；
3. 虚线箭头为雷达根据外界控制条件、外部环境、内部实际工况自动实现的逻辑；
4. 任意状态下(非错误状态)，检测到错误则自动切换至错误状态；
5. 任意状态下接收到用户请求进入休眠状态，满足休眠条件则进入休眠状态；
6. 用户请求升级后，雷达自动跳转到升级状态(图中未显示);
7. 雷达状态具体定义如下：

| 状态         | 值        | 描述                                                         |
| ------------ | --------- | ------------------------------------------------------------ |
| 采样状态     | 0x01      | 雷达在此状态下发送点云&IMU数据                               |
| 待机状态     | 0x02      | 雷达处于空闲状态，等待用户操作                               |
| 休眠状态<br> | 0x03<br/> | HAP(TX)版本不支持该状态，仅HAP(T1)版本支持；<br>用户请求雷达进入休眠状态后，雷达检测网络对端是否进入休眠模式(即没有消息发送到雷达端), 若检测到对端进入休眠模式, 雷达切断内部主控电源， 进入休眠状态.<br>主控电源，进入休眠状态 (仅保持雷达以太网PHY处于工作状态，以检测以太网唤醒信号) |
| 错误状态     | 0x04      | 雷达识别到错误，自动切换至本状态                             |
| 自检状态     | 0x05      | 上电时雷达自动进入该模式进行上电自检，若有异常则自动切换<br>到 **错误状态**, 反之切换到 **待机状态** |
| 电机启动     | 0x06      | 雷达处于 **待机状态** 时，若用户请求 **采样状态**，则雷达先进入<br>本状态启动电机电机转速稳定后，雷达自动切换到 **采样状态** |
| 电机停止     | 0x07      | 雷达处于 **采样状态** 时，若用户请求 **待机状态**，则雷达先进入本状态，<br>电机停止运转后，雷达自动切换到 **待机状态** |
| 升级状态     | 0x08      | 用户请求升级后，雷达状态自动切换到本状态                     |





## 1.3 端口说明

按照数据类型分类，对应的源端口和目的端口说明：

| 数据类型                 | 方向             | lidar | host  | 传输类型         | 协议 |
| -------- | ------------------ | -------- | ---------- | --------- | --------- |
| 设备类型查询             | lidar <---->host | 56000 | any   | broadcast        | UDP  |
| 雷达信息<br>控制相关<br> | lidar<--->host | 56000 | any | unicast | UDP |
| 点云数据 | lidar --->host | 57000    | 57000(可配置)      | unicast(default) | UDP |
| IMU数据 | lidar --->host | 58000 | 58000(可配置) | unicast(default) | UDP |
| Log | lidar<---> host | 59000    | 59000      | unicast | UDP   |

**注:**
1. 56000作为livox雷达固定监听端口，主要用于上位机通过广播查询设备, 仅支持设备类型查询命令（cmd_id:0x0000），上位机通过此端口获取雷达具体设备类型。此命令响应通过广播回复，以便于上位机与雷达IP不在同一网段时，上位机仍可识别到雷达。

### 雷达推送目的端口自动选择策略
2. 雷达信息和控制相关的端口在没有命令配置这些端口的情况下雷达默认采用跟随策略，上位机通过单播/广播发送过来的设备类型查询和雷达信息和控制相关的命令，雷达会把上位机发送命令的源IP地址和源端口作为后续命令发送的目的IP地址和目的端口。

# 2 点云&IMU数据协议

## 2.1 协议格式

![](./images/HAP_dot_data.png)

雷达输出点云数据格式：

| 字段          | 偏移(byte) | 长度 | 描述                                                         |
| ------------- | ---------- | ---- | ------------------------------------------------------------ |
| version       | 0          | 1    | 包协议版本：当前为0                                          |
| length        | 1          | 2    | 从version开始的整个UDP数据段长度                             |
| time_interval | 3          | 2    | 帧内点云采样时间(单位0.1us)<br>这帧点云数据中最后一个点减去第一个点时间<br>**注**: imu数据该位保留为0 |
| dot_num       | 5          | 2    | 当前UDP包data字段包含点数目：<br>    点云数据为96，IMU数据为1 |
| udp_cnt       | 7          | 2    | 点云UDP包计数，每个UDP包依次加1，点云帧起始包清0             |
| frame_cnt     | 9          | 1    | **注**: HAP该字段为0 |
| data_type     | 10         | 1    | 数据类型，详见 [2.3](#23-数据类型)                          |
| time_type     | 11         | 1    | 时间戳类型，详见[2.2](#22-时间戳)                           |
| pack_info     | 12         | 1    | bit0-1: 功能安全safety_info<br/>  0x0：整包可信<br/>  0x1：整包不可信;<br/>  0x2：非0点可信 <br/>bit2-3: tag_type, HAP 固定为0<br>bit4-7: rsvd |
| resv          | 13         | 11   | 保留                                                         |
| crc32         | 24         | 4    | timestamp+data段校验码，使用CRC-32算法(详见-[CRC算法说明](#6-附录) ) |
| timestamp     | 28         | 8    | 点云时间戳，详见[2.2](#22-时间戳)                           |
| data          | 36         | --   | 数据信息，详见  [2.3](#23-数据类型)                         |

**注**: 

  HAP T1版本不支持IMU功能，HAP Tx版本支持IMU功能。



## 2.2 时间戳

雷达系统支持gPTP网络协议同步，详见：[gPTP时间同步](https://livox-wiki-cn.readthedocs.io/zh_CN/latest/tutorials/new_product/common/time_sync.html#gptp);

每个数据包中的时间戳代表第一个点云的时间，每个数据包中有n个点云，这n个点云的时间是等间隔的，总间隔时间为 `time_interval` 的值。

时间戳类型：

| 时间戳类型 | 同步源类型                         | 数据格式 | 说明         |
| ---------- | ---------------------------------- | -------- | ------------ |
| 0          | 无同步源，时间戳为雷达开机时间     | uint64_t | Unit单位: ns |
| 1          | gPTP同步，时间戳为master时钟源时间 | uint64_t | Unit单位: ns |

## 2.3 数据类型

| 数据类型          | 值   | 回波模式           | 坐标格式                    | N    | 数据频率 |
| ----------------- | ---- | ------------------ | --------------------------- | ---- | -------- |
| IMU Data          | 0    |                    |                             | 1    | 200kHz   |
| Point Cloud Data1 | 1    | Single Return Mode | Cartesian Coordinate(32bit) | 96   | 452kHz   |
| Point Cloud Data2 | 2    | Single Return Mode | Cartesian Coordinate(16bit) | 96   | 452kHz   |

IMU Data (单点数据24bytes)：

| 字段   | 偏移(byte) | 数据类型 | 描述        |
| ------ | ---------- | -------- | ----------- |
| gyro_x | 0          | float    | Unit: rad/s |
| gyro_y | 4          | float    | Unit: rad/s |
| gyro_z | 8          | float    | Unit: rad/s |
| acc_x  | 12         | float    | Unit: g     |
| acc_y  | 16         | float    | Unit: g     |
| acc_z  | 20         | float    | Unit: g     |

Point Cloud Data1(单点数据14bytes)：

| 字段            | 偏移(byte) | 数据类型 | 描述                      |
| --------------- | ---------- | -------- | ------------------------- |
| x               | 0          | int32_t  | X 轴，unit: mm            |
| y               | 4          | int32_t  | Y 轴，unit: mm            |
| z               | 8          | int32_t  | Z 轴，unit: mm            |
| Reflectivity    | 12         | uint8_t  | Reflectivity              |
| Tag Information | 13         | uint8_t  | 详见 [2.4](#24-标签信息) |

Point Cloud Data2(单点数据8bytes)：

| 字段            | 偏移(byte) | 数据类型 | 描述                      |
| --------------- | ---------- | -------- | ------------------------- |
| x               | 0          | int16_t  | X 轴，unit 10mm           |
| y               | 2          | int16_t  | Y 轴，unit: 10mm          |
| z               | 4          | int16_t  | Z 轴，unit: 10mm          |
| Reflectivity    | 6          | uint8_t  | Reflectivity              |
| Tag Information | 7          | uint8_t  | 详见 [2.4](#24-标签信息) |

**注:**

1. 每个点云包里面包含有"dot_num"数量的单点采样点云数据.
2. HAP雷达开机默认的 **Point Cloud Data** 类型是 Point Cloud Data1.

## 2.4 标签信息

| tag_type | 描述                                                         |
| -------- | ------------------------------------------------------------ |
| 0        | bit [6-7]: 保留位 <br/>bit [4-5]:基于其他类别的点属性:（不同产品类别存在差异）<br/>    00:  置信度优（正常点）<br/>    01:  置信度中<br/>    10:  置信度差<br/>    11:  置信度最差<br/>bit [2-3]: 基于能量强度的点属性:<br/>    00:  置信度优（正常点）<br/>    01:  置信度中<br/>    10:  置信度差<br/>    11:  置信度最差<br/>bit [0-1]: 基于空间位置的点属性:<br/>    00:  置信度优（正常点）<br/>    01:  置信度中<br/>    10:  置信度差<br/>    11:  置信度最差 |

# 3 控制协议

## 3.1 协议格式

![](./images/command_protocol.png)

| 字段        | 偏移(byte) | 长度 | 描述                                                         |
| ----------- | ---------- | ---- | ------------------------------------------------------------ |
| sof         | 0          | 1    | 起始字节，固定为 0xAA                                        |
| version     | 1          | 1    | 协议版本，当前为0                                            |
| length      | 2          | 2    | 数据帧长度<br />表示从sof开始到整个data段结束的所有字节数，最大值: 1400 |
| seq_num     | 4          | 4    | 每条新的REQ请求消息此字段递增1；<br />ACK回复消息此字段与REQ相同，可用于消息匹配； |
| cmd_id      | 8          | 2    | 不同类型的消息通过此字段进行区分，详见[指令ID](#32-指令ID)  |
| cmd_type    | 10         | 1    | 消息类型: <br/>0x00: REQ，主动发送的请求消息;<br/>0x01: ACK，对REQ请求的回复消息; |
| sender_type | 11         | 1    | 消息发送设备类型：<br>  0：上位机发送消息<br>  1:   雷达发送消息 |
| resv        | 12         | 6    | 保留                                                         |
| crc16       | 18         | 2    | 包头校验码，校验内容为从`sof`开始到`crc_16(不包括)`的共18字节数据,  使用CRC-16/CCITT-FALSE算法(see [CRC Algorithm](#6-附录) ) |
| crc32       | 20         | 4    | crc32校验码，data字段校验码,  使用CRC-32算法(see [CRC Algorithm](#6-附录) )<br/> |
| data        | 24         | n    | [指令详解](#4-指令详解)                                      |

## 3.2 指令ID

| CMD类型      | cmd_id | 功能             |
| ------------ | ------ | ---------------- |
| 设备类型查询 | 0x0000 | 广播发现         |
|              |        |                  |
| 雷达信息     | 0x0100 | 参数信息配置     |
|              | 0x0101 | 雷达信息查询     |
|              | 0x0102 | 雷达信息推送     |
|              |        |                  |
| 控制相关     | 0x0200 | 请求设备重启     |
|              |        |                  |
| log相关      | 0x0300 | log文件推送      |
|              | 0x0301 | 实时log开关      |
|              |        |                  |
| 通用升级     | 0x0400 | 请求开始升级     |
|              | 0x0401 | 固件数据传输     |
|              | 0x0402 | 固件传输结束     |
|              | 0x0403 | 获取固件升级状态 |
|              |        |                  |



# 4 指令详解

## 4.1 设备类型查询

### 0x0000 广播发现

Request

| CMD  | 名称 | 偏移(byte) | 数据类型 | 描述 |
| ---- | ---- | ---------- | -------- | ---- |
| data | NULL |            |          |      |

ACK

| ACK  | 名称          | 偏移(byte) | 数据类型    | 描述                                                         |
| ---- | ------------- | ---------- | ----------- | ------------------------------------------------------------ |
| data | ret_code      | 0          | uint8_t     | reture code:<br>(see [返回码说明](#6-附录) )                 |
|      | dev_type      | 1          | uint8_t     | lidar type                                                   |
|      | serial_number | 2          | uint8_t[16] | lidar SN                                                     |
|      | lidar_ip      | 18         | uint8_t[4]  | lidar IP address<br/> sample: AA.BB.CC.DD<br/> user_ip[0] = AA<br/> user_ip[1] = BB<br/> user_ip[2] = CC<br/> user_ip[3] = DD |
|      | cmd_port      | 22         | uint16_t    | 雷达控制命令发送端口<br>HAP 默认 56000(不支持修改)        |

## 4.2 雷达信息

### 0x0100 参数信息配置

Request

| CMD  | 名称           | 偏移(byte) | 数据类型          | 描述              |
| ---- | -------------- | ---------- | ----------------- | ----------------- |
| data | key_num        | 0          | uint16_t          | 要配置的key的数量 |
|      | rsvd           | 2          | uint16_t          |                   |
|      | key_value_list | 4          | key_value_list[N] | [key value list格式定义](#KEY-VALUE定义)               |

ACK

| ACK  | 名称      | 偏移(byte) | 数据类型 | 描述                                                         |
| ---- | --------- | ---------- | -------- | ------------------------------------------------------------ |
| data | ret_code  | 0          | uint8_t  | return code: <br>(see [返回码说明](#6-附录)  )               |
|      | error_key | 1          | uint16_t | 配置出错的第一个雷达key编号值 |

### 0x0101 雷达信息查询

Request

| CMD  | 名称     | 偏移(byte) | 数据类型 | 描述              |
| ---- | -------- | ---------- | -------- | ----------------- |
| data | key_num  | 0          | uint16_t | 要查询的key的数量 |
|      | rsvd     | 2          | uint16_t |                   |
|      | key_list | 4          | --       |                   |

The key type in the `key_list`：

| 名称  | 偏移(byte) | 数据类型   |描述         |
| ---- | -----------| ---------- | ---------- |
| key  | 0          | uint16_t   | key编号值 |

ACK

| ACK  | 名称           | 偏移(byte) | 数据类型 | 描述                                           |
| ---- | -------------- | ---------- | -------- | ---------------------------------------------- |
| data | ret_code       | 0          | uint8_t  | return code:<br/>(see [返回码说明](#6-附录)  ) |
|      | key_num        | 1          | uint16_t | key的数量                                      |
|      | key_value_list | 3          | --       |  [key value list格式定义](#KEY-VALUE定义)     |





### 0x0102 雷达信息推送

雷达主动推送

| CMD  | 名称           | 偏移(byte) | 数据类型 | 描述 |
| ---- | -------------- | ---------- | -------- | ---- |
| data | key_num        | 0          | uint16_t |      |
|      | rsvd           | 2          | uint16_t |      |
|      | key_value_list | 4          | --       |      |

HAP 每1s推送如下信息：

- 0x8006

- 0x800D

- 0x800F


### KEY-VALUE定义

the format of the `key_value_list` ：

| DATA   | 名称 | 偏移(byte) | 数据类型    |
| ------ | ---- | ---------- | ----------- |
| key    | 0    | uint16_t   | key编号值  |
| length | 2    | uint16_t   | key数据长度 |
| value  | 4    | --         | key携带数据值|

`key_value_list`对应的具体含义如下：

| KEY | 名称                  | 长度 | 类型 | 描述                                                  | 是否支持如下命令 |
| --------------- | --------------------- | -------- | ----------- | ------------------------------------------------------------ | -------------------------------------------------- |
| 0x0000          | pcl_data_type         | 1        | uint8_t     | 雷达点云格式，详见[数据类型](#23-数据类型)：<br/>0x01: 直角坐标(32bits)<br/>0x02: 直角坐标(16bits)<br/>**注**: 采样中不允许设置该值，设置后立即生效，不会保存到flash里面，重启后恢复默认0x01 | 0x100: Y<br/>0x101: Y<br>0x102: N       |
| 0x0001          | pattern_mode          | 1        | uint8_t     | 空间扫描模式: <br/>0x00: 非重复扫描<br/>0x01: 重复扫描<br/>**注**: 设置后保存到flash里面， 需重启雷达生效，默认0x00 | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x0003          | point_send_en         | 1        | uint8_t     | 点云发送控制：<br>0x00:进入工作模式发送点云；<br>0x01:进入工作模式不发送点云<br>**注**：功能实时生效，不会保存到flash里面，重启后恢复默认0x00 | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x0004          | lidar_ipcfg           | 12       | uint8_t[12] | 雷达IP地址配置<br/>雷达IP地址：AA.BB.CC.DD<br/>    data[0]: AA<br/>    data[1]: BB<br/>    data[2]: CC<br/>    data[3]: DD<br/>雷达IPV4 子网掩码<br/>    data[4-7]<br/>雷达IPV4 网关<br/>    data[8-11]<br>**注**: 设置后保存到flash里面，需重启雷达生效，雷达出厂默认为ip: 192.168.1.100<br/> IP设置要遵循IPv4以太网协议定义的有效IP地址 | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x0006          | ponitcloud_host_ipcfg | 8        | uint8_t[8]  | 雷达点云数据推送的ip地址配置<br />data[0-3]点云数据目的IP地址：AA.BB.CC.DD<br/>data[4-5]推送消息目的端口<br/>data[6-7]推送消息源端口<br/>**注**: <br>1. 不会保存设置的IP到flash中，如需指定IP地址，则每次上电时均需配置<br>2. IMU数据推送IP地址也会更新为该地址<br>3. 支持目的端口设置， 支持源端口和目的端口查询， 不支持源端口设置(HAP默认源端口57000)<br>4. 如果不设置目的IP地址， 那么雷达默认会将控制命令交互的上位机IP地址作为点云推送的目的IP地址。<br>5. IP不能设置为0.0.0.0或者255.255.255.255 | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x0007 | imu_host_ipcfg | 8 | uint8_t[8] | 雷达点云数据推送的ip地址配置<br />data[0-3]点云数据目的IP地址：AA.BB.CC.DD<br/>data[4-5]推送消息目的端口<br/>data[6-7]推送消息源端口<br/>**注**: <br>1. 不会保存设置的IP到flash中，如需指定IP地址，则每次上电时均需配置<br>2. 点云数据推送IP地址也会更新为该地址<br>3. 支持目的端口设置， 支持源端口和目的端口查询， 不支持源端口设置,端口固定为58000<br>4. 如果不设置目的IP地址， 那么雷达默认会将控制命令交互的上位机IP地址作为点云推送的目的IP地址<br>5. IP不能设置为0.0.0.0或者255.255.255.255 | 0x100: Y<br/>0x101: Y<br/>0x102: N |
| 0x0012          | install_attitude      | 24       |             | 雷达在用户装置上的安装位置；<br />雷达内部不处理此信息；仅用于保存到flash中和从flash读取使用<br />格式如下：<br />{<br />    float roll_deg;<br />    float pitch_deg;<br />    float yaw_deg;<br />    int x_mm;<br />    int y_mm;<br />    int z_mm;<br />} | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x0013          | blind_spot_set        | 4        | uint32_t    | 盲区范围设置(cm)<br>**注**: <br> 1. 范围50~200cm, 默认为50cm<br> 2. 设置保存到flash里面去， 同时实时生效. <br> 3. 不建议在开采样状态下设置该值 | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x001A          | work_tgt_mode         | 1        | uint8_t     | 雷达目标工作模式(即目标工作状态)，详见[雷达状态](#12-雷达工作状态) | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x001B          | glass_heat_support    | 1        | uint8_t     | 窗口加热开启选项：<br/>0:禁止窗口加热功能<br/>1:允许窗口加热功能<br/>注:开关会存储到Flash中<br>**注**: <br>  1. 这个配置项是窗口加热功能总开关，使能该开关后窗口可以响应force_heat_en等指令和必要时候开启自动加热窗口， 每次加热最多3分钟，超时后停止加热。<br> | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x001C      | imu_data_en       | 1    | uint8_t | 0: IMU数据推送关闭<br/>1: IMU数据推动使能<br>**注**: <br>  HAP Tx版本默认为0x01<br>  HAP T1版本该参数无效<br>  2. IMU设置命令不会存储到flash里面，实时生效 | 0x100: Y<br/>0x101: Y<br/>0x102: N      |
| 0X001D          | fusa_en               | 1        | uint8_t     | 0: 关闭fusa诊断功能<br/>1: 开启fusa诊断功能<br>**注**: 配置会存储到flash里面， 重启后生效, 默认为0x00 | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0X001E          | force_heat_en        | 1        | uint8_t     | 0: 关闭强制加热<br/>1: 开启强制加热<br>注:1.需先开启窗口加热功能<br>2.当前上电有效<br>3.单次最长只能开启加热3分钟，超时自动退出窗口加热模式<br>4.错误状态下不会进行加热 | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x8000          | sn                    | 16       | uint8_t[16] | 字符串类型(不足16位使用 '\0' 补齐)<br/>雷达SN(不足16位使用 '\0' 补齐) | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x8001          | product_info          | 64       | char[64]    | 字符串类型(不足64位使用 '\0' 补齐)<br/>雷达类型+雷达生产日期<br/>示例: "HAP 2021/12/01" | 0x100: N<br/>0x101: Y<br/>0x102: N         |
| 0x8002          | version_app           | 4        | uint8_t[4]  | App固件版本号：aa.bb.cc.dd<br/>version_info[0]: aa<br/>version_info[1]: bb<br/>version_info[2]: cc<br/>version_info[3]: dd | 0x100: N<br/>0x101: Y<br/>0x102: N          |
| 0x8003          | version_loader        | 4        | uint8_t[4]  | Loader固件版本号：aa.bb.cc.dd<br/>version_info[0]: aa<br/>version_info[1]: bb<br/>version_info[2]: cc<br/>version_info[3]: dd | 0x100: N<br/>0x101: Y<br/>0x102: N          |
| 0x8004          | version_hardware      | 4        | uint8_t[4]  | 硬件版本号：aa.bb.cc.dd<br/>version_info[0]: aa<br/>version_info[1]: bb<br/>version_info[2]: cc<br/>version_info[3]: dd | 0x100: N<br/>0x101: Y<br/>0x102: N          |
| 0x8005          | mac                   | 6        | uint8_t[6]  | 雷达MAC地址：aa:bb:cc:dd:ee:ff<br/>data[0]: aa<br/>data[1]: bb<br/>data[2]: cc<br/>data[3]: dd<br/>data[4]: ee<br/>data[5]: ff | 0x100: N<br/>0x101: Y<br/>0x102: N          |
| 0x8006          | cur_work_state        | 1        | uint8_t     | 当前工作状态，详见[雷达状态](#12-雷达工作状态) | 0x100: N<br/>0x101: Y<br/>0x102: Y.          |
| 0x800D | status_code | 32 | uint8_t[32] | 每个BIT对应一个故障：<br>0= no error<br>1= error<br>详细信息如下: <br/>[固件版本V15.05.01.15对应HAP故障码列表](https://github.com/Livox-SDK/Livox-SDK2/wiki/hap-status-code) <br/>[固件版本V15.05.01.08对应HAP故障码列表](https://github.com/Livox-SDK/Livox-SDK2/wiki/hap-status-code/d615362395f856e36058ccab88b5bca9de221b54)| 0x100: N<br/>0x101: Y<br/>0x102: Y |
| 0x800E          | lidar_diag_status     | 2        | uint16_t    | 雷达诊断状态码<br/>模块状态异常等级：<br/>0: normal <br/>1: warning<br/>2: error<br/>3: safety_err<br/>struct diag_status{<br/>bit[0-3]:  系统模块(主控软硬件相关)<br/>bit[4-7]: 扫描模块(光路控制及角度检测相关)<br/>bit[8-11]: 测距模快(发射/接收控制及外围电路、原始信号处理相关)<br/>bit[12-15]: 通信模块(通讯相关软硬件，时间同步)<br/>}<br/> | 0x100: N<br/>0x101: Y<br/>0x102: Y          |
| 0x800F         | lidar_flash_status    | 1        | uint8_t     | flash状态：<br/>0: idle<br/>1:busy<br>**注:** 请求重启或者给雷达断电前，需确保FLASH非busy状态，否则可能导致数据丢失 | 0x100: N<br/>0x101: Y<br/>0x102: Y          |
| 0x8010 | fw_tpye | 1 | uint8_t | 固件类型：<br>0= loader<br>1= app1<br>2= app2 | 0x100: N<br/>0x101: Y<br/>0x102: N |
| 0x8012 | cur_glass_heat_state | 1 | uint8_t | 雷达当前窗口加热状态<br/>0:未加热<br/>1：正在加热| 0x100: N<br/>0x101: Y<br/>0x102: N |





## 4.3 控制相关    

### 0x0200 请求设备重启

Request

| CMD  | 名称    | 偏移(byte) | 类型     | 描述                                                         |
| ---- | ------- | ---------- | -------- | ------------------------------------------------------------ |
| data | timeout | 0          | uint16_t | 雷达从收到重启命令到执行重启的等待时间，单位: ms，<br>可设置等待时间范围 100ms~2000ms |

ACK

| ACK  | 名称     | 偏移(byte) | 类型    | 描述                                           |
| ---- | -------- | ---------- | ------- | ---------------------------------------------- |
| data | ret_code | 0          | uint8_t | return code:<br/>(详见 [返回码说明](#6-附录) ) |



## 4.4 log

### 0x0300 log文件推送

Request：Lidar

| CMD  | 名称         | 偏移(byte) | 数据类型 | 描述                                                         |
| ---- | ------------ | ---------- | -------- | ------------------------------------------------------------ |
| data | log_type     | 0          | uint8_t  | 日志类型: <br/>0 : 实时log<br/>1 : 异常log<br/>              |
|      | file_index   | 1          | uint8_t  | 文件索引号                                                   |
|      | rsvd         | 2          | uint8_t  |                                                             |
|      | flag         | 3          | uint8_t  | bit 0: <br/>值为1表示需要ack回复<br/>bit 1: <br/>值为1表示创建新log文件<br/>bit 2: <br/>值为1表示结束当前log文件的消息发送<br/>注：雷达发送创建新Log文件，发送配置信息头，结束当前log文件数据包时，会置位bit 0 表示需要ack回复，需要上位机发送ACK消息给到雷达. |
|      | timestamp    | 4          | uint32_t | unix时间戳，表示从1970年1月1日00：00：00所经过的秒数。<br/>上位机创建log文件时，通过以下格式命名log文件<br/>log\_<log_type_name>\_<file_index>\_<system_time>.dat<br/>示例: log_fully_log_1_20220613203140.dat   <br/><system_time>为timestamp转换后的系统时间。假如雷达返回的timestamp为0，上位机则不对timestamp进行转换，直接使用上位机系统时间进行命名 |
|      | rsvd         | 8          | uint16_t |                                                              |
|      | trans_index  | 10         | uint32_t | 传输索引号                                                   |
|      | log_data_len | 14         | uint16_t | 日志内容长度                                                 |
|      | log_data     | 16         | --       | 日志内容：<br>需要追加到文件尾                               |

ACK：HOST

| ACK  | 名称        | 偏移(byte) | 数据类型 | 描述                                           |
| ---- | ----------- | ---------- | -------- | ---------------------------------------------- |
| data | ret_code    | 0          | uint8_t  | return code:<br/>(详见 [返回码说明](#6-附录) ) |
|      | log_type    | 1          | uint8_t  |                                                |
|      | file_index  | 2          | uint8_t  |                                                |
|      | trans_index | 3          | uint32_t |                                                |


### 0x0301 log配置
| CMD  | 名称            | 偏移(byte) | 数据类型 | 描述                                                         |
| ---- | --------------- | ---------- | -------- | ------------------------------------------------------------ |
| data | log_type   | 0          | uint8_t  | Log type: 0 : 实时log |
|      | enable    | 1          | uint8_t  | 0:关闭log<br/>  1:打开log |

ACK

| ACK  | 名称     | 偏移(byte) | 数据类型 | 描述                                           |
| ---- | -------- | ---------- | -------- | ---------------------------------------------- |
| data | ret_code | 0          | uint8_t  | return code:<br/>(详见 [返回码说明](#6-附录) ) |




## 4.5 通用升级  

### 0x0400 请求开始升级

Request

| CMD  | 名称            | 偏移(byte) | 数据类型 | 描述                                                         |
| ---- | --------------- | ---------- | -------- | ------------------------------------------------------------ |
| data | firmware_type   | 0          | uint8_t  | 固件类型：<br>0：大包固件<br>1：雷达固件<br>2：其他固件<br>**注**: HAP该字段保留 |
|      | encrypt_type    | 1          | uint8_t  | 固件加密类型：<br>0：None encrypt<br>1：AES128<br>2：AES256<br>3：DES<br>4：3DES |
|      | firmware_length | 2          | uint32_t | 固件总长度                                                   |
|      | dev_type        | 6          | uint8_t  | 设备类型：<br>10：HAP                                        |

ACK

| ACK  | 名称     | 偏移(byte) | 数据类型 | 描述                                           |
| ---- | -------- | ---------- | -------- | ---------------------------------------------- |
| data | ret_code | 0          | uint8_t  | return code:<br/>(详见 [返回码说明](#6-附录) ) |

### 0x0401 固件数据传输

Request

| CMD  | 名称            | 偏移(byte) | 数据类型   | 描述     |
| ---- | --------------- | ---------- | ---------- | -------- |
| data | firmware_offset | 0          | uint32_t   |          |
|      | current_length  | 4          | uint32_t   |          |
|      | encrypt_type    | 8          | uint8_t    |          |
|      | rsvd            | 9          | uint8_t[3] |          |
|      | data            | 12         | uint8_t[n] | 固件内容 |

ACK

| ACK  | 名称            | 偏移(byte) | 数据类型 | 描述                                           |
| ---- | --------------- | ---------- | -------- | ---------------------------------------------- |
| data | ret_code        | 0          | uint8_t  | return code:<br/>(详见 [返回码说明](#6-附录) ) |
|      | current_offset  | 1          | uint32_t |                                                |
|      | received_length | 5          | uint32_t |                                                |

### 0x0402 固件传输结束

Request

| CMD  | 名称            | 偏移(byte) | 数据类型   | 描述 |
| ---- | --------------- | ---------- | ---------- | ---- |
| data | checksum_type   | 0          | uint8_t    |      |
|      | checksum_length | 1          | uint8_t    |      |
|      | checksum_data   | 2          | uint8_t[n] |      |

ACK

| ACK  | 名称     | 偏移(byte) | 数据类型 | 描述                                          |
| ---- | -------- | ---------- | -------- | --------------------------------------------- |
| data | ret_code | 0          | uint8_t  | return code:<br>(详见 [返回码说明](#6-附录) ) |

### 0x0403 获取固件升级状态

Request

| CMD  | 名称 | 偏移(byte) | 数据类型 | 描述 |
| ---- | ---- | ---------- | -------- | ---- |
| data | NULL |            |          |      |
|      |      |            |          |      |

ACK

| ACK  | 名称             | 偏移(byte) | 数据类型 | 描述                                          |
| ---- | ---------------- | ---------- | -------- | --------------------------------------------- |
| data | ret_code         | 0          | uint8_t  | return code:<br>(详见 [返回码说明](#6-附录) ) |
|      | upgrade_progress | 1          | uint8_t  | upgrade progress：<br>0 ~ 100%                |





# 5 用户指南

1. 检查雷达网线连接是否正常，给雷达供电(12V直流)；
2. 上位机发送广播发现指令，获取雷达IP地址，控制命令端口号等信息用于下面步骤的信息发送；
3. 若需要对雷达进行参数配置，须在雷达进入开采样状态前进行。若配置的参数需要保存到flash中(如雷达IP扫描模式配置)，配置完成后需重启雷达，重启完成再查询相关参数是否已生效；
4. 上位机通过0x0100指令配置work_tgt_mode为0x01(采样状态), 使雷达开启采样；
5. 上位机获取点云数据&IMU数据；
6. 上位机通过0x0100指令配置work_tgt_mode为0x02(待机状态), 使雷达停止采样；
7. 重启或断电雷达。在进行此操作前需查询雷达"lidar_flash_status"，若雷达flash处于busy状态，需等待雷达完成存储后再重启或断电，否则可能造成数据丢失。

# 6 附录

## Return Code

| 名称                            | 值   | 描述                                      |
| ------------------------------- | ---- | ----------------------------------------- |
| LVX_RET_SUCCESS                 | 0x00 | 执行成功                                  |
| LVX_RET_FAILURE                 | 0x01 | 执行失败                                  |
| LVX_RET_NOT_PERMIT_NOW          | 0x02 | 当前状态不支持                            |
| LVX_RET_OUT_OF_RANGE            | 0x03 | 设置值超出范围                            |
|                                 |      |                                           |
| LVX_RET_PARAM_NOTSUPPORT        | 0x20 | 参数不支持                                |
| LVX_RET_PARAM_REBOOT_EFFECT     | 0x21 | 参数需重启生效                            |
| LVX_RET_PARAM_RD_ONLY           | 0x22 | 参数只读，不支持写入                      |
| LVX_RET_PARAM_INVALID_LEN       | 0x23 | 请求参数长度错误，或ack数据包超过最大长度 |
| LVX_RET_PARAM_KEY_NUM_ERR       | 0x24 | 参数key_num和key_list不匹配               |
|                                 |      |                                           |
| LVX_RET_UPGRADE_PUB_KEY_ERROR   | 0x30 | 公钥签名验证错误                          |
| LVX_RET_UPGRADE_DIGEST_ERROR    | 0x31 | 固件摘要签名验证错误                      |
| LVX_RET_UPGRADE_FW_TYPE_ERROR   | 0x32 | 固件类型不匹配                            |
| LVX_RET_UPGRADE_FW_OUT_OF_RANGE | 0x33 | 固件长度超出范围                          |

## CRC Algorithm

| CRC algorithm      | 格式                                                         | 宽度 | 多项式     | 初始值     | 结果异或   | 输入反转 | 输出反转 |
| :----------------- | :----------------------------------------------------------- | :--- | :--------- | :--------- | :--------- | :------- | :------- |
| CRC-16/CCITT-FALSE | x^16^ + x^12^ + x^5^ + 1                                     | 16   | 0x1021     | 0xFFFF     | 0x0000     | false    | false    |
| CRC-32             | x^32^ + x^26^ + x^23^ +    x^22^ + x^16^ + x^12^ +    x^11^ + x^10^ + x^8^ + x^7^ + x^5^ + x^4^ + x^2^ + x + 1 | 32   | 0x04C11DB7 | 0xFFFFFFFF | 0xFFFFFFFF | true     | true     |
