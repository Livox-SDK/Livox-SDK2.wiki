# Livox HAP SDK Communication Protocol


| **Release History** |          |                                          |
| ---------------- | -------- | ------------------------------------------------------------ |
| **Date** | **Version** | **Description** |
| 20220519 | v1.0 | 1. Initialized version |
| 20220530 | v1.1 | 1. Merge status and parameter `key_value` information fields<br />2. The information push command supports pushing LiDAR parameter information and status information |
| 20220602 | v1.2 | 1. Add `log` related commands |
| 20220622 | v1.3 | 1. Port 56000 only supports discovery by broadcasting command. Discovery by broadcasting command `ack` adds the control command port field of the current LiDAR |
| 20220628 | v1.4 | 1. Update working status description |
| 20220629 | v1.4.1 | 1. Add `firmware type` to `key value list` |

<div style="page-break-after: always;"></div>

[TOC]

<div style="page-break-after: always;"></div>



# 1 Overview

## 1.1 Protocol Types

There are two types of data protocols between the user and the LiDAR, see as below:

**Point cloud data protocol:**

- Point cloud data output by LiDAR sampling;

- LiDAR internal IMU data.

  For details, see [2.3 Data Types](##2.3-Data-Types).

**Control command protocol:**

- Configure and query LiDAR parameters;

- LiDAR status push;

- Upgrade related;

  For details, see [4 Command Details](#4-Command-Details)
  

Both protocols are encapsulated in the data segment of UDP, and the protocol data is **Little-endian**.




## 1.2 LiDAR Working Status

![](./images/hap_state_machine_english.png)

**state machine switch**

1. For SELFCHECK, it takes at most 5s ; For MOTORSTARUP, it takes at most 10s;
2. The dotted line state(SELFCHECK, MOTORSTARUP, MOTORSTOP, ERROR) is the target state that the user cannot actively switch;
3. The dotted arrow is the logic automatically realized by the LiDAR according to the external control conditions, external environment and internal actual working conditions;
4. In any state except the error state, if an error is detected, it will automatically switch to the error state;
5. In any state, if a user request to enter the sleep state is received and the sleep conditions are met, the sleep state is entered;
6. After the user sends an upgrade request, the LiDAR automatically jumps to the upgrade state (not shown in the figure);
7. The LiDAR state is specifically defined as follows:


| LiDAR Status     | Enumeration Value | Description |
| ----------- | ------ | ---------------- |
| SAMPLING    | 0x01   | The LiDAR sends point cloud & IMU data in this state(if it support the IMU function) |
| IDLE        | 0x02   | LiDAR is idle, waiting for user action             |
| SLEEP       | 0x03   | HAP(TX) version does not support this state, only HAP(T1) version supports it;<br>After the user requests the LiDAR to enter the sleep state, the LiDAR detects whether the network cable is disconnected. If disconnected, the LiDAR cuts off the main power supply and enters to the sleep state ( Only keep the LiDAR Ethernet PHY active to detect Ethernet wake-up signals)          |
| ERROR       | 0x04   | LiDAR error, automatically switch to this state         |
| SELFCHECK   | 0x05   | When powered on, the LiDAR automatically enters this mode to perform power-on self-test. If there is any abnormality, it will automatically switch to **ERROR state**, otherwise it will switch to **IDLE state**        |
| MOTORSTARUP | 0x06   | When the LiDAR is in **IDLE state**, if the user requests **SAMPLING state**, the LiDAR will first enter this state to start the motor. When the motor speed is stable, the LiDAR automatically switches to **SAMPLING state**         |
| MOTORSTOP   | 0x07   | When the LiDAR is in **SAMPLING state**, if the user requests **IDLE state**, the LiDAR will enter this state first. When the motor stops running, the LiDAR automatically switches to **IDLE state**         |
| UPGRADE     | 0x08   | When the user requests an upgrade, the LiDAR state automatically switches to this state         |

## 1.3 Port Description

The source port and destination port are explained as follows according to the different data types:

| Data Type | Transmission Direction | LiDAR Port | Host Computer Port | Transmission Type | Transmission Protocol |
| -------- | ------------------ | -------- | ---------- | --------- | --------- |
| Device Type Query | LiDAR <----> Host Computer | 56000 | Any | Broadcast | UDP |
| LiDAR Information<br>Control Command<br> | LiDAR ---> Host Computer | 56000 | any | Unicast | UDP |
| Point Cloud Data | LiDAR ---> Host Computer  | 57000 | 57000 | Default is unicast | UDP |
| IMU Data         | LiDAR ---> Host Computer  | 58000 | 58000 | Default is unicast | UDP |
| LOG Data         | LiDAR <---> Host Computer | 59000 | 59000 | Unicast         | UDP |

**Note:**

56000 is used as the fixed listening port of Livox LiDAR, mainly used for the host computer to query the device through broadcast. Only the device type query command (cmd_id: 0x0000) is supported. The host computer obtains the specific device type of the LiDAR through this port. This command response is replied by broadcast, so that when the host computer and the LiDAR IP are not in the same network segment, the host computer can still identify the LiDAR



# 2 Point Cloud & IMU Data Protocol

## 2.1 Protocol Format

![](./images/HAP_dot_data.png)

Point cloud data format:

| Fields | Offset (bytes) | Size (bytes) | Description |
| ------------- | ------------ | ----------- | ------------------------------------------------------------ |
| version       | 0 | 1 | Package protocol version: currently 0. |
| length        | 1 | 2 | The length of the entire UDP data segment starting from `version`. |
| time_interval | 3 | 2 | Intra-frame point cloud sampling time (Unit: 0.1us);<br>In this frame of point cloud data, the time of the last point minus the time of the first point. <br>**Note**: for imu data, this field is 0 |
| dot_num       | 5 | 2 | The current UDP packet data field contains the number of points. |
| udp_cnt       | 7 | 2 | Point cloud UDP packet count, each UDP packet is incremented by 1 in turn, and cleared to 0 at the beginning of the point cloud frame. |
| frame_cnt     | 9 | 1 | Point cloud frame count, plus 1 for each frame of point cloud (10Hz/15Hz, etc.);<br />For non-repeating scans, this field is invalid. <br>**Note**: HAP is 0 in this field  |
| data_type     | 10 | 1 | Data type. For details, see [2.3 Data Types](##2.3-Data-Types). |
| time_type     | 11 | 1 | Timestamp type. For details, see [2.2 Timestamp](##2.3-Timestamp). |
| pack_info     | 12 | 1 | Bit0-1: safety_info.<br/> 0: the whole package is trusted;<br/> 1: the whole package is not trusted;<br/> 2: the non-zero point is trusted; <br/><br/>Bit2-3: tag type.<br/>Point cloud tag type.for HAP this field is 0<br/><br/>Bit4-7: reserved. |
| reserved      | 13 | 11 | Reserved. |
| crc32         | 24 | 4 | Timestamp + data segment check code, using CRC-32 algorithm. For details, see [CRC Algorithm](##CRC-Algorithm). |
| timestamp     | 28 | 8 | Point cloud timestamp. For details, see [2.2 Timestamp](##2.3-Timestamp). |
| data          | 36 | -- | Data information. For details, see [2.3 Data Types](##2.3-Data-Types). |

**Note**: 

  The HAP T1 version does not support the IMU function, and only the HAP Tx version supports the IMU function.


## 2.2 Timestamp

The LiDAR system supports IEEE 1588v2.0 PTP network protocol synchronization.

The timestamp in each packet represents the time of the first point cloud, and there are N point clouds in each packet. The time of these N point clouds is equally spaced, and the total time interval is the value of `time_interval`.

Timestamp type:

| Timestamp Type | Sync Source Type                   | Data Format | Description |
| - | ----------------------------------------------- | ----------- | ------------ |
| 0 | No synchronization source, the timestamp is the time when the LiDAR is turned on  | uint64_t | Unit: ns |
| 1 | gPTP synchronization, the time of master clock source as a timestamp          | uint64_t | Unit: ns |

## 2.3 Data Types

| Data Type         | Value | Echo Mode         | Coordinate Mode             | N    | Data Frequency |
| ----------------- | ---- | ------------------ | --------------------------- | ---- | -------- |
| IMU Data          | 0    |                    |                             | 1    | 200kHz   |
| Point Cloud Data1 | 1    | Single Return Mode | Cartesian Coordinate(32bit) | 96   | 452kHz   |
| Point Cloud Data2 | 2    | Single Return Mode | Cartesian Coordinate(16bit) | 96   | 452kHz   |

IMU Data: 

| Field  | Offset (bytes) | Data Type | Description |
| ------ | ---------- | -------- | ----------- |
| gyro_x | 0          | float    | Unit: rad/s |
| gyro_y | 4          | float    | Unit: rad/s |
| gyro_z | 8          | float    | Unit: rad/s |
| acc_x  | 12         | float    | Unit: g     |
| acc_y  | 16         | float    | Unit: g     |
| acc_z  | 20         | float    | Unit: g     |

Point Cloud Data1: 

| Field        | Offset (bytes) | Data Type | Description |
| --------------- | ---------- | -------- | ------------------------- |
| x               | 0          | int32_t  | X axis, unit: mm            |
| y               | 4          | int32_t  | X axis, unit: mm            |
| z               | 8          | int32_t  | Z axis, unit: mm            |
| Reflectivity    | 12         | uint8_t  | Reflectivity              |
| Tag Information | 13         | uint8_t  | According to the point cloud frame header `pack_info.tag_type` field, match the specific tag type. For details, see [2.4 Tag Information](##2.4-Tag-Information). |

Point Cloud Data2: 

| Field        | Offset (bytes) | Data Type | Description |
| --------------- | ---------- | -------- | ------------------------- |
| x               | 0          | int16_t  | X axis, unit: 10mm           |
| y               | 2          | int16_t  | Y axis, unit: 10mm          |
| z               | 4          | int16_t  | Z axis, unit: 10mm          |
| Reflectivity    | 6          | uint8_t  | Reflectivity              |
| Tag Information | 7          | uint8_t  | According to the point cloud frame header `pack_info.tag_type` field, match the specific tag type. For details, see [2.4 Tag Information](##2.4-Tag-Information). |

**Note:**

1. There are N samples in each data package.

2. The default data type of **Point Cloud Data** is Point Cloud Data1.


## 2.4 Tag Information

| tag_type | Description                                                  |
| -------- | ------------------------------------------------------------ |
| 0        | bit 6-7: Echo number<br/> 00: 0th echo<br/> 01: 1st echo<br/> 10: 2nd echo<br/> 11: 3rd echo<br/><br/>bit 4-5: Point attributes based on other categories: (there are differences in different product categories)<br/> 00: High confidence (normal point)<br/> 01: Medium confidence<br/> 10: Low confidence<br/> 11: Very low confidence<br/><br/>bit 2-3: Point attribute based on energy intensity:<br/> 00: High confidence (normal point)<br/> 01: Medium confidence<br/> 10: Low confidence<br/> 11: Very low confidence<br/><br/>bit 0-1: Point attributes based on spatial location:<br/> 00: High confidence (normal point)<br/> 01: Medium confidence<br/> 10: Low confidence<br/> 11: Very low confidence<br/> |








# 3 Control Command

## 3.1 Frame Format

![](./images/command_protocol.png)

| Field        | Offset(byte) | Size (byte) | Description                                                         |
| ----------- | ---------- | ---- | ------------------------------------------------------------ |
| sof         | 0          | 1    | Starting byte, fixed to be 0xAA.                                        |
| version     | 1          | 1    | Protocol version, 0 for current version.                                         |
| length      | 2          | 2    | Length of frame; <br />The number of bytes from beginning of `sof` to end of entire `data` segment. Max value: 1400. |
| seq_num     | 4          | 4    | This field is incremented by 1 for each new REQ request message; <br />This field of ACK message is the same as REQ and can be used for message matching. |
| cmd_id      | 8          | 2    | Different types of messages are distinguished by this field, For details, see [3.2 CMD ID](##3.2-CMD-ID)  |
| cmd_type    | 10         | 1    | Command Type: <br/>0x00: REQ, actively send data request;<br/>0x01: ACK, response to REQ data. |
| sender_type | 11         | 1    | The sender's device type: <br/>0x00: Host computer, <br/>0x01: LiDAR. |
| resv        | 12         | 6    | Reserved.                                                         |
| crc16       | 18         | 2    | Frame header checksum, check data starts from sof to crc16 (not included), 18 bytes in total. For details, see [CRC Algorithm](#6-Appendix) |
| crc32       | 20         | 4    | Frame data checksum. For details, see [CRC Algorithm](#6-Appendix) <br/> |
| data        | 24         | n    | [4 CMD Detials](#4-CMD-Detials).                                 |

## 3.2 CMD ID

| Function Type     | CMD ID | Function                      |
| ------------ | ------ | ---------------- |
| Device Type Query | 0x0000 | Discovery by broadcasting                  |
|              |        |                  |
| LiDAR Information     | 0x0100 | Parameter Configuration    |
|              | 0x0101 | Parameter Inquire |
|              | 0x0102 | LiDAR Information Push |
|              |        |                  |
| Control CMD     | 0x0200 | Request reboot device              |
|              |        |                  |
| Log CMD      | 0x0300 | Log file push               |
|              |        |                  |
| General Upgrade CMD    | 0x0400 | Request to start upgrade              |
|              | 0x0401 | Firmware data transfer              |
|              | 0x0402 | Firmware transfer complete              |
|              | 0x0403 | Get firmware upgrade status          |
|              |        |                  |



# 4 CMD Detials

## 4.1 Device Type Query

### 0x0000 Discovery By Broadcasting

Request

| CMD  | Name | Offset(byte) | Data Type | Description |
| ---- | ---- | ---------- | -------- | ---- |
| data | NULL |            |          |      |

ACK

| ACK  | Name          | Offset(byte) | Data Type    | Description                                                         |
| ---- | ------------- | ---------- | ----------- | ------------------------------------------------------------ |
| data | ret_code      | 0          | uint8_t     | Return code <br>(For details, see [Return Code](#6-Appendix)                 |
|      | dev_type      | 1          | uint8_t     | LiDAR type                                                     |
|      | serial_number | 2          | uint8_t[16] | LiDAR SN                                                      |
|      | lidar_ip      | 18         | uint8_t[4]  | LiDAR IP address<br/> Example: AA.BB.CC.DD<br/> lidar_ip[0] = AA<br/> lidar_ip[1] = BB<br/> lidar_ip[2] = CC<br/> lidar_ip[3] = DD |
|      | cmd_port      | 22         | uint16_t    | LiDAR command port   <br>HAP is 56000(can' t be changed)        |

## 4.2 LiDAR Information

### 0x0100 Parameter Configuration

Request

| CMD  | Name           | Offset(byte) | Data Type          | Description                                                         |
| ---- | -------------- | ---------- | ----------------- | ----------------- |
| data | key_num        | 0          | uint16_t          | Number of key in `key_value_list` |
|      | rsvd           | 2          | uint16_t          |   Reserved                  |
|      | key_value_list | 4          | key_value_list[N] |                   |

Format of each parameter in `key_value_list` is as follows: 

| Data Field | Offset(byte) | Data Type | Description                   |
| ------ | ---------- | -------- | ----------- |
| key    | 0          | uint16_t | Key number  |
| length | 2          | uint16_t | Length of value to the key |
| value  | 4          | --       |             |

ACK

| ACK  | Name      | Offset(byte) | Data Type          | Description                                                             |
| ---- | --------- | ---------- | -------- | ------------------------------------------------------------ |
| data | ret_code  | 0          | uint8_t  | Return code <br>(For details, see [Return Code](#6-Appendix)  )               |
|      | error_key | 1          | uint16_t | If the `ret_code` is not `LVX_RET_SUCCESS`, the `error_key` shows which key is error |

### 0x0101 Parameter Inquire

Request

| CMD  | Name     | Offset(byte) | Data Type          | Description                       |
| ---- | -------- | ---------- | -------- | ----------------- |
| data | key_num  | 0          | uint16_t | Number of key in `key_list` |
|      | rsvd     | 2          | uint16_t |                   |
|      | key_list | 4          | --       |                   |

The key type in the `key_list`: 

| Data | Name |  Offset(byte) | Data Type   |
| ---- | ---- | ---------- | ---------- |
| key  | 0    | uint16_t   | Key number |

ACK

| ACK  | Name           | Offset(byte) | Data Type          | Description                                |
| ---- | -------------- | ---------- | -------- | ---------------------------------------------- |
| data | ret_code       | 0          | uint8_t  | Return Code<br/>(For details, see [Return Code](#6-Appendix)  ) |
|      | key_num        | 1          | uint16_t | Number of key in `key_value_list`                                        |
|      | key_value_list | 3          | --       |                                                |



### 0x0102 LiDAR Information Push

LiDAR push Actively

| CMD  | Name           | Offset(byte) | Data Type          | Description            |
| ---- | -------------- | ---------- | -------- | ---- |
| data | key_num        | 0          | uint16_t |      |
|      | rsvd           | 2          | uint16_t |      |
|      | key_value_list | 4          | --       |      |

HAP pushes the following information every one second:

- 0x800E

- 0x8006

- 0x800F



### Definition of KEY-VALUE

Format of the `key_value_list` : 

| DATA   | Name | Offset(byte) | Data Type    |
| ------ | ---- | ---------- | ----------- |
| key    | 0    | uint16_t   | Key number  |
| length | 2    | uint16_t   | Length of value to the key |
| value  | 4    | --         |             |

Specific meanings to `key_value_list` are as follows:

| Number(key) |  Name             | Length | Type    | Content                                           | Whether the following commands are supported |
| --------------- | --------------------- | -------- | ----------- | ------------------------------------------------------------ | -------------------------------------------------- |
| 0x0000          | pcl_data_type         | 1        | uint8_t     | Type of point cloud data, For details, see[2.3 Data Types](##2.3-Data-Types): <br/>0x01: Cartesian coordinate(32bits)<br/>0x02: Cartesian coordinate(16bits)<br/>**Note**: This value is not allowed to be set during sampling, and default 0x01 is restored after restarting. | 0x100: Y<br/>0x101: Y<br>0x102: N       |
| 0x0001          | pattern_mode          | 1        | uint8_t     | Pattern mode: <br/>0x00: Non-repetitive scan<br/>0x01: Repetitive scan<br/>**Note**: After setting, the LiDAR needs to be restarted, default is 0x00 | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x0003          | point_send_en         | 1        | uint8_t     | Point cloud send enable<br>0x00:Send point cloud in working mode;<br>0x01:Do not send point cloud in working mode<br>**Note**: The function takes effect in real time, and the default will be restored after restarting 0x00. | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x0004          | lidar_ipcfg           | 12       | uint8_t[12] | LiDAR IP address configuration<br/>LiDAR IP address: AA.BB.CC.DD<br/>    data[0]: AA<br/>    data[1]: BB<br/>    data[2]: CC<br/>    data[3]: DD<br/>IPV4 subnet mask<br/>    data[4-7]<br/>IPV4 gateway<br/>    data[8-11]<br>**Note**: <br/>1. After setting, the LiDAR needs to be restarted, default is 192.168.1.100<br>2. The IP can not be set to gateway(xx.xx.xx.1) | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x0006          | ponitcloud_host_ipcfg | 8        | uint8_t[8]  | IP address configuration for pushing LiDAR point cloud data<br />data[0-3]Destination address: AA.BB.CC.DD<br/>data[4-5]Destination port<br/>data[6-7]Source port<br/>**Note**: <br>1. The set IP will not be saved to flash. To specify an IP address, it must be configured every time the power is turned on.<br>2. The IP address of IMU data push will also be updated to this address<br>3. Port setting is not supported, only port query is supported. The HAP point cloud port is fixed at 57000<br>4. If this value is not set, LiDAR will automatically identify the destination IP.<br>5. IP cannot be set to 0.0.0.0 or 255.255.255.255 | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x0007 | imu_host_ipcfg | 8 | uint8_t[8] | IP address configuration for pushing LiDAR IMU data<br />data[0-3]Destination address: AA.BB.CC.DD<br/>data[4-5]: Destination port<br/>data[6-7]: Source port<br/>**Note**: <br>1. The set IP will not be saved to flash. To specify an IP address, it must be configured every time the power is turned on.<br>2. The IP address of the point cloud data push will also be updated to this address.<br>3. Port setting is not supported, only port query is supported. IMU port is fixed at 58000<br>4. If this value is not set, LiDAR will automatically identify the destination IP.<br>5. IP cannot be set to 0.0.0.0 or 255.255.255.255 | 0x100: Y<br/>0x101: Y<br/>0x102: N |
| 0x0012          | install_attitude      | 24       |             | Installation location of LiDAR on user device.<br />This information is not processed internally by LiDAR.<br />Format:<br />{<br />    float roll_deg;<br />    float pitch_deg;<br />    float yaw_deg;<br />    int x_mm;<br />    int y_mm;<br />    int z_mm;<br />} | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x0013          | blind_spot_set        | 4        | uint32_t    | Blind spot set(cm)<br>**Note**: <br> 1. The range is 50-200cm, default is 50cm.<br> 2. Save in ROM, take effect in real time.<br> 3. It is not recommended to set this value in sampling state. | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| RSVD            |                       |          |             |                                                              |                                                    |
| 0x001A          | work_tgt_mode         | 1        | uint8_t     | LiDAR target working mode, For details, see[1.2 LiDAR Working Status](##1.2-LiDAR-Working-Status) | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x001B          | glass_heat            | 1        | uint8_t     | Glass heating enable option<br/>0: Disable<br/>1: Enable<br>**Note**: <br>  1. The heating can only be turned on for a maximum of 3 minutes at a time, otherwise the window heating mode will be automatically exited, and the heating request will not be responded to during this power-on cycle. The default value is 0x00.<br>  2. Heating will not be performed in error state. | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x001C      | imu_data_en       | 1    | uint8_t | 0x00: Disable IMU data push<br/>0x01: Enable IMU data push<br>**Note**: <br>  The HAP Tx version defaults to 0x01.<br>  This parameter is invalid in HAP T1 version. | 0x100: Y<br/>0x101: Y<br/>0x102: N      |
| 0X001D          | fusa_en               | 1        | uint8_t     | 0x00: Disable fusa diagnostic function<br/>0x01: Enable fusa diagnostic function<br>**Note**: It takes effect after restart, and the default value is 0x00. | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x8000          | sn                    | 16       | uint8_t[16] | String type(Use '\0' padding for less than 16 bits)<br/>LiDAR SN(Use '\0' padding for less than 16 bits) | 0x100: Y<br/>0x101: Y<br/>0x102: N          |
| 0x8001          | product_info          | 64       | char[64]    | String type(Use '\0' padding for less than 32 bits)<br/>LiDAR type + LiDAR production date<br/>Example: "HAP 1990/01/25" | 0x100: N<br/>0x101: Y<br/>0x102: N         |
| 0x8002          | version_app           | 4        | uint8_t[4]  | App firmware version number: aa.bb.cc.dd<br/>version_info[0]: aa<br/>version_info[1]: bb<br/>version_info[2]: cc<br/>version_info[3]: dd | 0x100: N<br/>0x101: Y<br/>0x102: N          |
| 0x8003          | version_loader        | 4        | uint8_t[4]  | Loader firmware version number: aa.bb.cc.dd<br/>version_info[0]: aa<br/>version_info[1]: bb<br/>version_info[2]: cc<br/>version_info[3]: dd | 0x100: N<br/>0x101: Y<br/>0x102: N          |
| 0x8004          | version_hardware      | 4        | uint8_t[4]  | Hardware version number: aa.bb.cc.dd<br/>version_info[0]: aa<br/>version_info[1]: bb<br/>version_info[2]: cc<br/>version_info[3]: dd | 0x100: N<br/>0x101: Y<br/>0x102: N          |
| 0x8005          | mac                   | 6        | uint8_t[6]  | LiDAR MAC address: aa:bb:cc:dd:ee:ff<br/>data[0]: aa<br/>data[1]: bb<br/>data[2]: cc<br/>data[3]: dd<br/>data[4]: ee<br/>data[5]: ff | 0x100: N<br/>0x101: Y<br/>0x102: N          |
| 0x8006          | cur_work_state        | 1        | uint8_t     | Current working state of LiDAR, For details, see[1.2 LiDAR Working Status](##1.2-LiDAR-Working-Status) | 0x100: N<br/>0x101: Y<br/>0x102: Y          |
| 0x800E          | lidar_diag_status     | 2        | uint16_t    | LiDAR diag status code:<br/>  bit[0-3]:  **system module**(Related to software and hardware of main controller)<br/>  bit[4-7]: **Scan module**(Related to optical path control and angle detection)<br/>  bit8-11: **Ranging module**(Related to control of transmit/receive, peripheral circuits, processing of original signals)<br/>  bit12-15: **Communication module**(Related to software and hardware of communication, time synchronization)<br/>The  status of **xx module** is defined as below: <br/>0: normal <br/>1: warning<br/>2: error<br/>3: safety_err<br/>4-7: resv | 0x100: N<br/>0x101: Y<br/>0x102: Y          |
| 0x800F         | lidar_flash_status    | 1        | uint8_t     | Flash status: <br/>0: idle<br/>1:busy<br>**Note:** Before requesting a restart or powering off the LiDAR, make sure that the FLASH is not in a busy state, otherwise it may cause data loss. | 0x100: N<br/>0x101: Y<br/>0x102: Y          |
| 0x8010 | fw_tpye | 1 | uint8_t | Firmware type: <br>0= loader<br>1= app1<br>2= app2 | 0x100: N<br/>0x101: Y<br/>0x102: N |





















## 4.3 Control Command     

### 0x0200 Reboot Device

Request

| CMD  | Name    | Offset (byte) | Data Type     | Description                                                         |
| ---- | ------- | ---------- | -------- | ------------------------------------------------------------ |
| data | timeout | 0          | uint16_t | reboot time delay, the uint is ms<br>the range is 100ms~2000ms |

ACK

| ACK  | Name     | Offset (byte) | Data Type    | Description                                           |
| ---- | -------- | ---------- | ------- | ---------------------------------------------- |
| data | ret_code | 0          | uint8_t | return code:<br/>(For details, see  [Return Code](#6-Appendix) ) |



## 4.4 log

### 0x0300 Log File Push

Request: Lidar

| CMD  | Name         | Offset (byte) | Data Type | Description                                                         |
| ---- | ------------ | ---------- | -------- | ------------------------------------------------------------ |
| data | log_type     | 0          | uint8_t  | Log type: <br/>0 : real-time log<br/>1 : real-time exception log<br/>2 : real-time raw data log<br/>3 : flash log<br/> |
|      | file_index   | 1          | uint8_t  | File index                                                   |
|      | file_num     | 2          | uint8_t  | When `log_type` is flash log, this field is valid and indicates the number of flash log files.         |
|      | flag         | 3          | uint8_t  | bit 0: <br/>1: need to return an ACK<br/>bit 1: <br/>1: create a file<br/>bit 2: <br/>1: end file<br/>Note: The ack bit needs to be set when the LiDAR sends the create file, configuration header, and end file data packet. |
|      | timestamp    | 4          | uint32_t | Unix timestamp representing the number of seconds elapsed since January 1, 1970 00:00:00.<br/>When the host computer creates a log file, the log file is named by the following format. <br/>`log\_<log_type_name>\_<file_index>\_<system_time>.dat`<br/>E.g: `log_fully_log_1_20220613203140.dat`   <br/>`<system_time> `is the system time after `timestamp` conversion. If the `timestamp` returned by the LiDAR is 0, the host computer does not convert the `timestamp`, and directly uses the host computer system time for naming. |
|      | rsvd         | 8          | uint16_t |                                                              |
|      | trans_index  | 10         | uint32_t | Transfer index number                                                   |
|      | log_data_len | 14         | uint16_t | Log data length                                                 |
|      | log_data     | 16         | --       | Log data: <br>need to append to the end of the file                               |

ACK: HOST

| ACK  | Name        | Offset (byte) | Data Type | Description                                           |
| ---- | ----------- | ---------- | -------- | ---------------------------------------------- |
| data | ret_code    | 0          | uint8_t  | return code:<br/>(For details, see  [Return Code](#6-Appendix) ) |
|      | log_type    | 1          | uint8_t  |                                                |
|      | file_index  | 2          | uint8_t  |                                                |
|      | trans_index | 3          | uint32_t |                                                |





## 4.5 General Upgrade  

### 0x0400 Request to Start Upgrade

Request

| CMD  | Name            | Offset (byte) | Data Type | Description                                                         |
| ---- | --------------- | ---------- | -------- | ------------------------------------------------------------ |
| data | firmware_type   | 0          | uint8_t  |  Firmware type: <br>0: Package firmware<br>1: LiDAR firmware<br>2: Other firmware <br>**Note**: For HAP, this field is reserved. |
|      | encrypt_type    | 1          | uint8_t  | Encrypt type: <br>0: None encrypt<br>1: AES128<br>2: AES256<br>3: DES<br>4: 3DES |
|      | firmware_length | 2          | uint32_t | Firmware length                                                   |
|      | dev_type        | 6          | uint8_t  | Device type<br>10: HAP                                        |

ACK

| ACK  | Name     | Offset (byte) | Data Type | Description                                           |
| ---- | -------- | ---------- | -------- | ---------------------------------------------- |
| data | ret_code | 0          | uint8_t  | return code:<br/>(For details, see  [Return Code](#6-Appendix) ) |

### 0x0401 Firmware Data Transmit

Request

| CMD  | Name            | Offset (byte) | Data Type   | Description     |
| ---- | --------------- | ---------- | ---------- | -------- |
| data | firmware_offset | 0          | uint32_t   |          |
|      | current_length  | 4          | uint32_t   |          |
|      | encrypt_type    | 8          | uint8_t    |          |
|      | rsvd            | 9          | uint8_t[3] |          |
|      | data            | 12         | uint8_t[n] | firmware data |

ACK

| ACK  | Name            | Offset (byte) | Data Type | Description                                           |
| ---- | --------------- | ---------- | -------- | ---------------------------------------------- |
| data | ret_code        | 0          | uint8_t  | return code:<br/>(For details, see  [Return Code](#6-Appendix) ) |
|      | current_offset  | 1          | uint32_t |                                                |
|      | received_length | 5          | uint32_t |                                                |

### 0x0402 Firmware Transmit Complete

Request

| CMD  | Name            | Offset (byte) | Data Type   | Description |
| ---- | --------------- | ---------- | ---------- | ---- |
| data | checksum_type   | 0          | uint8_t    |      |
|      | checksum_length | 1          | uint8_t    |      |
|      | checksum_data   | 2          | uint8_t[n] |      |

ACK

| ACK  | Name     | Offset (byte) | Data Type | Description                                          |
| ---- | -------- | ---------- | -------- | --------------------------------------------- |
| data | ret_code | 0          | uint8_t  | return code:<br>(For details, see  [Return Code](#6-Appendix) ) |

### 0x0403 Get Firmware Upgrade State

Request

| CMD  | Name | Offset (byte) | Data Type | Description |
| ---- | ---- | ---------- | -------- | ---- |
| data | NULL |            |          |      |
|      |      |            |          |      |

ACK

| ACK  | Name             | Offset (byte) | Data Type | Description                                          |
| ---- | ---------------- | ---------- | -------- | --------------------------------------------- |
| data | ret_code         | 0          | uint8_t  | return code:<br>(For details, see  [Return Code](#6-Appendix) ) |
|      | upgrade_progress | 1          | uint8_t  | upgrade progress: <br>0 ~ 100%                |





# 5 User Guide

1. Check whether the LiDAR network cable is connected and the the supply power (12V DC) to the LiDAR is ok;
2. The host computer sends a broadcast discovery command to obtain LiDAR IP address to get the control command port and other information for information transmission in the following steps;
3. The parameter configuration of the LiDAR must be carried out before the LiDAR enters the sampling state. If the configured parameters need to be saved in flash (such as LiDAR IP /scanning mode configuration), restart the LiDAR after configuration, and then query whether the relevant parameters have taken effect after restart;
4. The host computer configures the `work_tgt_mode` to 0x01 (sampling state) through the 0x100 command to enable the LiDAR to start sampling;
5. The host computer obtains point cloud data & IMU data;
6. The host computer configures the `work_tgt_mode` to 0x02 (standby state) through the 0x100 command, so that the LiDAR stops sampling;
7. Reboot or power off the LiDAR. Before performing this operation, you need to query the LiDAR `fls_status`. If the LiDAR is in busy state, you need to wait for the LiDAR to complete the storage before reboot or powering off.



# 6 Appendix

## Return Code

| Name                            | Return Code | Description                                      |
| ------------------------------- | ------ | ----------------------------------------- |
| LVX_RET_SUCCESS                 | 0x00   | Execution succeed                                  |
| LVX_RET_FAILURE                 | 0x01   | Execution failed                                  |
| LVX_RET_NOT_PERMIT_NOW          | 0x02   | Current state does not support                            |
| LVX_RET_OUT_OF_RANGE            | 0x03   | Setting value out of range                            |
|                                 |        |                                           |
| LVX_RET_PARAM_NOTSUPPORT        | 0x20   | The parameter is not supported                                |
| LVX_RET_PARAM_REBOOT_EFFECT     | 0x21   | Parameters need to reboot to take effect                            |
| LVX_RET_PARAM_RD_ONLY           | 0x22   | The parameter is read-only and cannot be written                      |
| LVX_RET_PARAM_INVALID_LEN       | 0x23   | The request parameter length is wrong, or the ack packet exceeds the maximum length |
| LVX_RET_PARAM_KEY_NUM_ERR       | 0x24   | Parameter `key_ num` and `key_ list` mismatch               |
|                                 |        |                                           |
| LVX_RET_UPGRADE_PUB_KEY_ERROR   | 0x30   | Public key signature verification error                          |
| LVX_RET_UPGRADE_DIGEST_ERROR    | 0x31   | Digest check error                      |
| LVX_RET_UPGRADE_FW_TYPE_ERROR   | 0x32   | Firmware type mismatch                            |
| LVX_RET_UPGRADE_FW_OUT_OF_RANGE | 0x33   | Firmware length out of range                          |

## CRC Algorithm

| CRC Name        | Polynomial Formula                                                   | Width | Polynomial      | Initial Value     | Result XOR value | Input Reverse | Output Reverse |
| :----------------- | :----------------------------------------------------------- | :--- | :--------- | :--------- | :--------- | :------- | :------- |
| CRC-16/CCITT-FALSE | x^16^ + x^12^ + x^5^ + 1                                     | 16   | 0x1021     | 0xFFFF     | 0x0000     | false    | false    |
| CRC-32             | x^32^ + x^26^ + x^23^ +    x^22^ + x^16^ + x^12^ +    x^11^ + x^10^ + x^8^ + x^7^ + x^5^ + x^4^ + x^2^ + x + 1 | 32   | 0x04C11DB7 | 0xFFFFFFFF | 0xFFFFFFFF | true     | true     |
