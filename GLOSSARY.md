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

## 第 3 章

| 中文 | 英文 | 说明 |
| --- | --- | --- |
| 指令集体系结构 | ISA (instruction set architecture) | 软硬件之间的契约，由寄存器集、寻址方式、指令格式组成 |
| 程序计数器 | PC (program counter) | 保存下一条指令地址；ARM 中 PC = 当前指令地址 + 8 |
| 指令寄存器 | IR (instruction register) | 存放当前正在执行的指令，程序员不可见 |
| 存储器地址/数据寄存器 | MAR / MBR | 访存地址与数据的中转，程序员不可见 |
| 条件码寄存器 | CCR / CPSR | 保存 Z/N/C/V 状态位；ARM 叫 CPSR |
| 链接寄存器 | LR (link register) | ARM 的 r14，存子程序返回地址 |
| 流控制 | flow control | 改变指令顺序执行的机制：分支、调用、返回、中断 |
| 条件执行 | conditional execution | ARM 每条指令可带条件，条件假则当空操作 |
| 立即数寻址 | immediate / literal addressing | 操作数在指令里，是常量 |
| 直接寻址 | direct / absolute addressing | 操作数地址在指令里；ARM 不支持 |
| 寄存器间接寻址 | register indirect addressing | 指令给出指向操作数的寄存器（指针） |
| 前索引 | pre-indexed | 访问前把偏移加到基址；带 ! 则写回 |
| 后索引 | post-indexed | 先按基址访问，再更新基址 |
| PC 相对寻址 | PC-relative addressing | 以 PC 为基址，代码可重定位 |
| 桶形移位器 | barrel shifter | 组合逻辑实现移位，不增加时钟周期 |
| 分支并链接 | BL (branch with link) | 跳转并把返回地址存入 LR |
| 叶子程序 | leaf routine | 不调用其他子程序的子程序，可用 LR 直接返回 |
| 端格式 | endianness | 字内字节顺序：大端（高字节在低地址）/ 小端 |
| 对齐 | alignment | 数据地址必须是其大小的整数倍 |
| 符号扩展 | sign extension | 把小位宽有符号数扩展到更宽，保持值不变 |
| 块移动指令 | STM / LDM | 一条指令在寄存器组与存储器间搬运数据 |
| 满下降栈 | FD (full descending) | SP 指向栈顶元素、向低地址生长；本书采用 |
| 栈指针 | SP (stack pointer) | ARM 的 r13，指向栈顶邻域 |

## 第 4–5 章（待补充）

| 中文 | 英文 | 说明 |
| --- | --- | --- |
| 栈帧 | stack frame | 子程序调用时在栈上分配的工作区 |
| 压缩指令编码 | Thumb / MIPS16 | 16 位压缩指令换代码密度 |
| 向量处理 | SIMD | 单指令多数据，数据并行 |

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
