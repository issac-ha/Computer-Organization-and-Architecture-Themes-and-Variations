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
| 微体系结构 | microarchitecture | 一种 ISA 的实现方式，关注处理器内部设计（Cache、流水线） |
| 系统体系结构 | system architecture | 关注含处理器、存储器、总线、外设的整个系统如何组织 |
| 寄存器 | register | CPU 内存放一个数据单位或一个字的存储单元，按位数描述 |
| 机器码 | machine code | 二进制 0/1 串，每种计算机只认自己的一套 |
| 汇编语言 | assembly language | 人类可读的机器码，如 `ADD R0, TIME` |
| 时钟 | clock | 产生等间隔脉冲给计算机内所有事件定序，f = 1/T |
| 同步 / 异步事件 | synchronous / asynchronous event | 由时钟触发 / 任何时刻都可能发生 |
| 摩尔定律 | Moore's law | 集成电路集成度约每 18 个月翻一番，属经验观察 |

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

## 第 4 章

| 中文 | 英文 | 说明 |
| --- | --- | --- |
| 绑定 | binding | 把变量名与存储位置关联起来的过程 |
| 作用域 | scope | 变量在程序内可见或可访问的范围 |
| 激活记录 | activation record | 一次过程调用所需的全部信息，也叫帧 |
| 栈帧 | stack frame / SF | 栈顶那块临时存储区，存放参数、局部变量、旧 FP、返回地址 |
| 帧指针 | FP (frame pointer) | 指向当前栈帧的底，过程内固定不变；ARM 约定 r11 |
| 动态分配 | dynamic allocation | 运行时分配存储，允许递归；静态分配则不允许 |
| 传值 | call-by-value | 传递参数值的拷贝，过程内修改不影响调用者 |
| 传引用 | call-by-reference | 传递参数地址，过程内修改影响调用者 |
| 过程调用标准 | APCS | ARM 的寄存器使用与传参约定，C 编译器遵循 |
| 分体寄存器 | banked register | 每个特权模式下私有的一份 r13/r14（FIQ 还有 r8–r12） |
| 保存程序状态寄存器 | SPSR | 异常发生时保存当前 CPSR 的副本 |
| 异常向量表 | exception vector table | 每种异常对应的入口地址表，ARM 从 0x00000000 起 |
| 双精度移位 | double-precision shift | 跨两个寄存器连续移位，用于多精度运算（IA32 的 shld/shrd） |
| 位字段 | bit field | 任意长度的位串，用宽度和偏移定义 |
| 存储器间接寻址 | memory indirect addressing | 寄存器指向存储器中的指针，再间接访问操作数 |
| 前变址 / 后变址 | pre-indexed / post-indexed | 索引在第一次寻址时用 / 在第二次寻址时用 |
| 压缩指令编码 | Thumb / MIPS16 | 16 位压缩指令换代码密度 |
| 变长指令 | variable-length instruction | 指令字长按操作数需要变化，节省存储但难取指译码 |

## 第 5 章

| 中文 | 英文 | 说明 |
| --- | --- | --- |
| 短向量操作 | short vector operation | 对一组少量数据元素做同样的简单运算 |
| 单指令多数据 | SIMD | 一条指令并行处理多个数据元素 |
| 有损压缩 | lossy compression | 允许丢弃人感知不到的信息以大幅压缩 |
| 离散余弦变换 | DCT | JPEG/MP3 把空域（时域）转换到频域的变换 |
| 心理声学编码 | psychoacoustic coding | 利用掩蔽效应删除听不出来的声音成分 |
| 乘累加 | MAC (multiply-accumulate) | 一次完成乘法与累加，DSP 与 SIMD 的核心操作 |
| 哈佛结构 | Harvard architecture | 指令与数据分开存放、可并行访问 |
| 饱和运算 | saturation arithmetic | 溢出时取上限/下限而不回绕 |
| 封装运算 | wraparound | 溢出时从最大值回滚到最小值 |
| 掩码 | mask | 全 1/全 0 的比较结果，用于实现无分支选择 |
| 寄存器别名 | register alias | 同一物理寄存器两个名字，如 MMX 复用浮点寄存器 |
| 色度键控 | chroma keying | 按颜色抠图合成两幅图像，用掩码无分支实现 |
| 裁剪 | clipping | 把值限制在 [low, high] 内 |

## 第 6 章

| 中文 | 英文 | 说明 |
| --- | --- | --- |
| 映射只读存储器 | mapping ROM | 把机器指令操作码翻译为微程序入口地址的查找表 |
| 控制存储器 | control store | 存放微指令的 ROM |
| 微指令 | microinstruction | 一组控制信号的编码，含控制字段、下条地址、条件选择 |
| 微操作 | micro-operation | 硬件原语动作，如把某寄存器放到某条总线上 |
| 水平编码 / 垂直编码 | horizontal / vertical encoding | 每位直接控制一门 / 用字段加译码器选择 |
| 毫微程序设计 | nanoprogramming | 控制存储器存指针、微指令另存一处，压缩微代码 |
| 直通处理器 | flow-through processor | 单周期 RISC，指令从 PC 一路流到数据存储器 |
| 多端口寄存器文件 | multiport register file | 可同时读两个源、写一个目的的寄存器阵列 |
| 流水线 | pipeline | 把指令执行拆成多级重叠执行的实现技术 |
| 加速比 | speedup ratio | 流水线与非流水线执行时间之比，上界为级数 n |
| 冒险 | hazard | 阻碍流水线连续执行的相关性冲突 |
| 结构冒险 | structure hazard | 两个事件同时请求同一资源 |
| 数据冒险 | data hazard | 依赖仍在流水线中的前一条指令的结果 |
| 控制冒险 | control hazard | 分支转移成功导致已取指令全部作废 |
| 气泡 / 暂停 | bubble / stall | 流水线中被作废或冻结的空拍 |
| 内部定向 | internal forwarding | 把 ALU 输出直接送给下一条指令，绕过寄存器文件 |
| 延迟分支 | delayed branch | 分支后那条指令总被执行，用来填掉一拍开销 |
| 分支开销 | branch penalty | 因分支产生的额外时钟周期数 |
| 分支预测 | branch prediction | 在分支结果确定前猜测走向 |
| 分支目标缓冲 | BTB (branch target buffer) | 缓存分支地址、预测位与目标地址的硬件结构 |
| 饱和计数器 | saturating counter | 两位分支预测状态机，单次错误不改判 |
| 两级分支预测 | two-level branch prediction | 用分支历史索引状态机表，两级分别管位置与模式 |
| 分支模式历史 | BPH | 记录最近若干次分支结果的移位寄存器，即路径签名 |
| gshare | gshare | 用异或把 PC 低位与全局历史合成 PHT 索引 |
