# 术语表

按章归类，中英对照。新术语在讲义里第一次出现时同步补到这里。

## 第 1 章

| 中文 | 英文 | 说明 |
| --- | --- | --- |
| 中央处理单元 | CPU (central processing unit) | 负责取指并执行程序的部件 |
| 微处理器 | microprocessor | 做在单块芯片上的 CPU |
| 微机 | microcomputer | 以微处理器为核心的整机 |
| 主存 | main store / main memory | 存放当前运行的程序与数据的存储器 |
| 辅存 | backing store | 磁盘、光盘等大容量低价存储 |
| 高速缓存 | Cache | 存放常用数据的高速专用存储器 |
| 总线 | bus | 连接各子系统、传送数据的公共通路 |
| 系统总线 | system bus | 连接 CPU、Cache、主存的主干通路 |
| 扩展总线 | expansion bus | 连接外设接口的次级通路 |
| 图灵完备 | Turing complete | 能模拟图灵机的计算模型，可解问题集合相同 |
| 存储程序计算机 | stored-program computer | 指令与数据同存于存储器、顺序执行的计算机 |
| 体系结构 | architecture | 程序员看到的抽象视图，即 ISA |
| 组成 | organization | 体系结构的具体实现方式，即微体系结构 |
| 摩尔定律 | Moore's law | 集成电路上晶体管数量约每两年翻一番 |

## 第 2 章（待补充）

| 中文 | 英文 | 说明 |
| --- | --- | --- |
| 位模式 | bit pattern | 一串二进制位，含义由解释规则赋予 |
| 位置记数法 | positional notation | 每一位的权由位置决定的记数方式 |
| 二进制补码 | two's complement | 现代机器统一的整数表示，零唯一、加减统一 |
| 符号及值表示法 | sign-and-magnitude | 最高位为符号位、其余为数值的表示法 |
| IEEE 浮点数 | IEEE floating point | 由符号、阶码、尾数构成的实数表示标准 |

## 第 3–5 章（待补充）

| 中文 | 英文 | 说明 |
| --- | --- | --- |
| 指令集体系结构 | ISA (instruction set architecture) | 软硬件之间的契约 |
| 寻址方式 | addressing mode | 指令中操作数地址的给出方式 |
| 指令格式 | instruction format | 指令中操作码与操作数地址的字段划分 |
| 加载/存储指令 | load / store instruction | 访问存储器的唯一入口，RISC 的标志性设计 |
| 链接寄存器 | link register | 保存子程序返回地址的寄存器 |
| 栈 | stack | 后进先出的存储区，用于保存返回地址与局部数据 |
| 端序 | endianness | 多字节数据在存储器中的字节排列顺序 |

## 第 6 章（待补充）

| 中文 | 英文 | 说明 |
| --- | --- | --- |
| 数据通路 | datapath | 处理器内部传送与处理数据的部件集合 |
| 微程序 | microprogram | 把控制信号组织成微指令序列的控制方式 |
| 硬布线控制 | hardwired control | 用组合逻辑直接产生控制信号的方式 |
| 流水线 | pipeline | 把指令执行拆成多级重叠执行的实现技术 |
| 冒险 | hazard | 阻碍流水线连续执行的相关性冲突 |
| 分支预测 | branch prediction | 在分支结果确定前猜测走向的技术 |
| 分支目标缓冲 | branch target buffer | 缓存分支目标地址与历史信息的硬件结构 |
