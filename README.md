# ARC-loTDK-alcohol-Sensor
基于ARC loTDK开发板的嵌入式大作业，最终目标是用酒精浓度传感器感知酒精蒸汽的浓度，然后在ARC芯片处理后显示在OLED屏幕上

[**简要介绍**](https://cyberangel4869.github.io/ARC-loTDK-alcohol-Sensor/嵌入式项目展示.html)

[**视频演示**](https://www.bilibili.com/video/BV1ATHV6aENH/?spm_id_from=333.788.videopod.episodes&vd_source=657b74b5e51daef63bd8750b872d23af)
## 硬件资源
### MQ-3酒精浓度传感器
##### 驱动方式：ADC直接读取输出电压
* 软件上只需要配置一路ADC外加一个定时器
* 查询MQ-3的传感器手册并线性拟合输出电压和酒精浓度的函数

$$
log_{10}(PPM)=\frac{log_{10}(R_s/R_0)-b}{m},b=0.25,m=-0.66
$$

### 0.96寸OLED屏幕
##### 驱动方式：硬件I2C总线
* 移植开源的U8G2驱动库，将arduino框架下的I2C库函数替换为ARC的硬件I2C函数
* 
## 工具链搭建
### 工具链框架

本项目采用embARC OSP和ARC GNU工具链
* embARC OSP构建软件平台的框架和项目文件的框架，并负责调用其他工具链
* ARC GNU专门用于编译嵌入式代码和调试
* Digilent Adept Runtime用于驱动IoTDK板载的JTAG芯片，实现程序烧录和调试的功能
### 工具链搭建

[工具链搭建指南](./Tools&Drivers/README.md)

## 项目说明

### 文件结构

embARC OSP工具链的库函数和板级宏定义分散在整个工具根目录下的各个文件夹中，为了保证该项目的Cmake文件可以正确的识别并编译库函数头文件，必须保证文件结构的完整性.本仓库的所有文件都应该放在`embarc_osp/application`中

```bash
embarc_osp/application/alcohonSensor/
├── lib							#u8g2库函数
│   ├── mui.c
│   ├── mui.h
│   ├── mui_u8g2.c
│   ├── mui_u8g2.h
│   ├── u8g2_xxx.c
│   ├── u8x8_xxx.c
│   └── u8g2_hal_rmbarc.h		#u8g2硬件抽象层回调函数
├── makefile					#构建脚本
├── obj_iotdk_10				#编译后输出的文件
│   └── gnu_arcem9d
│       ├── alcoholSensor_gnu_arcem9d.bin		#程序的二进制机器码文件
│       ├── alcoholSensor_gnu_arcem9d.elf		#可执行可链接文件，用于调试
│       ├── alcoholSensor_gnu_arcem9d.map		#内存映射文件
│       ├── **									#中间文件和库函数文件编译结果
│       └── **
├── openocd.log
├── README.md
└── src
│   ├── INA226_i2c.h							#INA226驱动函数库
    └── main.c									#主程序
```

### OpenOCD相关配置文件修改

OpenOCD在程序烧录中承担与板载芯片建立JTAG协议链接，响应GDB的load指令，并将ELF分段写入ARC芯片指定地址的关键作用。较新版本的ARC GNU工具的文件结构发生改变，embARC OSP的配置文件中却还在用旧路径调用OpenOCD，这会使程序下载因无法调用OpenOCD组件而失败

相关配置代码位于`embarc_osp/options/debug.mk`配置文件中，代码如下

```makefile

ifeq ($(VALID_JTAG), usb)
DBG_HW_FLAGS += -ex "target remote | openocd --pipe $(OPENOCD_OPTIONS)" -ex "load"
endif
```
问题根源在于 debug.mk 引用了一个 `OPENOCD_OPTIONS` 变量，该变量定义在 `toolchain_gnu.mk` 中，依然沿用旧的路径，路径多出了 `bin/`;而`debug.mk`中的路径变量`DBG_HW_FLAGS`被用于合成调用OpenOCD的指令，它的错误会让所有相关指令都因找不到文件而报错，进而使得烧录程序崩溃退出
```makefile
OPENOCD_EXECUTABLE_ROOT = $(dir $(shell $(WHICH) openocd))   # → .../bin/
OPENOCD_SCRIPT_ROOT = $(OPENOCD_EXECUTABLE_ROOT)/share/openocd/scripts  # → .../bin/share/... ✗
```
为了修复这一问题，且保证工程的可移植性，需要在配置文件中修改路径合成逻辑
工具链实际布局是 `.../share/openocd/scripts`（少了 bin/..）。而 `board/board.mk` 里的 `OPENOCD_OPTIONS` 本来就是用 `$(OPENOCD_SCRIPT_ROOT)` 拼的。
把 `toolchain_gnu.mk:159` 改成 `$(OPENOCD_EXECUTABLE_ROOT)/../share/openocd/scripts`实现路径合成时向上会退一级来越过`bin/`即可，修改后的代码如下
`options/toolchain/toolchain_gnu.mk` — 注释原写法，新增回退一级的路径：
```makefile
else
    # 原写法：$(OPENOCD_EXECUTABLE_ROOT) 是 openocd 所在的 bin/ 目录，
    # 但 scripts 实际位于 <toolchain>/share/openocd/scripts，即需要先回退一级，
    # 否则会拼成 <toolchain>/bin/share/openocd/scripts 而找不到脚本。
    #OPENOCD_SCRIPT_ROOT = $(OPENOCD_EXECUTABLE_ROOT)/share/openocd/scripts
    OPENOCD_SCRIPT_ROOT = $(OPENOCD_EXECUTABLE_ROOT)/../share/openocd/scripts
endif
```
`options/debug.mk` — 注释掉写死绝对路径的那行，恢复使用 `$(OPENOCD_OPTIONS)`：
```makefile
ifeq ($(VALID_JTAG), usb)
# 说明：openocd scripts 实际位于 <toolchain>/share/openocd/scripts 而非 bin/share/，
# 已改为在 options/toolchain/toolchain_gnu.mk 中修正 OPENOCD_SCRIPT_ROOT，此处无需再写死绝对路径。
# 以下为本机绝对路径写法，已废弃（换机器后路径失效）：
#DBG_HW_FLAGS += -ex "target remote | openocd --pipe -s /home/cyberangel/.../share/openocd/scripts -f $(OPENOCD_CFG_FILE)" -ex "load"
DBG_HW_FLAGS += -ex "target remote | openocd --pipe $(OPENOCD_OPTIONS)" -ex "load"
endif
```
完成上述所有操作后，值令`cd application/alcoholSensor && make -n run` 干跑展开出的烧录命令为：
```bash
arc-elf32-gdb -ex "target remote | openocd --pipe -s /home/cyberangel/arc_gnu_2026.03_ide_linux_install/bin//../share/openocd/scripts -f ../../board/iotdk/configs/openocd/snps_iotdk.cfg" -ex "load" -ex "c" ...
```
合成的路径中会自动包含gnu工具链的实际路径，随后在项目文件夹中运行`make`,`make run`等指令时，脚本就能够自动合成gnu工具链的指令，而不用手动输入完整的指令。

## 软件编写
### OLED驱动
#### 硬件层
* 主控芯片为SSD1780，采用I2C通讯模式
  * 依据芯片手册，Slave Address=`7'b011_110(SA0)`
  * I2C通讯模式下，引脚`D/C`充当I2C地址低位`SA0`
* 屏幕大小0.96寸，长宽128*64
* 从模块的原理图可知，通过修改电阻焊接的位置可以修改`D/C`引脚的电平

用万用表直接测量后发现，屏幕的15号引脚`D/C`通过10欧姆电阻拉低到GND，故I2C模式下的地址为`7'b011_1100`也就是`0x3C`
#### 软件层

采用u8g2库作为OLED驱动库。u8g2是应用最广泛的多平台OLED驱动库，它的标准库函数只提供了软件层，需要自行编写HAL硬件抽象层。

具体做法是用ARC标准库中的I2C硬件通讯驱动函数重写u8g2库的字节通信回调函数（处理 I2C 数据传输），GPIO回调函数和延时回调函数（处理时序）：
```c
//u8x8.h头文件

//通用函数指针原型
typedef uint8_t (*u8x8_msg_cb)(u8x8_t *u8x8, uint8_t msg, uint8_t arg_int, void *arg_ptr);

//字节通信回调函数指针与延时回调函数指针
struct u8x8_struct
{
  const u8x8_display_info_t *display_info;
  u8x8_char_cb next_cb; /*  procedure, which will be used to get the next char from the string */
  u8x8_msg_cb display_cb;
  u8x8_msg_cb cad_cb;
  u8x8_msg_cb byte_cb;
  u8x8_msg_cb gpio_and_delay_cb;
  uint32_t bus_clock;	/* can be used by the byte function to store the clock speed of the bus */
  const uint8_t *font;
  uint16_t encoding;		/* encoding result for utf8 decoder in next_cb */
  uint8_t x_offset;	/* copied from info struct, can be modified in flip mode */
  uint8_t is_font_inverse_mode; 	/* 0: normal, 1: font glyphs are inverted */
  uint8_t i2c_address;	/* a valid i2c adr. Initially this is 255, but this is set to something useful during DISPLAY_INIT */
					/* i2c_address is the address for writing data to the display */
					/* usually, the lowest bit must be zero for a valid address */
  uint8_t i2c_started;	/* for i2c interface */
  //uint8_t device_address;	/* OBSOLETE???? - this is the device address, replacement for U8X8_MSG_CAD_SET_DEVICE */
  uint8_t utf8_state;		/* number of chars which are still to scan */
  uint8_t gpio_result;	/* return value from the gpio call (only for MENU keys at the moment) */ 
  uint8_t debounce_default_pin_state;
  uint8_t debounce_last_pin_state;
  uint8_t debounce_state;
  uint8_t debounce_result_msg;	/* result msg or event after debounce */
#ifdef U8X8_WITH_USER_PTR
  void *user_ptr;
#endif
#ifdef U8X8_USE_PINS 
  uint8_t pins[U8X8_PIN_CNT];	/* defines a pinlist: Mainly a list of pins for the Arduino Environment, use U8X8_PIN_xxx to access */
#endif
};
```
用ARC库重写这些标准函数后，将函数名传递给u8g2初始化函数，就能实现u8g2和HAL层的对接
```c
void u8g2_Setup_ssd1306_128x64_noname_f(u8g2_t *u8g2, const u8g2_cb_t *rotation, u8x8_msg_cb byte_cb, u8x8_msg_cb gpio_and_delay_cb);
```
#### 硬件抽象层
OLED的I2C数据结构和常见的芯片不同，它没有“寄存器”的概念，指令字节和数据字节必须在“START->DATA->STOP“中一次性传递，这和常见的“START->REGaddr->RESTART->DATA->STOP"结构有很大的不同，且需要较大的I2C数据缓冲区。u8g2库的软件层通过向回调函数传递变量`uint8_t msg`控制回调函数的行为，回调函数中需要将软件层的`msg`行为和ARC自带的I2C驱动相对应，保证软件层可以正常的实现OLED通讯时序。因此本项目直接在回调函数文件`application/alocholSensor/lib/u8g2_hal_rmbarc.h`中利用变量`static uint8_t buf[128]`手动创建了一块静态的内存空间充当I2C通讯的数据缓冲区

u8g2的软件层在一次通讯中会先传入`MSG_BYTE_START_TRANSFR`指令开启通讯，然后多次传入`MSG_BYTE_SEND`指令并同时传入数据的指针，这些数据回先存入`buf`静态变量，最后在u8g2层传入`MSG_END_TRANSRF`结束通讯时调用ARC的`oled_iic->iic_write(uint_8,uint_8*)`函数一次性发送`buf`缓冲区中的所有数据，保证了通讯时许的正确

```c
// u8g2 HAL 回调
uint8_t ARC_u8g2_HAL_msg_cb(u8x8_t *u8x8, uint8_t msg, uint8_t arg_int, void *arg_ptr)
{
    uint8_t *data;
    int32_t ercd;

    switch (msg) {
    case U8X8_MSG_BYTE_INIT:
        // 首次通信前初始化 I2C0
        if (oled_iic_init() != E_OK) return 0;
        break;

    case U8X8_MSG_BYTE_START_TRANSFER:
        /* 设置从机地址 */
        oled_iic->iic_control(IIC_CMD_MST_SET_TAR_ADDR, CONV2VOID(OLED_IIC_ADDR));
        oled_iic->iic_control(IIC_CMD_MST_SET_NEXT_COND,CONV2VOID(IIC_MODE_STOP));
        break;

    case U8X8_MSG_BYTE_SEND:
        data = (uint8_t *)arg_ptr;
        if (buf_len + arg_int <= sizeof(buf)) {
            memcpy(buf + buf_len, data, arg_int);
            buf_len += arg_int;
        }
        break;

    case U8X8_MSG_BYTE_END_TRANSFER:
        if (buf_len > 0) {
            ercd = oled_iic->iic_write(buf, buf_len);
        if (ercd != buf_len) return 0;
            buf_len = 0;
        }
        #ifdef DEBUG
        EMBARC_PRINTF("TX len=%d: %02X %02X %02X %02X\r\n",
              buf_len, buf[0], buf_len>1?buf[1]:0,
              buf_len>2?buf[2]:0, buf_len>3?buf[3]:0);
        #endif
        break;

    case U8X8_MSG_BYTE_SET_DC:
        // I2C 接口没有 DC 引脚，忽略
        break;

    default:
        // 其他 GPIO/延时消息在硬件 I2C 下通常不需要
        return 1;
    }

    return 1;  // 成功
}
```

### MQ-3酒精浓度传感器

#### 硬件层

板载的Arduino接口氧化严重，为了保证连接的可靠性，用连接在I2C0总线上的INA226芯片作为ADC采样芯片。

INA226内置了标准电压源，避免了电源波动带来的误差，且内部集成了16位ADC，精度足够。

这里采用了本人之前参加嵌入式大赛时自制的INA226模块，它引出了所有的从机地址设置引脚，可以通过修改电阻的位置来改变INA226的从机地址，避免了和OLED的地址重合的可能

#### 软件驱动层

INA226用标准I2C协议通讯。根据芯片手册，只需要设置配置寄存器`0x00`将ADC测量模式设置为循环模式，并用轮询的方式查询电压寄存器`0x02`即可得到原始数据。将原始的16位数据乘1.25就是以mV为单位的电压值

## 程序烧录
### 常见问题
#### 3333端口被占用导致烧录失败
OpenOCD进程需要手动结束，有可能出现旧的进程没有结束，占用通讯端口导致烧录失败的情况

解决方法：先检查3333端口占用情况或直接查找openocd进程
```bash
# 查看谁占用了 3333 端口
sudo lsof -i :3333
# 或者
sudo ss -tlnp | grep 3333
# 或者直接找 openocd 进程
ps aux | grep openocd
```
发现有残留进程直接杀掉
```bash
sudo kill -9 <PID> #这里的PID需要替换为真实的进程编号
```
或者直接
```bash
sudo pkill -9 openocd
```
## 从SD卡运行程序

ARC IoTDK芯片板载了两片2M大小的flash，flash0中预先写入了U-boot引导程序，可以用U-boot来从SD卡中启动程序

#### SD卡必须先格式化为**FAT32**格式，二进制文件必须放在SD卡的根目录下

用数据线连接板卡和Ubuntu电脑，linux系统都内置了串口终端，可以向ARC IoTDK输入U-boot指令
```bash
#查看JTAG调试器开放的USB端口号
sudo ls /dev | grep USB
#打开上面看到的端口
sudo screen /dev/ttyUSB0 115200
```
按下板子的RESET按键，就能在终端里看到U-boot的提示符，如下：
```bash
U-Boot 2018.11-rc1-iotdk-1.0 (Oct 15 2018 - 09:57:14 +0200)

CPU:   ARC EM9D at 144 MHz
Board: Synopsys IoT Development Kit
DRAM:  128 KiB
MMC:   Synopsys Mobile storage: 0
Loading Environment from FAT... *** Warning - bad CRC, using default environment

In:    serial0@80014000
Out:   serial0@80014000
Err:   serial0@80014000
IoTDK# 
```
用`fatls mmc 0`指令查看SD卡中的文件，确认芯片可以正常识别SD卡和卡上的文件后，将二进制文件读入内存并运行
```
IoTDK# fatls mmc 0
    64540   boot.bin
     4096   uboot.env.backup

2 file(s), 0 dir(s)

IoTDK# fatload mmc 0 0x20000000 boot.bin
64540 bytes read in 23 ms (2.7 MiB/s)
IoTDK# go 0x20000000
```
然后ARC芯片就会自动从`0x2000 0000`的地址处运行二进制程序，并显示LOGO
```
## Starting application at 0x20000000 ...
-----------------------------------------------------------
 ____                                _ ____
|  _ \ _____      _____ _ __ ___  __| | __ ) _   _
| |_) / _ \ \ /\ / / _ \ '__/ _ \/ _` |  _ \| | | |
|  __/ (_) \ V  V /  __/ | |  __/ (_| | |_) | |_| |
|_|   \___/ \_/\_/ \___|_|  \___|\__,_|____/ \__, |
                                             |___/
                     _       _    ____   ____   
       ___ _ __ ___ | |__   / \  |  _ \ / ___|  
      / _ \ '_ ` _ \| '_ \ / _ \ | |_) | |
     |  __/ | | | | | |_) / ___ \|  _ <| |___   
      \___|_| |_| |_|_.__/_/   \_\_| \_\\____|  
------------------------------------------------------------

embARC Build Time: Oct 24 2026, 18:07:41
Compiler Version: ARC GNU, 15.2.0
```
## 上电自启动
官方给的示例程序需要更新片上Flash中的U-boot，这样会破坏自带的启动引导文件，操作难度较大，且失败后难以恢复U-boot启动文件

本项目采用U-boot自带的环境变量法，将上述的启动流程写入U-boot的环境变量，并通过U-boot指令将当前环境变量写入SD卡，全程无需修改U-boot本身，风险更加可控

按下板子的RESET键，在U-boot终端的提示符号后面输入指令，将上面读文件到内存的操作写入环境变量，命令间用`\;`隔开
```bash
setenv bootcmd fatload mmc 0 0x20000000 boot.bin\; go 0x20000000
```
然后用指令`saveenv`将当前的环境变量保存进SD卡，完成后SD卡的根目录会出现一个`uboot.env`配置文件。再次RESET后芯片就会在上电后先倒计时几秒，然后自动运行SD卡根目录下的`boot.bin`文件

完成设置后，只需要先`make bin`生成二进制文件，然后把生成的二进制文件复制到SD卡的根目录并重命名为`boot.bin`，这样芯片就可以在上电后自动执行程序


