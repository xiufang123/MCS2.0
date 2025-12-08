
### 1.2.1 Communication Interface
主机与控制器通过以太网连接。EFEM作为服务器，使用设置文件中指定的可选端口进行连接，默认端口号为“13000”。

## 2 Communication Definition
Future Tech EFEM提供两种通信格式（参数）供选择，本文档描述ASCII接口Type B。

### 2.1.1 Communication Part Definition
1. MSG：标识消息或响应。
2. DEL：标识消息结束，对应CR=0DH（注：字符“H”表示十六进制数，例如3AH=十六进制中的3A）。

### 2.1.2 Communication Format
#### 基本格式
| MSG | DEL |
| --- | --- |

#### 详细格式
1. MSG格式：`Command / Parameter`
2. DEL格式：CR
3. 说明：
   - 根据消息不同，可能包含多个参数或无参数，部分消息会在参数后附加数据。
   - 消息各部分使用分隔符：“:”（消息类型与命令之间，ASCII码3AH）、“;”（消息末尾，ASCII码3BH）、“/”（基本消息与参数之间或参数与参数之间，ASCII码2FH）、“>”（参数与参数之间，ASCII码3EH）、“|”（错误时连接错误内容，ASCII码7CH）。

#### 原点搜索格式示例
| M | O | V | : | O | R | G | S | ; | CR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4DH | 4FH | 56H | 3AH | 4FH | 52H | 47H | 53H | 3BH | 0DH |

### 2.2.1 For Primary Message
#### 发送类消息（EC→EFEM）
| Type | Descriptions |
| --- | --- |
| MOV | Motion request |
| GET | Request for each type status acquisition |
| SET | Control setting |

#### 报告类消息（EC←EFEM）
| Type | Descriptions | Remarks |
| --- | --- | --- |
| INF | Information report |  |
| ABS | Abnormal termination |  |
| EVT | Event report | 可通过EFEM设置禁用 |

### 2.2.2 For Secondary Message
| Type | Descriptions | Direction | Remarks |
| --- | --- | --- | --- |
| ACK | Normal receive | EC <-> EFEM | 响应除ACK、NAK、CAN、EVT外的消息；EC发送MOV/GET/SET时表示正常接收并启动处理，EFEM发送INF/ABS时表示正常接收 |
| NAK | Communication error | EC <- EFEM | 响应除ACK、NAK、CAN、EVT外的消息；表示EC发送的消息未被正确接收 |
| CAN | Message cancel | EC <- EFEM | 响应除ACK、NAK、CAN、EVT外的消息；表示EC发送的MOV/GET/SET消息无法执行 |

#### NAK Factor
| Factor | Descriptions | Remarks |
| --- | --- | --- |
| MSG | Message error | 接收未定义消息 |

#### Cancel Factor
| Factor | Descriptions | Place | Remarks |
| --- | --- | --- | --- |
| NOREAD | Communication not established | N/A |  |
| NOINITCMPL | Initialization not completed | N/A, ROBOT, Pn, ALIGN |  |
| NOORGCMPL | Origin search not completed | N/A, ROBOT, Pn, ALIGN |  |
| VAC | Insufficient vacuum source pressure | N/A |  |
| AIR | Insufficient compressed air source pressure | N/A |  |
| EMS | Emergency stop | N/A |  |
| ERROR | Error stop | N/A, ROBOT, Pn, ALIGN |  |
| BUSY | Busy (Transfer system is in use) | ROBOT, Pn, ALIGN |  |
| CMPL | Message operation completed | N/A |  |
| NOMAPCMPL | Wafer mapping not completed | Ph |  |
| NONWAF | Necessary wafer is not on the position | Pnxx, ARMa, ALIGN, Dpnxx |  |
| WAFER | Unnecessary wafer is on the position | Pnxx, ARMa, ALIGN, Dpnxx |  |
| NONPOD | Necessary carrier is not on the position | Pn |  |
| POD | Unnecessary carrier is on the position | Pn |  |
| NOTINMOTION | Not in motion | N/A |  |
| HOLD | Holding | N/A |  |
| NOHOLD | Not holding | N/A |  |
| LLCLOSE | LL door closed state | ULLi, LLLi |  |
| LLNOEXTEND | LL finger inserting disabled | ULLi, LLLi |  |
| REMOVE | Port is not available | Pn |  |
| MAINTENANCE | Key switch is set to "Mainte" | N/A |  |
| NOLINK | Communication with unit is not established | ROBOT, Pn, ALIGN |  |
| ARMEXTEND | Finger is being inserted in port | Ph |  |
| POWER | Drive power failure | ROBOT |  |
| PRTWAF | Wafer protrusion | Pn, DPnxx |  |
| NOPOS | Not in operable position | Pn |  |
| NOFUNC | No function | Pn |  |
| PARAM_NG | Invalid parameters are included | N/A |  |

#### Place Factor
| Parameter | Description | Remarks |
| --- | --- | --- |
| Pn | Designates load port | n is port number.(1 to) |
| Pnxx | Designates load port and slot | n is port number.(1 to), xx is slot number.(01 to) |
| ROBOT | Robot |  |
| ROBOT2 | Robot2 |  |
| ARMa | Designates finger | a is finger number. Upper finger is 1, else is 2 |
| ALIGN | Designates aligner |  |
| ALIGN2 | Designates aligner2 |  |
| LLA | Designates load lock A |  |
| LLB | Designates load lock B |  |
| LLC | Designates load lock C |  |
| LLD | Designates load lock D |  |

### 2.2.3 Abnormal termination report format
异常结束的消息会添加符号“|”和导致错误的错误信息（参考基础消息：ERROR）。

### 2.2.4 Event report format
I/O CHANGE等补充信息作为事件信息发送，格式为`EVT Message *`（*存储支持EVT消息的基础消息和参数，参考基础消息：MAPDT、TRANSREQ、SIGSTAT）。可通过系统设置禁用，禁用后需通过信息获取消息按需获取。

### Command List
| Base of message | Function | Message type which can use the corresponding message |
| --- | --- | --- |
| READY | Ready | ACK, INF |
| INIT | EFEM initialization | MOV, ACK, INF |
| ORGSH | Origin search | MOV, ACK, INF |
| LOCK* | Carrier lock | MOV, ACK, INF |
| UNLOCK* | Carrier unlock | MOV, ACK, INF |
| DOCK* | Carrier dock | MOV, ACK, INF |
| UNDOCK* | Carrier undock | MOV, ACK, INF |
| LATCH | Carrier latch | MOV, ACK, INF |
| UNLATCH | Carrier unlatch | MOV, ACK, INF |
| CLOSE* | Carrier close | MOV, ACK, INF |
| WAFSH | Wafer mapping | MOV, ACK, INF |
| MAPDT | Substrate map information | GET, ACK, INF, EVT |
| GOTO | Move to specified object | MOV, ACK, INF |
| LOAD | Wafer is loaded | MOV, ACK, INF |
| UNLOAD | Wafer is unloaded | MOV, ACK, INF |
| TRANS | Wafer is transferred | MOV, ACK, INF |
| CHANGE | Wafer is changed | MOV, ACK, INF |
| ALIGN | Alignment | MOV, SET, ACK, INF |
| WID | Substrate ID reading | MOV, ACK, INF |
| LIFT | Before Alignment, Lift first | MOV, ACK, INF |
| HOME | Home | MOV, ACK, INF |
| HOLD | Hold | MOV, ACK, INF |
| RESTR* | Restart | MOV, ACK |
| ABORT | Abort termination | MOV, ACK, INF |
| EMS | Emergency stop | MOV, ACK, INF |
| ERROR | Error | GET, SET, ACK, INF |
| CLAMP | Chucking, get state | GET, SET, ACK, INF |
| STATE | Get status | GET, ACK, INF |
| MODE | E84 mode setting | GET, SET, ACK, INF |
| TRANSREQ | E84 automatic transfer request | MOV, GET, ACK, INF, EVT |
| SIGGOUT | Signal output | SET, ACK, INF |
| SIGSTAT | Signal input/output information | GET, ACK, INF, EVT |
| EVENT | Event setting | GET, SET, ACK, INF |
| CSTID* | Carrier ID | GET, SET, ACK, INF, EVT |
| PURGE | N2 purge setting | MOV, GET, SET, ACK, INF |
| SPEED | Set/Get speed of robot | GET, SET, ACK, INF |
| DEVICE* | Control specified device | MOV, ACK, INF |

（*根据规格和设备判断命令是否可执行）

### Basic communication sequence
#### 2.4.1 Load/Unload sequence
- EC向EFEM下达加载/卸载等操作指令时使用
1. EC→EFEM：MOV（控制命令）
2. EFEM→EC：ACK（控制命令正常接收响应）
3. EFEM→EC：INF（控制命令完成报告）
4. EC→EFEM：ACK（报告响应）

#### 2.4.2 Cancel sequence (Cancel of received contents)
- EC向EFEM下达晶圆传输等指令，但EFEM无法执行时使用
1. EC→EFEM：MOV（控制命令）
2. EFEM→EC：CAN（控制命令取消）
3. 等待EC侧设置的计时器清零或EFEM侧操作完成
4. EC→EFEM：MOV（控制命令重试）

#### 2.4.3 Error sequence (Receive error)
- EC向EFEM下达晶圆传输等指令，但EFEM的信息存在冲突时使用
1. EC→EFEM：MOV（控制命令）
2. EFEM→EC：INF（信息）
3. EFEM→EC：NAK（控制命令错误）
4. EC→EFEM：ACK（信息响应）
5. EC侧计时器后重发
6. EC→EFEM：MOV（控制命令重试）

#### 2.4.4 Unrecoverable sequence (Unrecoverable error occurrence)
- 加载等过程中EFEM内部发生错误，操作中止且无法恢复时使用
1. EC→EFEM：MOV（控制命令）
2. EFEM→EC：ACK（控制命令正常接收响应）
3. EFEM内部发生错误
4. EFEM→EC：ABS（控制命令异常完成报告）
5. EC→EFEM：ACK（报告响应）

#### 2.4.5 Recoverable sequence (Recoverable error occurrence)
- 加载等过程中EFEM内部发生错误，操作中止但可恢复时使用
1. EC→EFEM：MOV（控制命令）
2. EFEM→EC：ACK（控制命令正常接收响应）
3. EFEM内部发生错误
4. EFEM→EC：ABS（控制命令异常完成报告）
5. EC→EFEM：ACK（报告响应）
6. 错误处理后
7. EC→EFEM：MOV（控制命令重试）
8. EFEM→EC：ACK（控制命令正常接收响应（重试））
9. EFEM→EC：INF（控制命令完成报告（重试））
10. EC→EFEM：ACK（报告响应）

#### 2.4.6 Hold sequence
1. EC→EFEM：MOV（HOLD消息）
2. EFEM→EC：ACK（HOLD正常接收响应）
3. EFEM→EC：INF（HOLD完成信息）
4. EC→EFEM：ACK（报告响应）
5. 重启场景：
   - EC→EFEM：MOV（RESTR消息）
   - EFEM→EC：ACK（RESTR正常接收响应）
6. ABORT场景：
   - EC→EFEM：MOV（ABORT消息）
   - EFEM→EC：ACK（ABORT正常接收响应）
   - EFEM→EC：INF（ABORT完成信息）
   - EC→EFEM：ACK（报告响应）

#### 2.4.7 Setting sequence
- EC向EFEM进行各类设置时使用
1. EC→EFEM：SET（设置）
2. EFEM→EC：ACK（设置正常接收响应）
3. EFEM→EC：INF（SET完成信息，部分需与硬件设备通信的命令适用）
4. EC→EFEM：ACK（信息响应）

#### 2.4.8 Get STATE sequence
- EC向EFEM查询传输相关各类状态时使用
1. EC→EFEM：GET（获取STATE请求）
2. EFEM→EC：ACK（获取STATE请求正常接收响应）
3. EFEM→EC：INF（STATE报告，部分获取STATE需耗时，ACK与INF分开报告）
4. EC→EFEM：ACK（报告响应）

#### 2.4.9 Information sequence
- EFEM向EC通知载具搬入/搬出、错误发生/解除等控制系统状态变化时使用
1. EFEM→EC：INF（信息）
2. EC→EFEM：ACK（信息响应）

#### 2.4.10 Event sequence
- EFEM向EC通知输入输出信号变化等补充信息时使用
1. EFEM→EC：EVT（事件）

### Communication error process
1. “ACK”乱码：EC侧重发消息，EFEM侧重发消息。
2. 规定时间（5秒）内未返回“ACK”：EC侧重发消息，EFEM侧最多重发3次。
3. 规定时间（3秒）内未接收完一条消息：EC侧删除正在接收的消息，EFEM侧因未收到ACK重发；EFEM侧删除正在接收的消息，EC侧因未收到ACK重发。
4. 通信重发（Retry）：EFEM发送的消息未收到ACK时，最多重发3次。

## 3 Command Message Details
### Communication Request
#### 3.1.1 READY Sequence
- 功能：报告READY信息
- 序列：
  1. EFEM→EC：INF:READY/Parameter;
  2. EC→EFEM：ACK:READY/Parameter;
  3. EFEM设置周期性计时器
- 参数（不可省略）：
| Parameter | Contents | Remarks |
| --- | --- | --- |
| COMM* | Communication READY | 建立EC与EFEM PC之间的通信 |

（*EFEM启动后，会周期性发送此消息，直到收到EC的“ACK”响应）

### Reset Request
#### 3.2.1 INIT/ORGSH Sequence
- 功能：INIT（初始化EFEM各单元）、ORGSH（执行EFEM原点搜索）
- 序列：
  1. EC→EFEM：MOV:INIT/ORGSH/Parameter;
  2. EFEM→EC：ACK:INIT/ORGSH/Parameter;
  3. EFEM→EC：INF:INIT/ORGSH/Parameter;
  4. EC→EFEM：ACK:INIT/ORGSH/Parameter;
- 参数（可省略，省略时等同于指定“ALL”）：
| Parameter | Contents | Remarks |
| --- | --- | --- |
| ALL | Designate whole EFEM |  |
| ROB | Designates Robot |  |
| ROB2 | Designates Robot2 |  |
| ALIGN | Designates Aligner |  |
| ALIGN2 | Designates Aligner2 |  |
| Pn | Designate load port n | n is port number.(1 to) |

#### 3.2.2 HOME Sequence
- 功能：将各单元移动到初始位置
- 序列：
  1. EC→EFEM：MOV:HOME/Parameter;
  2. EFEM→EC：ACK:HOME/Parameter;
  3. EFEM→EC：INF:HOME/Parameter;
  4. EC→EFEM：ACK:HOME/Parameter;
- 参数（不可省略）：
| Parameter | Contents | Remarks |
| --- | --- | --- |
| ROB | Designates Robot |  |
| ROB2 | Designates Robot2 |  |
| Pn | Designate load port n | n is port number.(1 to) |
| ALIGN | Designates Aligner |  |
| ALIGN2 | Designates Aligner2 |  |

### System Configuration Request
#### 3.3.1 Set/Get SYSCONFIG Sequence
- 功能：获取/设置系统配置
- 序列（SET）：
  1. EC→EFEM：SET:SYSCONFIG/Parameter1/Parameter2;
  2. EFEM→EC：ACK:SYSCONFIG/Parameter1/Parameter2;
  3. EFEM→EC：INF:SYSCONFIG/Parameter1/Parameter2;
  4. EC→EFEM：ACK:SYSCONFIG/Parameter1/Parameter2;
- 序列（GET）：
  1. EC→EFEM：GET:SYSCONFIG/Parameter1;
  2. EFEM→EC：ACK:SYSCONFIG/Parameter1;
  3. EFEM→EC：INF:Data;
  4. EC→EFEM：ACK:Data;
- 参数1（来自RT的“SC”标签）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| Key | Designate the key of configuration | e.g.: Robot.Blade1Enable |
- 参数2（值类型参考RT的“SC”标签）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| Value | Designate the value of the key | e.g.: Robot.Blade1Enable |
- 数据示例：True、5.2、3…

### Load Port Control Request
#### 3.4.1 LOCK/DOCK/UNLATCH*/OPEN Sequence
- 功能：
  - LOCK：载具位于未对接位置时，锁定载具夹具
  - DOCK：将已锁定的载具移动到对接位置；未锁定则先锁定再移动
  - UNLATCH：对接后解锁FOUP门（*根据规格要求）
  - OPEN：打开载具并同时执行晶圆映射；未锁定则先锁定，未对接则先对接再打开
  - MAPS：仅在载具打开时执行晶圆映射
- 序列：
  1. EC→EFEM：MOV:LOCK/DOCK/UNLATCH/OPEN/Parameter1/Parameter2;
  2. EFEM→EC：ACK:LOCK/DOCK/UNLATCH/OPEN/Parameter1/Parameter2;
  3. EFEM→EC：INF:LOCK/DOCK/UNLATCH/OPEN/Parameter1/Parameter2;
  4. EC→EFEM：ACK:LOCK/DOCK/UNLATCH/OPEN/Parameter1/Parameter2;
- 参数1（指定加载端口n）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| Pn | Designate load port n | n is port number.(1 to) |
- 参数2（指定是否执行载具ID读取）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| 0 | Carrier ID reading not performed | 参数省略时默认此值 |
| 1 | Carrier ID reading performed | 通过EVT:CSTID或GET:CSTID获取结果 |

#### 3.4.2 UNLOCK/UNDOCK/LATCH*/CLOSE Sequence
- 功能：
  - UNLOCK：解锁载具夹具；未关闭则先关闭，未移动到未对接位置则先移动再解锁
  - UNDOCK：将载具移动到未对接位置；未关闭则先关闭再移动
  - LATCH：FOUP门打开时锁定（*根据规格要求）
  - CLOSE：将载具关闭到对接位置
- 序列：
  1. EC→EFEM：MOV:UNLOCK/UNDOCK/LATCH/CLOSE/Parameter;
  2. EFEM→EC：ACK:UNLOCK/UNDOCK/LATCH/CLOSE/Parameter;
  3. EFEM→EC：INF:UNLOCK/UNDOCK/LATCH/CLOSE/Parameter;
  4. EC→EFEM：ACK:UNLOCK/UNDOCK/LATCH/CLOSE/Parameter;
- 参数（指定运动目标端口）：
| Parameter | Contents | Remarks |
| --- | --- | --- |
| Pn | Designate load port n | n is port number.(1 to) |

### Robot Control Request
#### 3.5.1 LOAD/UNLOAD Sequence
- 功能：LOAD（机器人从指定位置取出晶圆）、UNLOAD（机器人将晶圆放入指定位置）
- 序列：
  1. EC→EFEM：MOV:LOAD/UNLOAD/Parameter1/Parameter2;
  2. EFEM→EC：ACK:LOAD/UNLOAD/Parameter1/Parameter2;
  3. EFEM→EC：INF:LOAD/UNLOAD/Parameter1/Parameter2;
  4. EC→EFEM：ACK:LOAD/UNLOAD/Parameter1/Parameter2;
- 参数1（指定加载/卸载晶圆的位置）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| Pnxx | Designate load port and slot | n is port number.(1 to), xx is slot number.(01 to) |
| ALIGN | Designates aligner |  |
| ALIGN2 | Designates aligner2 |  |
| LLA | Designates Lower LLA | Slot 1 is targeted |
| LLAxx | Designates Lower LLA and slot | xx is slot number.(01 to) |
| LLB | Designates Lower LLB | Slot 1 is targeted |
| LLBxx | Designates Lower LLB and slot | xx is slot number.(01 to) |
| LLC | Designates Lower LLC | Slot 1 is targeted |
| LLCxx | Designates Lower LLC and slot | xx is slot number.(01 to) |
| LLD | Designates Lower LLD | Slot 1 is targeted |
| LLDxx | Designates Lower LLD and slot | xx is slot number.(01 to) |
| BFnxx | Designates buffer station and slot | n is port number.(1 to), xx is slot number.(01 to) |
- 参数2（指定用于加载/卸载的机械臂）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| ARM1 | Designates upper arm | Upper arm loads a wafer |
| ARM2 | Designates lower arm | Lower arm loads a wafer |
| ARM3 | Designates both upper and lower fingers |  |

（注：单臂机器人无下臂，指定“ARM2”或“ARM3”时返回错误消息“NAK:MSG”；(5+1)臂机器人不支持“ARM3”指定）

#### 3.5.2 GOTO Sequence
- 功能：将机器人移动到指定对象前方
- 序列：
  1. EC→EFEM：MOV:GOTO/Parameter1/Parameter2/Parameter3;
  2. EFEM→EC：ACK:GOTO/Parameter1/Parameter2/Parameter3;
  3. EFEM→EC：INF:GOTO/Parameter1/Parameter2/Parameter3;
  4. EC→EFEM：ACK:GOTO/Parameter1/Parameter2/Parameter3;
- 参数1（指定运动区域）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| Pnxx | Designates load port and slot | n is port number.(1 to), xx is slot number.(01 to) |
| ALIGN | Designates aligner |  |
| ALIGN2 | Designates aligner2 |  |
| LLA | Designates load lock A | Slot 1 is targeted |
| LLB | Designates load lock B | Slot 1 is targeted |
| LLC | Designates load lock C | Slot 1 is targeted |
| LLD | Designates load lock D | Slot 1 is targeted |
| BFnxx | Designates buffer station and Slot | n is port number.(1 to), xx is slot number.(01 to) |
- 参数2（指定在运动区域访问的机械臂）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| ARM1 | Designates upper arm |  |
| ARM2 | Designates lower arm |  |
| ARM3 | Designates both upper and lower fingers |  |

（注：单臂机器人无下臂，指定“ARM2”或“ARM3”时返回错误消息“NAK:MSG”；(5+1)臂机器人不支持“ARM3”指定）
- 参数3（指定插入晶圆的运动位置高度或拾取晶圆的高度）：
| Parameter3 | Contents | Remarks |
| --- | --- | --- |
| UP | Height for inserting a wafer |  |
| DOWN | Height for picking up a wafer |  |

#### 3.5.3 WAFSH Sequence
- 功能：对已打开的载具和缓冲端口执行晶圆映射
- 序列：
  1. EC→EFEM：MOV:WAFSH/Parameter;
  2. EFEM→EC：ACK:WAFSH/Parameter;
  3. EFEM→EC：INF:WAFSH/Parameter;
  4. EC→EFEM：ACK:WAFSH/Parameter;
- 参数（不可省略）：
| Parameter | Contents | Remarks |
| --- | --- | --- |
| Pn | Designate load port and slot | n is port number.(1 to) |
| BFn | Designates buffer station | n is port number.(1 to) |


#### 3.5.6 ALIGN Sequence
- 说明：无对准器时忽略此命令
- 功能：对准操作
- 序列（SET）：
  1. EC→EFEM：SET:ALIGN/Parameter1/Parameter2;
  2. EFEM→EC：ACK:ALIGN/Parameter1/Parameter2;
  3. EFEM→EC：INF:ALIGN/Parameter1/Parameter2;
  4. EC→EFEM：ACK:ALIGN/Parameter1/Parameter2;
- 序列（MOV）：
  1. EC→EFEM：MOV:ALIGN/Parameter1/Parameter2;
  2. EFEM→EC：ACK:ALIGN/Parameter1/Parameter2;
  3. EFEM→EC：INF:ALIGN/Parameter1/Parameter2;
  4. EC→EFEM：ACK:ALIGN/Parameter1/Parameter2;
- 参数1（指定对准器）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| ALIGNn | Designates aligner | n is aligner number.(1 to) |
- 参数2（指定对准完成时的缺口停止位置或对准器夹具的动作，“SET”消息时不可省略）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| A***.** | Designates angle | ***.** is angle.(0.00 to 359.99) |
| GRIP | Grip the wafer* | For Vacuum type Aligner, *Is valid only if the spec required |
| RELS | Release the wafer* | For Vacuum type Aligner, *Is valid only if the spec required |

#### 3.5.7 CLAMP Sequence
- 功能：获取夹紧（CLAMP操作）的ON输出、OFF输出或夹紧（CLAMP）状态
- 说明：正常序列中会自动确认夹紧ON/OFF和状态，不建议使用此消息
- 序列（SET）：
  1. EC→EFEM：SET:CLAMP/Parameter1/Parameter2;
  2. EFEM→EC：ACK:CLAMP/Parameter1/Parameter2;
  3. EFEM→EC：INF:CLAMP/Parameter1/Parameter2;
  4. EC→EFEM：ACK:CLAMP/Parameter1/Parameter2;
- 序列（GET）：
  1. EC→EFEM：GET:CLAMP/Parameter1;
  2. EFEM→EC：ACK:CLAMP/Parameter1;
  3. EFEM→EC：INF:CLAMP/Parameter1/Parameter2;
  4. EC→EFEM：ACK:CLAMP/Parameter1/Parameter2;
- 参数1（“SET”和“GET”通用）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| ARM1 | Designates the upper finger |  |
| ARM2 | Designates the lower finger |  |
| ALIGN |  |  |
- 参数2：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| ON | Start chucking | Pressure sensor is ON at the acquisition response |
| OFF | Release chucking | Pressure sensor is OFF at the acquisition response |

#### 3.5.8 LIFT Sequence
- 说明：无升降模块时忽略此命令
- 功能：抬起支撑晶圆的引脚
- 序列：
  1. EC→EFEM：MOV:LIFT/Parameter;
  2. EFEM→EC：ACK:LIFT/Parameter;
  3. EFEM→EC：INF:LIFT/Parameter;
  4. EC→EFEM：ACK:LIFT/Parameter;
- 参数（指定冷却台）：
| Parameter | Contents | Remarks |
| --- | --- | --- |
| ALIGN | Designates aligner. Cooling Stage1 | Pin of cooling stage 1 is lifted |
| ALIGN2 | Designates aligner. Cooling Stage2 | Pin of cooling stage 2 is lifted |

#### 3.5.9 Read ID Sequence
- 说明：无OcrReader模块时忽略此命令
- 功能：通过WID Reader以Normal或T7码读取晶圆ID
- 序列：
  1. EC→EFEM：MOV:READID/Parameter1/Parameter2;
  2. EFEM→EC：ACK:READID/Parameter1/Parameter2;
  3. EFEM→EC：EVT:READID/Parameter1/Parameter2;
  4. EFEM→EC：INF:READID/Parameter1/Parameter2;
  5. EC→EFEM：ACK:READID/Parameter1/Parameter2;
- 参数1（码类型）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| WID | Normal Type Code | Output the waferID in normal code by event |
| T7 | T7 Code | Output the waferID in T7 code by event |
- 参数2（读取器选择）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| OCR1 | Use the OCR1 to read WID | Also the default WID Reader to OCR1 |
| OCR2 | Use the OCR2 to read WID | Also the default WID Reader to OCR2 |

#### 3.5.10 WID Sequence
- 说明：无OcrReader模块时忽略此命令
- 功能：控制对准器转到设定位置，根据设定的任务读取晶圆ID，并根据设定决定是否转回原角度
- 序列：
  1. EC→EFEM：MOV:WID/Parameter1/Parameter2/Parameter3;
  2. EFEM→EC：ACK:WID/Parameter1/Parameter2/Parameter3;
  3. EFEM→EC：INF:WID/Data;
  4. EC→EFEM：ACK:WID/Data;
- 参数1（对准器编号）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| ALIGNn | Designates aligner | n is Aligner number.(1 to), 仅一个对准器时n可省略 |
- 参数2（任务设定）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| WIDRecipe000~399 | Controls how many angles to rotate and specifies which job to use | Parameter2 name and the data can be set in the UI page |
- 参数3（动作选择）：
| Parameter3 | Contents | Remarks |
| --- | --- | --- |
| 0 | No motion |  |
| 1 | Performs alignment | Alignment is executed for the angle designated by "SET:ALIGN/xxx" |
- 数据（读取的晶圆ID）：
| Data | Contents | Remarks |
| --- | --- | --- |
| ******** | Substrate ID character string that is read |  |

#### 3.5.11 MPNT Sequence
- 功能：传输点之间的运动（专用于Load Lock Station）
- 序列：
  1. EC→EFEM：MOV:MPNT/Parameter1/Parameter2/Parameter3;
  2. EFEM→EC：ACK:MPNT/Parameter1/Parameter2/Parameter3;
  3. EFEM→EC：INF:MPNT/Parameter1/Parameter2/Parameter3;
  4. EC→EFEM：ACK:MPNT/Parameter1/Parameter2/Parameter3;
- 参数1（指定运动工位）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| TRSST | Transfer station | LLA/LLB(Other customized work stations) |
- 参数2（指定传输点）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| TRSPNT | Transfer point | G1: Get ready position; GB: Robot moves to the LLA/LLB station, ready for getting wafer; G4: Robot sucks wafer and retracts to the ready position; P1: Put ready position; PB: Robot with a wafer retracts to the ready position, ready for putting wafer; P4: Robot retracts to the ready position |
- 参数3（指定机械臂）：
| Parameter3 | Contents | Remarks |
| --- | --- | --- |
| ARM1 | Designate upper arm | Only upper arm can be used to Get/Put from/to the LLA |

#### 3.5.12 FLIP Sequence
- 功能：传输点之间的运动（专用于Load Lock Station）
- 序列：
  1. EC→EFEM：MOV:FLIP/Parameter1;
  2. EFEM→EC：ACK:FLIP/Parameter1;
  3. EFEM→EC：INF:FLIP/Parameter1;
  4. EC→EFEM：ACK:FLIP/Parameter1;
- 参数1（指定运动动作）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| GRIP | Clamp grip action |  |
| RELS | Clamp release action |  |
| HOME | Turn to home position |  |
| INIT | Init Action |  |
| TURN | Flip from one side to the other side |  |

#### 3.5.13 SPEED Sequence
- 功能：设置机器人速度
- 序列（SET）：
  1. EC→EFEM：SET:SPEED/Parameter1/Parameter2;
  2. EFEM→EC：ACK:SPEED/Parameter1/Parameter2;
  3. EFEM→EC：INF:SPEED/Parameter1/Parameter2;
  4. EC→EFEM：ACK:SPEED/Parameter1/Parameter2;
- 序列（GET）：
  1. EC→EFEM：GET:SPEED/Parameter1;
  2. EFEM→EC：ACK:SPEED/Parameter1;
  3. EFEM→EC：INF:SPEED/Data1;
  4. EC→EFEM：ACK:SPEED/Data1;
- 参数1（指定设置目标）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| ROB | Specified EFEM Robot |  |
| ROB2 | Specified EFEM Robot2 |  |
- 参数2（指定设置参数）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| Speed | Robot speed value for specified robot | 1-100 |
- 数据1（当前机器人速度）：
| Data1 | Contents | Remarks |
| --- | --- | --- |
| Speed | Current speed setting for specified robot | 1-100 |

### System Control Request
#### 3.6.1 HOLD Sequence(Pause)
- 功能：暂停EFEM操作轴（减速并停止）
- 说明：对加载端口操作无效，无参数
- 序列：
  1. EC→EFEM：MOV:HOLD;
  2. EFEM→EC：ACK:HOLD;
  3. EFEM→EC：INF:HOLD;
  4. EC→EFEM：ACK:HOLD;

#### 3.6.2 RESTR Sequence(Resume)
- 功能：重启被“HOLD”消息暂停的操作
- 说明：对加载端口操作无效，无参数
- 序列：
  1. EC→EFEM：MOV:RESTR;
  2. EFEM→EC：ACK:RESTR;

#### 3.6.3 ABORT Sequence
- 功能：中止被“HOLD”消息暂停的操作
- 说明：机械臂伸出时会返回原点后完成操作；对加载端口操作无效，无参数
- 序列：
  1. EC→EFEM：MOV:ABORT;
  2. EFEM→EC：ACK:ABORT;
  3. EFEM→EC：INF:ABORT;
  4. EC→EFEM：ACK:ABORT;

#### 3.6.4 EMS Sequence
- 功能：紧急停止EFEM
- 说明：无法继续或重试，需通过“SETUP Sequence”中的“EFEM initialization”重新初始化
- 序列：
  1. EC→EFEM：MOV:EMS;
  2. EFEM→EC：ACK:EMS;
  3. EFEM→EC：INF:EMS;
  4. EC→EFEM：ACK:EMS;

#### 3.6.5 ERROR Sequence
- 功能：报告EFEM发生的错误
- 序列（GET）：
  1. EC→EFEM：GET:ERROR;
  2. EFEM→EC：ACK:ERROR;
  3. EFEM→EC：INF:ERROR/Parameter1/Parameter2;
  4. EC→EFEM：ACK:ERROR/Parameter1/Parameter2;
- 序列（SET）：
  1. EC→EFEM：SET:ERROR/CLEAR;
  2. EFEM→EC：ACK:ERROR/CLEAR;
  3. EFEM→EC：INF:ERROR/CLEAR;（*1：需要时返回）
- 参数1（错误类型）：
| Parameter1 | Contents | Parameter2(*1) | Recovery process(*2) | maintenance Need of(*3) |
| --- | --- | --- | --- | --- |
| NOTHING | No error |  |  |  |
| VAC | Lack of vacuum source pressure |  | ￮ |  |
| AIR | Lack of positive source pressure |  | ￮ |  |
| STALL | Stall | ￮ ￮ ￮ | ￮ | ￮ |
| LIMIT | Limit | ￮ ￮ ￮ | ￮ | ￮ |
| EMS | Emergency stop | ￮ ￮ ￮ | ￮ | ￮ |
| COMM | Internal communication error | ￮ ￮ ￮ |  | ￮ ￮ |
| VACON | Vacuum chuck ON error | ￮ ￮ ￮ ￮ | ￮ |  |
| VACON2 | Lack of chucking pressure during transfer | ￮ |  | ￮ |  |
| VACOF | Vacuum chuck OFF error | ￮ ￮ ￮ | ￮ | ￮ |
| CLAMPON | Clamp error | ￮ | ￮ |  |  |
| CLAMPOF | Clamp OFF error | ￮ |  |  |  |
| PRTWAF | Wafer protrusion | ￮ |  | ￮ |  |
| CRSWAF | Cross wafer detection | ￮ |  | ￮ |  |
| THICKWAF | Abnormal thickness wafer detection (thick) | ￮ |  | ￮ |  |
| THINWAF | Abnormal thickness wafer detection (thin) | ￮ |  | ￮ |  |
| DBLWAF | Double wafers detection | ￮ |  | ￮ |  |
| BOWWAF | Front down wafer detection | ￮ |  | ￮ |  |
| COMMAND | Robot command error | ￮ ￮ ￮ | ￮ |  |
| PODNG | Carrier placement error | ￮ |  | ￮ |  |
| VAC_S | Vacuum sensor error | ￮ ￮ ￮ |  | ￮ ￮ |
| UNIWIRE | Uniwire error | ￮ |  | ￮ ￮ |
| SAFTY | Pinch sensor reaction | ￮ |  | ￮ |  |
| LOCKNG | Carrier lock disabled | ￮ |  | ￮ ￮ |
| UNLOCKNG | Carrier unlock disabled | ￮ |  | ￮ ￮ |
| L_KEY_OV | Latch key over-rotation | ￮ |  | ￮ ￮ |
| L_KEY_LK | Latch key reverse disabled | ￮ |  | ￮ ￮ |
| L_KEY_UL | Latch key release disabled | ￮ |  | ￮ ￮ |
| MAP_S1 | Mapping sensor ready disabled | ￮ |  | ￮ ￮ |
| MAP_S2 | Mapping sensor return disabled | ￮ |  | ￮ ￮ |
| NONWAF | No wafer on arm | ￮ |  |  |  |
| ALIGNNG | Alignment error | ￮ |  | ￮ |  |
| ORG_NG | No completion of origin search | ￮ |  |  |  |
| HARDWARE | Hardware malfunction | ￮ ￮ ￮ | ￮ |  |
| UNSETUP | Setting data is not set | ￮ ￮ ￮ | ￮ |  |
| SETUPDT_NG | Setting data error | ￮ ￮ ￮ | ￮ |  |
| CONTROLLER | Controller malfunction | ￮ ￮ ￮ | ￮ |  |
| SYSTEM | System (unit) malfunction | ￮ ￮ ￮ | ￮ |  |
| SYSTEM_FFxx | System (unit) malfunction(*4) | ￮ ￮ ￮ | ￮ |  |
| N2 | Lack of N2 source pressure |  |  |  |  |
| PURGE | N2 purge error | ￮ |  | ￮ |  |
| INTERNAL | Internal error | ￮ ￮ ￮ | ￮ |  |
| UNDEFINITION | Undefined error | ￮ ￮ ￮ |  |  |
| E84_TIMEOUTx | E84 timeout(*5) | ￮ |  | ￮ |  |

（*1：Parameter2的1)-3)分别表示错误发生在机器人、加载端口、对准器；*2：错误恢复流程：1.发送“SET:ERROR/CLEAR;”后重发消息继续操作；2.发送“SET:ERROR/CLEAR;”→“MOV:INIT(/Pn);”→“MOV:ORGSH(/Pn);”后继续操作（加载端口相关错误仅恢复加载端口）；3.重新上电（或重启系统程序）；*3：“Need of maintenance”表示可能存在机械问题（如传感器损坏等）；*4：“SYSTEMxx”为机器人相关错误，真空平台除外可忽略）

- 机器人系统错误（SYSTEM_FFxx）：
| Parameter1 | Contents |
| --- | --- |
| SYSTEM_FF01 | No specific route data or malfunction |
| SYSTEM_FF10 | Operation time out |
| SYSTEM_FF11 | Communication time out between PC for robot control and controller |
| SYSTEM_FF12 | Encoder battery error |
| SYSTEM_FF13 | Loss of encoder information |
| SYSTEM_FF20 | No data file of route |
| SYSTEM_FF21 | Serial number in route data is wrong |
| SYSTEM_FF22 | No line for serial number in route data |
| SYSTEM_FF23 | Discrepancy in serial number between route data and teaching data |
| SYSTEM_FF30 | Failure of pre-operation movement at the wrist in the robot |
| SYSTEM_FF83 | Inability of the robot to return origin |
| SYSTEM_FFB0 | Operation malfunction at fan in robot |
| SYSTEM_FFF0 | Alarm at Z-axis driver in the robot |
| SYSTEM_FFFF | Robot control program malfunction |

- E84超时错误：
| Parameter1 | Contents |
| --- | --- |
| E84_TIMEOUT1 | E84 TR_REQ timeout (TP1) |
| E84_TIMEOUT2 | E84 BUSY ON timeout (TP2) |
| E84_TIMEOUT3 | E84 carrier carrying-in timeout (TP3) |
| E84_TIMEOUT4 | E84 carrier carrying-out timeout (TP4) |
| E84_TIMEOUT5 | E84 BUSY OFF timeout (TP5) |
| E84_TIMEOUT7 | E84 VALID OFF timeout (TP7) |

（Timeout Error Number可配置）
- 参数2（错误发生位置）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| ROBOT/ROBOT2 | Robot |  |
| X_AXIS | X-axis |  |
| Z_AXIS | Z-axis |  |
| ROT | Rotation |  |
| ARM1 | Arm 1 |  |
| ARM2 | Arm 2 |  |
| Pn | Load port | n is port number.(1 to) |
| Pn_Y | Y-axis | n is port number.(1 to) |
| Pn_Z | Z-axis | n is port number.(1 to) |
| Pn_MAP | Mapper | n is port number.(1 to) |
| Pn_IOm | RC for I/O | n is port number.(1 to), m is controller number.(1 to) |
| Pn_N2 | N2 | n is port number.(1 to) |
| ALIGN | Aligner | Cooling stage 1 |
| ALIGN2 | Aligner | Cooling stage 2 |
| ALIGN_R | Rotation |  |
| ALIGN_X | X-axis |  |
| ALIGN_Z | Z-axis |  |
| UNDEFINITION | Undefined error |  |

#### 3.6.6 STATE Sequence
- 功能：获取系统状态等信息
- 序列：
  1. EC→EFEM：GET:STATE/Parameter1;
  2. EFEM→EC：ACK:STATE/Parameter1;
  3. EFEM→EC：INF:STATE/Data;
  4. EC→EFEM：ACK:STATE/Data;
- 参数1（不可省略）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| VER | Get GUI version information |  |
| TRACK/TRACK2 | Confirm wafer presence on the arm |  |
- 参数2格式（根据Parameter1变化）：
  1. STATE/VER：查询EFEM控制软件版本，格式为“Ver主版本.次版本.修订版本.构建号(日期)”，示例：INF:STATE/VER/54.0.0.1(2022-5-30);
  2. STATE/TRACK：ASCII码表示晶圆存在状态，1=上臂、2=下臂、3=对准器，值为“?”（存在不确定）、“0”（无晶圆）、“1”（有晶圆）

#### 3.6.7 SIGOUT Sequence
- 功能：更改信号塔、加载端口指示灯等信号的输出状态
- 序列：
  1. EC→EFEM：SET:SIGOUT/Parameter1/Parameter2/Parameter3;
  2. EFEM→EC：ACK:SIGOUT/Parameter1/Parameter2/Parameter3;
  3. EFEM→EC：INF:SIGOUT/Parameter1/Parameter2/Parameter3;
  4. EC→EFEM：ACK:SIGOUT/Parameter1/Parameter2/Parameter3;
- 参数1（指定加载端口n或信号塔）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| STOWER | Signal tower |  |
| Pn | Designate load port n |  |
- 参数2（指定目标信号）：
  - Parameter1=STOWER：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| RED | Red |  |
| YELLOW | Yellow |  |
| GREEN | Green |  |
| BLUE | Blue |  |
| BUZZER1 | Continuous buzzer sound |  |
| BUZZER2 | Intermittent buzzer sound |  |
  - Parameter1=Pn（Open Carrier无指示灯）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| LOAD | LOAD indicator |  |
| UNLOAD | UNLOAD indicator |  |
| MANUAL | MANUAL indicator |  |
| ACCESS | ACCESS SW indicator |  |
| AUTO | AUTO indicator |  |
- 参数3（指定输出信号状态）：
| Parameter3 | Contents | Remarks |
| --- | --- | --- |
| ON | Light is on |  |
| OFF | Light is off |  |
| BLINK | Flashes | Buzzer cannot be designated |


#### 3.6.8 SIGSTAT Sequence
- 功能：获取I/O信号的输入输出状态
- 序列：
  1. EC→EFEM：`GET:SIGSTAT/Parameter;`
  2. EFEM→EC：`ACK:SIGSTAT/Parameter;`
  3. EFEM→EC：`INF:SIGSTAT/Parameter/Data1/Data2;`
  4. EC→EFEM：`ACK:SIGSTAT/Parameter/Data1/Data2;`
  5. EFEM→EC：`EVT:SIGSTAT/Parameter/Data1/Data2;`（事件响应，可选）

## 核心参数说明
| 参数 | 内容 | 备注 |
| --- | --- | --- |
| Parameter | 指定获取目标 | 可选`SYSTEM`（系统I/O）或`Pn`（加载端口n，n为端口号1~） |
| Data1 | 输入信号状态 | 8位十六进制格式，对应不同信号的ON/OFF状态 |
| Data2 | 输出信号状态 | 8位十六进制格式，对应不同信号的ON/OFF状态 |

## Data1（输入信号状态）
### 当Parameter=SYSTEM（系统I/O）
| 位（Bit） | 输入信号名称 | 信号ON含义 | 信号OFF含义 | 初始值 |
| --- | --- | --- | --- | --- |
| 0 | System Sensor Vacuum/Air Pressure for Robot1 | 正常 | 异常 | OFF |
| 1 | System Sensor Vacuum Error For LoadPort | 正常 | 异常 | OFF |
| 2 | System Sensor Air Pressure for Ionizor | 正常 | 异常 | OFF |
| 3 | System Sensor Air Pressure for Loadport | 正常 | 异常 | OFF |
| 4 | Differential pressure sensor setting 1 | 正常 | 异常 | OFF |
| 5 | Differential pressure sensor setting 2 | 正常 | 异常 | OFF |
| 6 | FFU alarm | 正常 | 异常 | OFF |
| 7 | Ionizer alarm | 正常 | 异常 | OFF |
| 8 | Mode switch | RUN模式 | Maintence模式 | OFF |
| 9 | Drive power | 正常 | 异常 | OFF |
| 10 | Door switch | 门关闭 | 门打开 | OFF |
| 11 | Light Curtain | 正常 | 异常 | OFF |
| 12 | System Sensor Vacuum/Air Pressure for PreAligner（若配备） | 正常 | 异常 | OFF |
| 13 | System Sensor Vacuum/Air Pressure for PreAligner2（若配备） | 正常 | 异常 | OFF |
| 14 | 预留 | - | - | OFF |
| 15 | 预留 | - | - | OFF |
| 16 | EFEMPowerOn* | 正常 | 异常 | OFF |
| 17 | 预留 | - | - | OFF |
| 18 | 预留 | - | - | OFF |
| 19 | 预留 | - | - | OFF |
| 20 | Sensor Wafer Protrude for BF1（若配备） | 正常 | 异常 | OFF |
| 21 | Sensor Wafer Protrude for BF2（若配备） | 正常 | 异常 | OFF |
| 22 | Sensor Wafer Protrude for BF3（若配备） | 正常 | 异常 | OFF |
| 23 | Sensor Wafer Protrude for BF4（若配备） | 正常 | 异常 | OFF |
| 24 | 预留 | - | - | OFF |
| 25 | 预留 | - | - | OFF |
| 26 | 预留 | - | - | OFF |
| 27 | 预留 | - | - | OFF |
| 28 | System Sensor Vacuum/Air Pressure for Robot2 | 正常 | 异常 | OFF |
| 29 | 预留 | - | - | OFF |
| 30 | 预留 | - | - | OFF |
| 31 | 预留 | - | - | OFF |

### 当Parameter=Pn（加载端口n）
| 位（Bit） | 输入信号名称 | 信号ON含义 | 信号OFF含义 | 初始值 |
| --- | --- | --- | --- | --- |
| 0 | PLACEMENT | 放置正确 | 放置不当/未放置 | OFF |
| 1 | PRESENTCE | 载具存在 | 载具不存在 | OFF |
| 2 | ACCESS SW | 被按压 | 未被按压 | OFF |
| 3 | CLAMP | 已锁定 | 未锁定 | OFF |
| 4 | DOCK/UNDOCK | 已对接 | 未对接 | OFF |
| 5 | DOOR | 门打开 | 门关闭 | OFF |
| 6 | LATCH | 未锁定 | 已锁定 | OFF |
| 7 | 预留 | - | - | OFF |
| 8 | Info Pad A | 被按压 | 未被按压 | OFF |
| 9 | Info Pad B | 被按压 | 未被按压 | OFF |
| 10 | Info Pad C | 被按压 | 未被按压 | OFF |
| 11 | Info Pad D | 被按压 | 未被按压 | OFF |
| 12 | 预留 | - | - | OFF |
| 13 | 预留 | - | - | OFF |
| 14 | 预留 | - | - | OFF |
| 15 | 预留 | - | - | OFF |
| 16 | N2 Purge | 正在吹扫 | 未吹扫 | OFF |
| 17 | 预留 | - | - | OFF |
| 18 | 预留 | - | - | OFF |
| 19 | 预留 | - | - | OFF |
| 20 | 预留 | - | - | OFF |
| 21 | 预留 | - | - | OFF |
| 22 | 预留 | - | - | OFF |
| 23 | 预留 | - | - | OFF |
| 24 | VALID (E84) | ON | OFF | OFF |
| 25 | CS_0 (E84) | ON | OFF | OFF |
| 26 | CS_1 (E84) | ON | OFF | OFF |
| 27 | TR_REQ (E84) | ON | OFF | OFF |
| 28 | BUSY (E84) | ON | OFF | OFF |
| 29 | COMPT (E84) | ON | OFF | OFF |
| 30 | CONT (E84) | ON | OFF | OFF |
| 31 | 预留 | - | - | OFF |

## Data2（输出信号状态）
### 当Parameter=SYSTEM（系统I/O）
| 位（Bit） | 输出信号名称 | 信号ON含义 | 信号OFF含义 | 初始值 |
| --- | --- | --- | --- | --- |
| 0 | Signal tower RED | 红灯亮 | 红灯灭 | OFF |
| 1 | Signal tower YELLOW | 黄灯亮 | 黄灯灭 | OFF |
| 2 | Signal tower GREEN | 绿灯亮 | 绿灯灭 | OFF |
| 3 | Signal tower BLUE | 蓝灯亮 | 蓝灯灭 | OFF |
| 4 | Signal tower WHITE | 白灯亮 | 白灯灭 | OFF |
| 5 | Signal tower RED Flashes | 红灯闪烁 | 红灯灭 | OFF |
| 6 | Signal tower YELLOW Flashes | 黄灯闪烁 | 黄灯灭 | OFF |
| 7 | Signal tower GREEN Flashes | 绿灯闪烁 | 绿灯灭 | OFF |
| 8 | Signal tower BLUE Flashes | 蓝灯闪烁 | 蓝灯灭 | OFF |
| 9 | Signal tower WHITE Flashes | 白灯闪烁 | 白灯灭 | OFF |
| 10 | Signal tower BUZZER1（持续蜂鸣） | 蜂鸣开启 | 蜂鸣关闭 | OFF |
| 11 | Signal tower BUZZER2（间歇蜂鸣） | 蜂鸣开启 | 蜂鸣关闭 | OFF |
| 12~31 | 预留 | - | - | OFF |

### 当Parameter=Pn（加载端口n）
| 位（Bit） | 输出信号名称 | 信号ON含义 | 信号OFF含义 | 初始值 |
| --- | --- | --- | --- | --- |
| 0 | PRESENTCE | 指示灯亮/闪烁 | 指示灯灭 | OFF |
| 1 | PLACEMENT | 指示灯亮/闪烁 | 指示灯灭 | OFF |
| 2 | LOAD | 指示灯亮/闪烁 | 指示灯灭 | OFF |
| 3 | UNLOAD | 指示灯亮/闪烁 | 指示灯灭 | OFF |
| 4 | MANUAL MODE | 指示灯亮/闪烁 | 指示灯灭 | OFF |
| 5 | ERROR | 指示灯亮/闪烁 | 指示灯灭 | OFF |
| 6 | 预留 | - | - | OFF |
| 7 | DOCK/UNDOCK | 已对接 | 未对接 | OFF |
| 8 | ACCESS SW | 指示灯亮/闪烁 | 指示灯灭 | OFF |
| 9~23 | 预留 | - | - | OFF |
| 24 | L_REQ (E84) | ON | OFF | OFF |
| 25 | U_REQ (E84) | ON | OFF | OFF |
| 26 | 预留（E84） | ON | OFF | OFF |
| 27 | READY (E84) | ON | OFF | OFF |
| 28 | 预留（E84） | ON | OFF | OFF |
| 29 | 预留（E84） | ON | OFF | OFF |
| 30 | HO_AVBL (E84) | ON | OFF | OFF |
| 31 | ES (E84) | ON | OFF | OFF |


### 3.6.9 EVENT Sequence
- 功能：设置事件通知功能或获取当前设置状态
- 序列（SET）：
  1. EC→EFEM：SET:EVENT/Parameter1/Parameter2;
  2. EFEM→EC：ACK:EVENT/Parameter1/Parameter2;
  3. EFEM→EC：INF:EVENT/Parameter1/Parameter2;
  4. EC→EFEM：ACK:EVENT/Parameter1/Parameter2;
- 序列（GET）：
  1. EC→EFEM：GET:EVENT/Parameter1;
  2. EFEM→EC：ACK:EVENT/Parameter1;
  3. EFEM→EC：INF:EVENT/Parameter1/Parameter2;
  4. EC→EFEM：ACK:EVENT/Parameter1/Parameter2;
- 参数1（目标事件）：
| Parameter1 | Contents |
| --- | --- |
| ALL | 所有事件（GET不可指定） |
| MAPDT | 映射结果事件 |
| TRANSREQ | E84自动传输启动事件 |
| CSTID | 载具ID获取事件 |
| SYSTEM | 系统I/O更新事件 |
| PORT | 端口I/O更新事件 |
| PRS | 压力传感器测量值更新事件 |
| FFU | FFU转速更新事件 |
| LFPRS | LF压力传感器测量值更新事件 |
| EFEMPRS | EFEM压力传感器测量值更新事件 |
- 参数2（设置值/当前状态）：
| Parameter2 | Contents |
| --- | --- |
| ON | 事件启用 |
| OFF | 事件禁用 |

### 3.6.10 CSTID Sequence
- 功能：读取指定端口上载具的载具ID
- 序列（GET）：
  1. EC→EFEM：GET:CSTID/Parameter1;
  2. EFEM→EC：ACK:CSTID/Parameter1;
  3. EFEM→EC：INF:CSTID/Parameter1/Parameter2;
  4. EC→EFEM：ACK:CSTID/Parameter1/Parameter2;
  5. EFEM→EC：EVT:CSTID/Parameter1/Parameter2;
- 序列（SET）：
  1. EC→EFEM：SET:CSTID/Parameter1/Parameter2;
  2. EFEM→EC：ACK:CSTID/Parameter1/Parameter2;
  3. EFEM→EC：INF:CSTID/Parameter1/Parameter2;
  4. EC→EFEM：ACK:CSTID/Parameter1/Parameter2;
  5. EFEM→EC：EVT:CSTID/Parameter1/Parameter2;
- 参数1（目标端口）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| Pn | 指定加载端口n | n为端口号（1至...） |
- 参数2（读取结果/设置的ID）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| ***…*** | 读取到的载具ID | |
| NOREAD | 读取失败 | |

### 3.6.11 MAPDT Sequence
- 功能：获取载具内晶圆状态
- 序列：
  1. EC→EFEM：GET:MAPDT/Parameter;
  2. EFEM→EC：ACK:MAPDT/Parameter;
  3. EFEM→EC：INF:MAPDT/Parameter/Data;
  4. EC→EFEM：ACK:MAPDT/Parameter/Data;
  5. EFEM→EC：EVT:MAPDT/Parameter/Data;
- 参数（获取目标）：
| Parameter | Contents | Remarks |
| --- | --- | --- |
| Pn | 指定加载端口n | n为端口号（1至...） |
| BFn | 指定缓冲站n | n为站号（1至...） |
- 数据（晶圆状态报告）：
| Data | Contents | Remarks |
| --- | --- | --- |
| 0 | 无晶圆 | 从最底部槽位（左）到最顶部槽位（右） |
| 1 | 正常晶圆 | |
| 2 | 异常厚度晶圆（厚） | |
| 3 | 跨槽晶圆 | |
| 4 | 弯曲晶圆 | |
| 7 | 双晶圆 | |
| 8 | 薄晶圆 | |
| 9 | 其他 | |

## 3.7 Device Status And Control Request
### 3.7.1 STATE Sequence
- 功能：获取指定设备的状态
- 序列：
  1. EC→EFEM：GET:STATE/Parameter1;
  2. EFEM→EC：ACK:STATE/Parameter1;
  3. EFEM→EC：INF:STATE/Parameter1/Parameter2;
  4. EC→EFEM：ACK:STATE/Parameter1/Parameter2;
- 参数1（不可省略）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| ROB | 获取气动机器人状态 | |
| ROB2 | 获取气动机器人2状态 | |
| ROBPOS | 获取气动机器人位置 | |
| ROB2POS | 获取气动机器人2位置 | |
| INTERLOCK | 获取气动机器人联锁状态 | |
| INTERLOCK2 | 获取气动机器人2联锁状态 | |
| FFU | 获取FFU转速 | |
| DIFF | 获取压差数值 | |
| EFEMPRS | 获取EFEM压力值 | |
| TEMPHUMI | 获取温度湿度 | |
- 参数2（格式随Parameter1变化）：
| Parameter1 | Parameter2 | Remarks |
| --- | --- | --- |
| ROB/ROB2 | IDLE/ERROR/BUSY/UNKNOWN之一 | |
| ROBPOS/ROB2POS | 旋转角、X轴、Y轴、Z轴、EX轴 | 单位x0.001mm |
| FFU | RPM1,RPM2,RPM3（设备断开时返回‘DISCONNECT’） | 单位：rpm |
| INTERLOCK/INTERLOCK2 | Data1（8位二进制信号状态） | Data1为8位二进制信号状态 |
| DIFF | Value1/Mode1(AUTO/MANUAL), Value2/Mode2(AUTO/MANUAL)（设备断开时返回‘DISCONNECT’） | 单位：Pa |
| EFEMPRS | 压力值（设备断开时返回‘DISCONNECT’） | 单位：Pa |
| TEMPHUMI | 出口温度/EFEM温度/EFEM湿度 | 单位：℃/℃/% |

### 3.7.2 Device Control Sequence
- 功能：为指定设备设置值
- 序列：
  1. EC→EFEM：MOV:DEVICE/Parameter1/Parameter2;
  2. EFEM→EC：ACK:DEVICE/Parameter1/Parameter2;
  3. EFEM→EC：INF:DEVICE/Parameter1/Parameter2;
  4. EC→EFEM：ACK:DEVICE/Parameter1/Parameter2;
- 参数1（不可省略）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| FFU | 设置FFU转速 | |
| FFU2 | 设置FFU2转速 | |
| FFU3 | 设置FFU3转速 | |
| DIFF | 设置压差（自动控制FFU转速） | |
- 参数2（格式随Parameter1变化）：
| Parameter1 | Parameter2 | Remarks |
| --- | --- | --- |
| FFU/FFU2/FFU3 | FFU转速值 | 范围0-1440 |
| DIFF | 压力值 | 单位：Pa |

## 3.8 E84 Control Request
### 3.8.1 MODE Sequence
- 功能：更改E84自动传输设置或获取当前控制状态
- 序列（SET）：
  1. EC→EFEM：SET:MODE/Parameter1/Parameter2;
  2. EFEM→EC：ACK:MODE/Parameter1/Parameter2;
  3. EFEM→EC：INF:MODE/Parameter1/Parameter2;
  4. EC→EFEM：ACK:MODE/Parameter1/Parameter2;
- 序列（GET）：
  1. EC→EFEM：GET:MODE/Parameter1;
  2. EFEM→EC：ACK:MODE/Parameter1;
  3. EFEM→EC：INF:MODE/Parameter1/Parameter2;
  4. EC→EFEM：ACK:MODE/Parameter1/Parameter2;
- 参数1（目标端口）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| ALL | 所有端口批量设置 | |
| Pn | 指定加载端口n | n为端口号（1至...） |
| SYSTEM | 获取系统控制模式 | *1 仅适用于“GET” |
- 参数2（控制方式/当前状态）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| AUTO | 自动执行E84序列 | |
| MANUAL | 仅通过TRANSREQ消息控制E84序列 | |

### 3.8.2 TRANSREQ Sequence
- 功能：请求E84自动传输或获取每个端口的当前请求状态
- 序列（MOV）：
  1. EC→EFEM：MOV:TRANSREQ/Parameter1/Parameter2;
  2. EFEM→EC：ACK:TRANSREQ/Parameter1/Parameter2;
  3. EFEM→EC：INF:TRANSREQ/Parameter1/Parameter2;
  4. EC→EFEM：ACK:TRANSREQ/Parameter1/Parameter2;
  5. EFEM→EC：EVT:TRANSREQ/Parameter1/Parameter2;
- 序列（GET）：
  1. EC→EFEM：GET:TRANSREQ/Parameter1;
  2. EFEM→EC：ACK:TRANSREQ/Parameter1;
  3. EFEM→EC：INF:TRANSREQ/Parameter1/Parameter2;
  4. EC→EFEM：ACK:TRANSREQ/Parameter1/Parameter2;
  5. EFEM→EC：EVT:TRANSREQ/Parameter1/Parameter2;
- 参数1（目标端口）：
| Parameter1 | Contents | Remarks |
| --- | --- | --- |
| Pn | 指定加载端口n | n为端口号（1至...） |
- 参数2（请求类型/当前状态）：
| Parameter2 | Contents | Remarks |
| --- | --- | --- |
| LOAD | 请求自动搬入 | |
| UNLOAD | 请求自动搬出 | |
| STOP | 取消自动搬入/搬出 | |

