# ArduPilot Log Message Reference

Total: **332** unique log message IDs.

## Index

| ID | Description | 描述 | Source |
|---|---|---|
| [ACC](#acc) | IMU accelerometer data | IMU加速度计数据 | `\libraries\AP_InertialSensor\LogStructure.h` |
| [ADSB](#adsb) | Automatic Dependent Serveillance - Broadcast detected vehicle informat | 广播式自动相关监视（探测到的飞机信息） | `\libraries\AP_Logger\LogStructure.h` |
| [AETR](#aetr) | Normalised pre-mixer control surface outputs | 混控前舵面输出标准化值 | `\ArduPlane\Log.cpp` |
| [AHR2](#ahr2) | Backup AHRS data | 备份AHRS数据 | `\libraries\AP_AHRS\LogStructure.h` |
| [AIS1](#ais1) | Contents of 'position report' AIS message, see: https://gpsd.gitlab.io | AIS位置报告消息内容 | `\libraries\AP_AIS\LogStructure.h` |
| [AIS4](#ais4) | Contents of 'Base Station Report' AIS message, see: https://gpsd.gitla | AIS基站报告消息内容 | `\libraries\AP_AIS\LogStructure.h` |
| [AIS5](#ais5) | Contents of 'static and voyage related data' AIS message, see: https:/ | AIS静态航行数据消息内容 | `\libraries\AP_AIS\LogStructure.h` |
| [AISR](#aisr) | Raw AIS AVDIM messages contents, see: https://gpsd.gitlab.io/gpsd/AIVD | AIS原始AVDIM消息内容 | `\libraries\AP_AIS\LogStructure.h` |
| [ANG](#ang) | Attitude control attitude | 姿态控制角度 | `\libraries\AC_AttitudeControl\LogStructure.h` |
| [AOA](#aoa) | Angle of attack and Side Slip Angle values | 迎角和侧滑角 | `\libraries\AP_AHRS\LogStructure.h` |
| [ARHS](#arhs) | helicopter AutoRotation Head Speed (ARHS) controller information | 直升机自旋旋翼头速度控制器信息 | `\libraries\AC_Autorotation\AC_Autorotation.cpp` |
| [ARM](#arm) | Arming status changes | 解锁状态变化 | `\libraries\AP_Logger\LogStructure.h` |
| [AROT](#arot) | Helicopter AutoROTation (AROT) information | 直升机自转信息 | `\libraries\AC_Autorotation\AC_Autorotation.cpp` |
| [ARSC](#arsc) | Helicopter AutoRotation Speed Controller (ARSC) information | 直升机自转速度控制器信息 | `\libraries\AC_Autorotation\AC_Autorotation.cpp` |
| [ARSP](#arsp) | Airspeed sensor data | 空速传感器数据 | `\libraries\AP_Logger\LogStructure.h` |
| [ASM1](#asm1) | AirSim simulation data | AirSim仿真数据 | `\libraries\SITL\SIM_AirSim.cpp` |
| [ASM2](#asm2) | More AirSim simulation data | 更多AirSim仿真数据 | `\libraries\SITL\SIM_AirSim.cpp` |
| [ATDE](#atde) | AutoTune data packet | 自动调参数据包 | `\libraries\AC_AutoTune\AC_AutoTune_Multi.cpp` |
| [ATDH](#atdh) | Heli AutoTune data packet | 直升机自动调参数据包 | `\libraries\AC_AutoTune\AC_AutoTune_Heli.cpp` |
| [ATNH](#atnh) | Heli AutoTune | 直升机自动调参 | `\libraries\AC_AutoTune\AC_AutoTune_Heli.cpp` |
| [ATRP](#atrp) | Plane AutoTune | 飞机自动调参 | `\ArduPlane\Log.cpp` |
| [ATSC](#atsc) | Scale factors for attitude controller | 姿态控制器比例因子 | `\libraries\AP_AHRS\LogStructure.h` |
| [ATSH](#atsh) | Heli AutoTune Sweep packet | 直升机自动调参扫描数据包 | `\libraries\AC_AutoTune\AC_AutoTune_Heli.cpp` |
| [ATT](#att) | Canonical vehicle attitude | 飞行器标准姿态 | `\libraries\AP_AHRS\LogStructure.h` |
| [ATUN](#atun) | Copter/QuadPlane AutoTune | 多旋翼/QuadPlane自动调参 | `\libraries\AC_AutoTune\AC_AutoTune_Multi.cpp` |
| [AUXF](#auxf) | Auxiliary function invocation information | 辅助功能调用信息 | `\libraries\RC_Channel\RC_Channel.cpp` |
| [BARD](#bard) | Barometer dynamic data | 气压计动态数据 | `\libraries\AP_Baro\LogStructure.h` |
| [BARO](#baro) | Gathered Barometer data | 气压计数据 | `\libraries\AP_Baro\LogStructure.h` |
| [BAT](#bat) | Gathered battery data | 电池数据 | `\libraries\AP_BattMonitor\LogStructure.h` |
| [BBX1](#bbx1) | BlackBox data1 | BlackBox数据1 | `\ArduPlane\Log.cpp` |
| [BBX2](#bbx2) | BlackBox data2 | BlackBox数据2 | `\ArduPlane\Log.cpp` |
| [BCL](#bcl) | Battery cell voltage information | 电池单体电压信息 | `\libraries\AP_BattMonitor\LogStructure.h` |
| [BCL2](#bcl2) | Battery cell voltage information | 电池单体电压信息 | `\libraries\AP_BattMonitor\AP_BattMonitor_Logging.cpp` |
| [BCN](#bcn) | Beacon information | 信标信息 | `\libraries\AP_Beacon\LogStructure.h` |
| [CAFD](#cafd) | CANFD Frame | CANFD帧 | `\libraries\AP_CANManager\LogStructure.h` |
| [CAM](#cam) | Camera shutter information | 相机快门信息 | `\libraries\AP_Camera\LogStructure.h` |
| [CAND](#cand) | Info from GetNodeInfo request | GetNodeInfo请求信息 | `\libraries\AP_DroneCAN\AP_DroneCAN_DNA_Server.cpp` |
| [CANF](#canf) | CAN Frame | CAN帧 | `\libraries\AP_CANManager\LogStructure.h` |
| [CANS](#cans) | CAN Bus Statistics | CAN总线统计 | `\libraries\AP_DroneCAN\AP_DroneCAN.cpp` |
| [CC](#cc) | Custom Controller data | 自定义控制器数据 | `\libraries\AC_CustomControl\AC_CustomControl.cpp` |
| [CMD](#cmd) | Uploaded mission command information | 上传的任务指令信息 | `\libraries\AP_Mission\LogStructure.h` |
| [CRSE](#crse) | Cruise Learn messages | 巡航学习消息 | `\Rover\cruise_learn.cpp` |
| [CSRV](#csrv) | Servo feedback data | 舵机反馈数据 | `\libraries\AP_Servo_Telem\LogStructure.h` |
| [CTUN](#ctun) | Control Tuning information | 控制调参信息 | `\ArduCopter\Log.cpp` |
| [D16](#d16) | Generic 16-bit-signed-integer storage | 通用16位有符号整数存储 | `\ArduCopter\Log.cpp` |
| [D32](#d32) | Generic 32-bit-signed-integer storage | 通用32位有符号整数存储 | `\ArduCopter\Log.cpp` |
| [DCM](#dcm) | DCM Estimator Data | DCM估计器数据 | `\libraries\AP_AHRS\AP_AHRS_DCM.cpp` |
| [DFLT](#dflt) | Generic float storage | 通用浮点数存储 | `\ArduCopter\Log.cpp` |
| [DMS](#dms) | DataFlash-Over-MAVLink statistics | DataFlash-Over-MAVLink统计 | `\libraries\AP_Logger\LogStructure.h` |
| [DOCK](#dock) | Dock mode target information | 停泊模式目标信息 | `\Rover\mode_dock.cpp` |
| [DPTH](#dpth) | Depth messages on boats with downwards facing range finder | 深度信息（向下测距仪） | `\Rover\Log.cpp` |
| [DSF](#dsf) | Onboard logging statistics | 机载日志统计 | `\libraries\AP_Logger\LogStructure.h` |
| [DSTL](#dstl) | Deepstall Landing data | Deepstall着陆数据 | `\libraries\AP_Landing\LogStructure.h` |
| [DU16](#du16) | Generic 16-bit-unsigned-integer storage | 通用16位无符号整数存储 | `\ArduCopter\Log.cpp` |
| [DU32](#du32) | Generic 32-bit-unsigned-integer storage | 通用32位无符号整数存储 | `\ArduCopter\Log.cpp` |
| [EAHR](#eahr) | External AHRS data | 外部AHRS数据 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS.cpp` |
| [EAHV](#eahv) | External AHRS variances | 外部AHRS方差 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS.cpp` |
| [ECYL](#ecyl) | EFI per-cylinder information | EFI每缸信息 | `\libraries\AP_EFI\AP_EFI.cpp` |
| [EDT2](#edt2) | Status received from ESCs via Extended DShot telemetry v2 | 扩展DShot telemetry v2收到的ESC状态 | `\libraries\AP_ESC_Telem\LogStructure.h` |
| [EFI](#efi) | Electronic Fuel Injection system data | 电子燃油喷射系统数据 | `\libraries\AP_EFI\AP_EFI.cpp` |
| [EFI2](#efi2) | Electronic Fuel Injection system data - redux | 电子燃油喷射系统数据（精简版） | `\libraries\AP_EFI\AP_EFI.cpp` |
| [EFIS](#efis) | Electronic Fuel Injection data - Hirth specific Status information | Hirth特定电子燃油喷射状态信息 | `\libraries\AP_EFI\AP_EFI_Serial_Hirth.cpp` |
| [ERR](#err) | Specifically coded error messages | 特定编码的错误消息 | `\libraries\AP_Logger\LogStructure.h` |
| [ESC](#esc) | Feedback received from ESCs | ESC反馈数据 | `\libraries\AP_ESC_Telem\LogStructure.h` |
| [ESCX](#escx) | ESC extended telemetry data | ESC扩展遥测数据 | `\libraries\AP_ESC_Telem\AP_ESC_Telem.cpp` |
| [EV](#ev) | Specifically coded event messages | 特定编码的事件消息 | `\libraries\AP_Logger\LogStructure.h` |
| [FCN](#fcn) | Filter Center Message - per motor | 滤波器中心消息（每电机） | `\libraries\Filter\HarmonicNotchFilter.cpp` |
| [FCNS](#fcns) | Filter Center Message | 滤波器中心消息 | `\libraries\Filter\HarmonicNotchFilter.cpp` |
| [FENC](#fenc) | Fence status - development diagnostic message | 围栏状态 | `\libraries\AC_Fence\AC_Fence.cpp` |
| [FHLD](#fhld) | FlowHold mode messages | FlowHold模式消息 | `\ArduCopter\mode_flowhold.cpp` |
| [FHXY](#fhxy) | Height estimation using optical flow sensor | 光流传感器高度估计 | `\ArduCopter\mode_flowhold.cpp` |
| [FILE](#file) | File data | 文件数据 | `\libraries\AP_Logger\LogStructure.h` |
| [FINI](#fini) | Fin input | 舵面输入 | `\Blimp\Log.cpp` |
| [FINO](#fino) | Fin output | 舵面输出 | `\Blimp\Log.cpp` |
| [FMT](#fmt) | Message defining the format of messages in this file | 消息格式定义 | `\libraries\AP_Logger\LogStructure.h` |
| [FMTU](#fmtu) | Message defining units and multipliers used for fields of other messag | 单位乘数定义 | `\libraries\AP_Logger\LogStructure.h` |
| [FNCE](#fnce) | currently loaded Geo Fence points | 当前加载的地理围栏点 | `\libraries\AC_Fence\LogStructure.h` |
| [FOLL](#foll) | Follow library diagnostic data | 跟随库诊断数据 | `\libraries\AP_Follow\AP_Follow.cpp` |
| [FTN](#ftn) | Filter Tuning Message - per motor | 滤波器调参消息（每电机） | `\libraries\AP_InertialSensor\AP_InertialSensor_Logging.cpp` |
| [FTN1](#ftn1) | FFT Filter Tuning | FFT滤波器调参 | `\libraries\AP_GyroFFT\AP_GyroFFT.cpp` |
| [FTN2](#ftn2) | FFT Noise Frequency Peak | FFT噪声频率峰值 | `\libraries\AP_GyroFFT\AP_GyroFFT.cpp` |
| [FTN3](#ftn3) | Additional FFT Noise Frequency Peak | 附加FFT噪声频率峰值 | `\libraries\AP_GyroFFT\AP_GyroFFT.cpp` |
| [FTNS](#ftns) | Filter Tuning Message | 滤波器调参消息 | `\libraries\AP_InertialSensor\AP_InertialSensor_Logging.cpp` |
| [FWDT](#fwdt) | Forward Throttle calculations | 前向油门计算 | `\ArduPlane\quadplane.cpp` |
| [GLT](#glt) | Simulated Glider Angles and coefficients | 滑翔机仿真角度和系数 | `\libraries\SITL\SIM_Glider.cpp` |
| [GMB1](#gmb1) | Solo Gimbal measurements | Solo云台测量 | `\libraries\AP_Mount\SoloGimbal.cpp` |
| [GMB2](#gmb2) | Solo Gimbal estimation and demands | Solo云台估计和需求 | `\libraries\AP_Mount\SoloGimbal.cpp` |
| [GPA](#gpa) | GPS accuracy information | GPS精度信息 | `\libraries\AP_GPS\LogStructure.h` |
| [GPS](#gps) | Information received from GNSS systems attached to the autopilot | GNSS系统信息 | `\libraries\AP_GPS\LogStructure.h` |
| [GPYW](#gpyw) | GPS Yaw | GPS偏航 | `\libraries\AP_GPS\GPS_Backend.cpp` |
| [GRAW](#graw) | Raw uBlox data | uBlox原始数据 | `\libraries\AP_GPS\LogStructure.h` |
| [GRXH](#grxh) | Raw uBlox data - header | uBlox原始数据头 | `\libraries\AP_GPS\LogStructure.h` |
| [GRXS](#grxs) | Raw uBlox data - space-vehicle data | uBlox原始数据卫星数据 | `\libraries\AP_GPS\LogStructure.h` |
| [GUIA](#guia) | Guided mode attitude target information | 引导模式姿态目标信息 | `\ArduCopter\Log.cpp` |
| [GUIP](#guip) | Guided mode position target information | 引导模式位置目标信息 | `\ArduCopter\Log.cpp` |
| [GYR](#gyr) | IMU gyroscope data | IMU陀螺仪数据 | `\libraries\AP_InertialSensor\LogStructure.h` |
| [HEAT](#heat) | IMU Heater data | IMU加热器数据 | `\libraries\AP_BoardConfig\IMU_heater.cpp` |
| [HRSC](#hrsc) | Helicopter related messages | 直升机相关消息 | `\libraries\AP_Motors\AP_MotorsHeli_RSC.cpp` |
| [HYGR](#hygr) | Hygrometer data | 湿度计数据 | `\libraries\AP_Airspeed\AP_Airspeed.cpp` |
| [ICMB](#icmb) | ICM20789 diagnostics | ICM20789诊断 | `\libraries\AP_Baro\AP_Baro_ICM20789.cpp` |
| [IE24](#ie24) | Intelligent Energy Fuel Cell generator (legacy protocol) | 智能能源燃料电池发电机（传统协议） | `\libraries\AP_Generator\AP_Generator_IE_2400.cpp` |
| [IEFC](#iefc) | Intelligent Energy Fuel Cell generator | 智能能源燃料电池发电机 | `\libraries\AP_Generator\AP_Generator_IE_2400.cpp` |
| [ILB1](#ilb1) | InertialLabs AHRS data1 | InertialLabs AHRS数据1 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp` |
| [ILB2](#ilb2) | InertialLabs AHRS data2 | InertialLabs AHRS数据2 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp` |
| [ILB3](#ilb3) | InertialLabs AHRS data3 | InertialLabs AHRS数据3 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp` |
| [ILB4](#ilb4) | InertialLabs AHRS data4 | InertialLabs AHRS数据4 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp` |
| [ILB5](#ilb5) | InertialLabs AHRS data5 | InertialLabs AHRS数据5 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp` |
| [ILB6](#ilb6) | InertialLabs AHRS data6 | InertialLabs AHRS数据6 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp` |
| [ILB7](#ilb7) | InertialLabs AHRS data7 | InertialLabs AHRS数据7 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp` |
| [ILB8](#ilb8) | InertialLabs AHRS data8 | InertialLabs AHRS数据8 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp` |
| [IMU](#imu) | Inertial Measurement Unit data | 惯性测量单元数据 | `\libraries\AP_InertialSensor\LogStructure.h` |
| [IOMC](#iomc) | IOMCU diagnostic information | IOMCU诊断信息 | `\libraries\AP_IOMCU\AP_IOMCU.cpp` |
| [IREG](#ireg) | IMU Register unexpected value change | IMU寄存器异常值变化 | `\libraries\AP_InertialSensor\AP_InertialSensor_Backend.cpp` |
| [ISBD](#isbd) | InertialSensor Batch Logging Data | IMU批量日志数据 | `\libraries\AP_InertialSensor\LogStructure.h` |
| [ISBH](#isbh) | InertialSensor Batch Logging Header | IMU批量日志头 | `\libraries\AP_InertialSensor\LogStructure.h` |
| [JSN1](#jsn1) | Log data received from JSON simulator | JSON仿真器日志数据 | `\libraries\SITL\SIM_JSON.cpp` |
| [JSN2](#jsn2) | Log data received from JSON simulator | JSON仿真器日志数据 | `\libraries\SITL\SIM_JSON.cpp` |
| [LAND](#land) | Slope Landing data | 斜坡着陆数据 | `\libraries\AP_Landing\AP_Landing_Slope.cpp` |
| [LDET](#ldet) | Land Detector State | 着陆探测器状态 | `\ArduCopter\land_detector.cpp` |
| [LGR](#lgr) | Landing gear information | 起落架信息 | `\libraries\AP_Logger\LogStructure.h` |
| [LOEC](#loec) | Gathered Loweheiser EFI/Governor telemetry | Loweheiser EFI/Governor遥测 | `\libraries\AP_Generator\AP_Generator_Loweheiser.cpp` |
| [LOEG](#loeg) | Gathered Loweheiser EFI/Governor telemetry | Loweheiser EFI/Governor遥测 | `\libraries\AP_Generator\AP_Generator_Loweheiser.cpp` |
| [MAG](#mag) | Information received from compasses | 磁罗盘数据 | `\libraries\AP_Logger\LogStructure.h` |
| [MAGH](#magh) | Magnetometer high resolution data | 磁罗盘高分辨率数据 | `\libraries\AP_Compass\AP_Compass_DroneCAN.cpp` |
| [MAV](#mav) | GCS MAVLink link statistics | GCS MAVLink链路统计 | `\libraries\AP_Logger\LogStructure.h` |
| [MAVC](#mavc) | MAVLink command we have just executed | 刚执行的MAVLink命令 | `\libraries\AP_Logger\LogStructure.h` |
| [MCU](#mcu) | MCU voltage and temprature monitering | MCU电压和温度监测 | `\libraries\AP_Logger\LogStructure.h` |
| [MISE](#mise) | Executed mission command information; emitted when we start to run an  | 执行的任务指令信息 | `\libraries\AP_Mission\LogStructure.h` |
| [MMO](#mmo) | MMC3416 compass data | MMC3416罗盘数据 | `\libraries\AP_Compass\AP_Compass_MMC3416.cpp` |
| [MNT](#mnt) | Mount's desired and actual roll, pitch and yaw angles | 云台期望和实际横滚俯仰偏航角度 | `\libraries\AP_Mount\LogStructure.h` |
| [MODE](#mode) | vehicle control mode information | 飞行器控制模式信息 | `\libraries\AP_Logger\LogStructure.h` |
| [MON](#mon) | Main loop performance monitoring message. | 主循环性能监测消息 | `\libraries\AP_HAL_ChibiOS\LogStructure.h` |
| [MOTB](#motb) | Motor mixer information | 电机混控器信息 | `\libraries\AP_Logger\LogStructure.h` |
| [MSG](#msg) | Textual messages | 文本消息 | `\libraries\AP_Logger\LogStructure.h` |
| [MULT](#mult) | Message mapping from single character to numeric multiplier | 单字符到数值乘数的映射 | `\libraries\AP_Logger\LogStructure.h` |
| [NKF0](#nkf0) | EKF2 beacon sensor diagnostics | EKF2信标传感器诊断 | `\libraries\AP_NavEKF2\LogStructure.h` |
| [NKF1](#nkf1) | EKF2 estimator outputs | EKF2估计器输出 | `\libraries\AP_NavEKF2\LogStructure.h` |
| [NKF2](#nkf2) | EKF2 estimator secondary outputs | EKF2估计器次级输出 | `\libraries\AP_NavEKF2\LogStructure.h` |
| [NKF3](#nkf3) | EKF2 innovations | EKF2新息 | `\libraries\AP_NavEKF2\LogStructure.h` |
| [NKF4](#nkf4) | EKF2 variances  SV, SP, SH and SM are probably best described as 'Squa | EKF2方差 | `\libraries\AP_NavEKF2\LogStructure.h` |
| [NKF5](#nkf5) | EKF2 Sensor innovations (primary core) and general dumping ground | EKF2传感器新息（主核心） | `\libraries\AP_NavEKF2\LogStructure.h` |
| [NKQ](#nkq) | EKF2 quaternion defining the rotation from NED to XYZ (autopilot) axes | EKF2四元数（NED到机体轴旋转） | `\libraries\AP_NavEKF2\LogStructure.h` |
| [NKT](#nkt) | EKF2 timing information | EKF2时序信息 | `\libraries\AP_NavEKF2\LogStructure.h` |
| [NKY0](#nky0) | EKF Yaw Estimator States | EKF偏航估计器状态 | `\libraries\AP_NavEKF\LogStructure.h` |
| [NKY1](#nky1) | EKF Yaw Estimator Innovations | EKF偏航估计器新息 | `\libraries\AP_NavEKF\LogStructure.h` |
| [NTUN](#ntun) | Navigation Tuning information - e.g. vehicle destination | 导航调参信息 | `\ArduPlane\Log.cpp` |
| [NVF](#nvf) | Named Value Float messages; messages sent to GCS via NAMED_VALUE_FLOAT | 命名值浮点消息 | `\libraries\GCS_MAVLink\GCS.cpp` |
| [NVS](#nvs) | Named Value String messages; messages sent to GCS via NAMED_VALUE_STRI | 命名值字符串消息 | `\libraries\GCS_MAVLink\GCS.cpp` |
| [OABR](#oabr) | Object avoidance (Bendy Ruler) diagnostics | 障碍规避（Bendy Ruler）诊断 | `\libraries\AC_Avoidance\LogStructure.h` |
| [OADJ](#oadj) | Object avoidance (Dijkstra) diagnostics | 障碍规避（Dijkstra）诊断 | `\libraries\AC_Avoidance\LogStructure.h` |
| [OAVG](#oavg) | Object avoidance path planning visgraph points | 障碍规避路径规划visgraph点 | `\libraries\AC_Avoidance\LogStructure.h` |
| [OF](#of) | Optical flow sensor data | 光流传感器数据 | `\libraries\AP_Logger\LogStructure.h` |
| [OFCA](#ofca) | Optical Flow Calibration sample | 光流校准样本 | `\libraries\AP_OpticalFlow\AP_OpticalFlow_Calibrator.cpp` |
| [OFG](#ofg) | OFfboard-Guided - an advanced version of GUIDED for companion computer | OFFBOARD引导模式 | `\ArduPlane\Log.cpp` |
| [ORGN](#orgn) | Vehicle navigation origin or other notable position | 飞行器导航原点或其他重要位置 | `\libraries\AP_AHRS\LogStructure.h` |
| [PARM](#parm) | parameter value | 参数值 | `\libraries\AP_Logger\LogStructure.h` |
| [PIDD](#pidd) | Proportional/Integral/Derivative gain values | PID增益值 | `\Blimp\Log.cpp` |
| [PIDG](#pidg) | Plane Proportional/Integral/Derivative gain values for Heading when us | 飞机航向PID增益值 | `\ArduPlane\Log.cpp` |
| [PIDR](#pidr) | Proportional/Integral/Derivative gain values for East/West velocity | 东西向速度PID增益值 | `\libraries\AP_Logger\LogStructure.h` |
| [PIQR](#piqr) | QuadPlane Proportional/Integral/Derivative gain values for vertical ac | QuadPlane垂直加速度PID增益值 | `\ArduPlane\Log.cpp` |
| [PIVD](#pivd) | Proportional/Integral/Derivative gain values | PID增益值 | `\Blimp\Log.cpp` |
| [PIVE](#pive) | Proportional/Integral/Derivative gain values | PID增益值 | `\Blimp\Log.cpp` |
| [PIVN](#pivn) | Proportional/Integral/Derivative gain values | PID增益值 | `\Blimp\Log.cpp` |
| [PIVY](#pivy) | Proportional/Integral/Derivative gain values | PID增益值 | `\Blimp\Log.cpp` |
| [PL](#pl) | Precision Landing messages | 精密着陆消息 | `\libraries\AC_PrecLand\LogStructure.h` |
| [PM](#pm) | autopilot system performance and general data dumping ground | 自驾仪系统性能 | `\libraries\AP_Logger\LogStructure.h` |
| [POS](#pos) | Canonical vehicle position | 飞行器标准位置 | `\libraries\AP_AHRS\LogStructure.h` |
| [POWR](#powr) | System power information | 系统电源信息 | `\libraries\AP_Logger\LogStructure.h` |
| [PRTN](#prtn) | Plane Parameter Tuning data | 飞机参数调参数据 | `\libraries\AP_Tuning\AP_Tuning.cpp` |
| [PRX](#prx) | Proximity Filtered sensor data | 测距传感器滤波数据 | `\libraries\AP_Proximity\LogStructure.h` |
| [PRXR](#prxr) | Proximity Raw sensor data | 测距传感器原始数据 | `\libraries\AP_Proximity\LogStructure.h` |
| [PSCD](#pscd) | Position Control Down | 位置控制（向下） | `\libraries\AC_AttitudeControl\LogStructure.h` |
| [PSCE](#psce) | Position Control East | 位置控制（向东） | `\libraries\AC_AttitudeControl\LogStructure.h` |
| [PSCN](#pscn) | Position Control North | 位置控制（向北） | `\libraries\AC_AttitudeControl\LogStructure.h` |
| [PSOD](#psod) | Position Control Offsets Down | 位置控制偏移（向下） | `\libraries\AC_AttitudeControl\LogStructure.h` |
| [PSOE](#psoe) | Position Control Offsets East | 位置控制偏移（向东） | `\libraries\AC_AttitudeControl\LogStructure.h` |
| [PSON](#pson) | Position Control Offsets North | 位置控制偏移（向北） | `\libraries\AC_AttitudeControl\LogStructure.h` |
| [PSOT](#psot) | Position Control Offsets Terrain (Down) | 位置控制偏移（地形，向下） | `\libraries\AC_AttitudeControl\LogStructure.h` |
| [PTUN](#ptun) | Parameter Tuning information | 参数调参信息 | `\ArduCopter\Log.cpp` |
| [QBRK](#qbrk) | Quadplane Braking | QuadPlane制动 | `\ArduPlane\quadplane.cpp` |
| [QPOS](#qpos) | Quadplane position data | QuadPlane位置数据 | `\ArduPlane\quadplane.cpp` |
| [QTUN](#qtun) | QuadPlane vertical tuning message | QuadPlane垂直调参消息 | `\ArduPlane\Log.cpp` |
| [QWIK](#qwik) | Quicktune | 快速调参 | `\libraries\AP_Quicktune\AP_Quicktune.cpp` |
| [RAD](#rad) | Telemetry radio statistics | 遥测无线电统计 | `\libraries\AP_Logger\LogStructure.h` |
| [RALY](#raly) | Rally point information | 集结点信息 | `\libraries\AP_Logger\LogStructure.h` |
| [RASH](#rash) | Replay Airspeed Sensor Header | 回放空速传感器头 | `\libraries\AP_DAL\LogStructure.h` |
| [RASI](#rasi) | Replay Airspeed Sensor Instance data | 回放空速传感器实例数据 | `\libraries\AP_DAL\LogStructure.h` |
| [RATE](#rate) | Desired and achieved vehicle attitude rates. Not logged in Fixed Wing  | 期望和实际姿态速率 | `\libraries\AC_AttitudeControl\LogStructure.h` |
| [RBCH](#rbch) | Replay Data Beacon Header | 回放数据信标头 | `\libraries\AP_DAL\LogStructure.h` |
| [RBCI](#rbci) | Replay Data Beacon Instance | 回放数据信标实例 | `\libraries\AP_DAL\LogStructure.h` |
| [RBOH](#rboh) | Replay body odometry data | 回放机体里程计数据 | `\libraries\AP_DAL\LogStructure.h` |
| [RBRH](#rbrh) | Replay Data Barometer Header | 回放数据气压计头 | `\libraries\AP_DAL\LogStructure.h` |
| [RBRI](#rbri) | Replay Data Barometer Instance | 回放数据气压计实例 | `\libraries\AP_DAL\LogStructure.h` |
| [RCDA](#rcda) | Raw RC data | 原始RC数据 | `\libraries\AP_RCProtocol\AP_RCProtocol_Backend.cpp` |
| [RCI2](#rci2) | (More) RC input channels to vehicle | 更多RC输入通道 | `\libraries\AP_Logger\LogStructure.h` |
| [RCIN](#rcin) | RC input channels to vehicle | RC输入通道 | `\libraries\AP_Logger\LogStructure.h` |
| [RCO2](#rco2) | Servo channel output values 15 to 18 | 舵机通道输出值15-18 | `\libraries\AP_Logger\LogStructure.h` |
| [RCO3](#rco3) | Servo channel output values 19 to 32 | 舵机通道输出值19-32 | `\libraries\AP_Logger\LogStructure.h` |
| [RCOU](#rcou) | Servo channel output values 1 to 14 | 舵机通道输出值1-14 | `\libraries\AP_Logger\LogStructure.h` |
| [RELY](#rely) | Relay state | 继电器状态 | `\libraries\AP_Relay\AP_Relay.cpp` |
| [REPH](#reph) | Replay external position data | 回放外部位置数据 | `\libraries\AP_DAL\LogStructure.h` |
| [REV2](#rev2) | Replay Event (EKF2) | 回放事件（EKF2） | `\libraries\AP_DAL\LogStructure.h` |
| [REV3](#rev3) | Replay Event (EKF3) | 回放事件（EKF3） | `\libraries\AP_DAL\LogStructure.h` |
| [REVH](#revh) | Replay external velocity data | 回放外部速度数据 | `\libraries\AP_DAL\LogStructure.h` |
| [REY3](#rey3) | Replay Euler Yaw event | 回放欧拉偏航事件 | `\libraries\AP_DAL\LogStructure.h` |
| [RFND](#rfnd) | Rangefinder sensor information | 测距仪传感器信息 | `\libraries\AP_Logger\LogStructure.h` |
| [RFRF](#rfrf) | Replay FRame data - Finished frame | 回放帧数据完成 | `\libraries\AP_DAL\LogStructure.h` |
| [RFRH](#rfrh) | Replay FRame Header | 回放帧头 | `\libraries\AP_DAL\LogStructure.h` |
| [RFRN](#rfrn) | Replay FRame - aNother frame header | 回放帧另一个头 | `\libraries\AP_DAL\LogStructure.h` |
| [RGPH](#rgph) | Replay Data GPS Header | 回放数据GPS头 | `\libraries\AP_DAL\LogStructure.h` |
| [RGPI](#rgpi) | Replay Data GPS Instance, infrequently changing data | 回放数据GPS实例（低频变化） | `\libraries\AP_DAL\LogStructure.h` |
| [RGPJ](#rgpj) | Replay Data GPS Instance - rapidly changing data | 回放数据GPS实例（高频变化） | `\libraries\AP_DAL\LogStructure.h` |
| [RICH](#rich) | Richenpower generator telemetry | Richenpower发电机遥测 | `\libraries\AP_Generator\AP_Generator_RichenPower.cpp` |
| [RISH](#rish) | Replay Inertial Sensor header | 回放惯性传感器头 | `\libraries\AP_DAL\LogStructure.h` |
| [RISI](#risi) | Replay Inertial Sensor instance data | 回放惯性传感器实例数据 | `\libraries\AP_DAL\LogStructure.h` |
| [RMGH](#rmgh) | Replay Data Magnetometer Header | 回放数据磁罗盘头 | `\libraries\AP_DAL\LogStructure.h` |
| [RMGI](#rmgi) | Replay Data Magnetometer Instance | 回放数据磁罗盘实例 | `\libraries\AP_DAL\LogStructure.h` |
| [ROFH](#rofh) | Replay optical flow data | 回放光流数据 | `\libraries\AP_DAL\LogStructure.h` |
| [RPM](#rpm) | Data from RPM sensors | RPM传感器数据 | `\libraries\AP_RPM\LogStructure.h` |
| [RRNH](#rrnh) | Replay Data Rangefinder Header | 回放数据测距仪头 | `\libraries\AP_DAL\LogStructure.h` |
| [RRNI](#rrni) | Replay Data Rangefinder Instance | 回放数据测距仪实例 | `\libraries\AP_DAL\LogStructure.h` |
| [RSLL](#rsll) | Replay Set Lat Lng event | 回放设置经纬度事件 | `\libraries\AP_DAL\LogStructure.h` |
| [RSO2](#rso2) | Replay Set Origin event (EKF2) | 回放设置原点事件（EKF2） | `\libraries\AP_DAL\LogStructure.h` |
| [RSO3](#rso3) | Replay Set Origin event (EKF3) | 回放设置原点事件（EKF3） | `\libraries\AP_DAL\LogStructure.h` |
| [RSSI](#rssi) | Received Signal Strength Indicator for RC receiver | RC接收机信号强度指示 | `\libraries\AP_Logger\LogStructure.h` |
| [RTC](#rtc) | Information about RTC clock resets | RTC时钟复位信息 | `\libraries\AP_RTC\AP_RTC.cpp` |
| [RTCM](#rtcm) | GPS atmospheric perturbation data | GPS大气扰动数据 | `\libraries\AP_GPS\AP_GPS.cpp` |
| [RTDT](#rtdt) | Attitude controller time deltas | 姿态控制器时间增量 | `\ArduCopter\Log.cpp` |
| [RTER](#rter) | Replay Terrain SRTM Altitude | 回放地形SRTM高度 | `\libraries\AP_DAL\LogStructure.h` |
| [RVOH](#rvoh) | Replay Data Visual Odometry data | 回放数据视觉里程计数据 | `\libraries\AP_DAL\LogStructure.h` |
| [RWA2](#rwa2) | Replay set-default-airspeed event (EKF2) | 回放设置默认空速事件（EKF2） | `\libraries\AP_DAL\LogStructure.h` |
| [RWA3](#rwa3) | Replay set-default-airspeed event (EKF3) | 回放设置默认空速事件（EKF3） | `\libraries\AP_DAL\LogStructure.h` |
| [RWOH](#rwoh) | Replay wheel odometry data | 回放轮式里程计数据 | `\libraries\AP_DAL\LogStructure.h` |
| [SA](#sa) | Simple Avoidance messages | 简单避障消息 | `\libraries\AC_Avoidance\LogStructure.h` |
| [SAF1](#saf1) | Simulated Blimp Sin-Angles | 飞艇仿真正弦角度 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SAIL](#sail) | Sailboat information | 帆船信息 | `\Rover\Log.cpp` |
| [SAN1](#san1) | Simulated Blimp Angles | 飞艇仿真角度 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SAN2](#san2) | Simulated Blimp Angles | 飞艇仿真角度 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SBA1](#sba1) | Simulated Blimp Body-Frame accelerations | 飞艇机体加速度 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SBLM](#sblm) | Simulated Blimp Rotational Accelerations | 飞艇旋转加速度 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SBPH](#sbph) | Swift Health Data | Swift健康数据 | `\libraries\AP_GPS\LogStructure_SBP.h` |
| [SBRE](#sbre) | Swift Time Data | Swift时间数据 | `\libraries\AP_GPS\LogStructure_SBP.h` |
| [SCR](#scr) | Scripting runtime stats | 脚本运行时统计 | `\libraries\AP_Logger\LogStructure.h` |
| [SCTL](#sctl) | Simulated Glider Drop control outputs | 滑翔机投放控制输出 | `\libraries\SITL\SIM_Glider.cpp` |
| [SCVE](#scve) | Debug message for SCurve internal error | SCurve内部错误调试消息 | `\libraries\AP_Math\SCurve.cpp` |
| [SFA1](#sfa1) | Simulated Blimp Fin Angles | 飞艇舵面角度 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SFAN](#sfan) | Simulated Blimp Servo Angles | 飞艇舵机角度 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SFN](#sfn) | Simulated Blimp Fin Forces | 飞艇舵面力 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SFT](#sft) | Simulated Blimp Fin Thrust | 飞艇舵面推力 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SFV1](#sfv1) | Simulated Blimp Fin Velocities | 飞艇舵面速度 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SIDD](#sidd) | System ID data | 系统ID数据 | `\ArduCopter\Log.cpp` |
| [SIDS](#sids) | System ID settings | 系统ID设置 | `\ArduCopter\Log.cpp` |
| [SIM](#sim) | SITL simulator state | SITL仿真器状态 | `\libraries\AP_Logger\LogStructure.h` |
| [SIM2](#sim2) | Additional simulator state | 附加仿真器状态 | `\libraries\SITL\SIM_Aircraft.cpp` |
| [SITL](#sitl) | Simulation data | 仿真数据 | `\libraries\SITL\SIM_Aircraft.cpp` |
| [SL2](#sl2) | More Simulated Glider Dropped Calculations | 更多滑翔机投放计算 | `\libraries\SITL\SIM_Glider.cpp` |
| [SLD](#sld) | Simulated Glider Dropped Calculations | 滑翔机投放计算 | `\libraries\SITL\SIM_Glider.cpp` |
| [SLUP](#slup) | Slung payload | 悬挂载荷 | `\libraries\SITL\SIM_SlungPayload.cpp` |
| [SLV1](#slv1) | Log data received from JSON simulator 1 | JSON仿真器日志数据1 | `\libraries\SITL\SIM_JSON_Master.cpp` |
| [SLV2](#slv2) | Log data received from JSON simulator 2 | JSON仿真器日志数据2 | `\libraries\SITL\SIM_JSON_Master.cpp` |
| [SMGC](#smgc) | Simulated Blimp Mass and COG | 飞艇质量和重心 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SMOO](#smoo) | Smoothed sensor data fed to EKF to avoid inconsistencies | 平滑传感器数据（输入EKF） | `\libraries\SITL\SIM_Aircraft.cpp` |
| [SMVZ](#smvz) | Simulated Volz servo information | Volz舵机仿真信息 | `\libraries\SITL\SIM_Volz.cpp` |
| [SOAR](#soar) | Logged data from soaring feature | 翱翔功能日志数据 | `\libraries\AP_Soaring\AP_Soaring.cpp` |
| [SORC](#sorc) | Soaring Cruise-phase data | 翱翔巡航阶段数据 | `\libraries\AP_Soaring\AP_Soaring.cpp` |
| [SRT1](#srt1) | Simulated Blimp Rotational forces | 飞艇旋转力 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SRT2](#srt2) | Transformed Simulated Blimp Rotational forces | 变换后的飞艇旋转力 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SRT3](#srt3) | Simulated Blimp Torques | 飞艇扭矩 | `\libraries\SITL\SIM_Blimp.cpp` |
| [SRTL](#srtl) | SmartRTL statistics | SmartRTL统计 | `\libraries\AP_Logger\LogStructure.h` |
| [SSAN](#ssan) | Simulated Blimp Servo Inputs | 飞艇舵机输入 | `\libraries\SITL\SIM_Blimp.cpp` |
| [STAK](#stak) | Stack information | 堆栈信息 | `\libraries\AP_Logger\LogStructure.h` |
| [STAT](#stat) | Current status of the aircraft | 飞行器当前状态 | `\ArduPlane\Log.cpp` |
| [STER](#ster) | Steering related messages | 转向相关消息 | `\Rover\Log.cpp` |
| [SURF](#surf) | Surface distance measurement | 表面距离测量 | `\libraries\AP_SurfaceDistance\AP_SurfaceDistance.cpp` |
| [SWSH](#swsh) | Helicopter swashplate logging | 直升机旋翼头日志 | `\libraries\AP_Motors\AP_MotorsHeli_Swash.cpp` |
| [TCLR](#tclr) | Temperature Calibration Information | 温度校准信息 | `\libraries\AP_InertialSensor\AP_InertialSensor_tempcal.cpp` |
| [TEC2](#tec2) | Additional information about the Total Energy Control System | 总能量控制系统附加信息 | `\libraries\AP_TECS\AP_TECS.cpp` |
| [TEC3](#tec3) | Additional additional information about the Total Energy Control Syste | 总能量控制系统附加信息 | `\libraries\AP_TECS\AP_TECS.cpp` |
| [TEC4](#tec4) | Additional additional additional information about the Total Energy Co | 总能量控制系统附加信息 | `\libraries\AP_TECS\AP_TECS.cpp` |
| [TECS](#tecs) | Information about the Total Energy Control System | 总能量控制系统信息 | `\libraries\AP_TECS\AP_TECS.cpp` |
| [TEMP](#temp) | Temperature Sensor Data | 温度传感器数据 | `\libraries\AP_TemperatureSensor\AP_TemperatureSensor_Backend.cpp` |
| [TERR](#terr) | Terrain database information | 地形数据库信息 | `\libraries\AP_Logger\LogStructure.h` |
| [TETH](#teth) | Tether state | 系绳状态 | `\libraries\SITL\SIM_Tether.cpp` |
| [THR](#thr) | Throttle related messages | 油门相关消息 | `\Rover\Log.cpp` |
| [THRO](#thro) | Throw Mode messages | 抛投模式消息 | `\ArduCopter\mode_throw.cpp` |
| [THST](#thst) | Maximum thrust limitation based on battery voltage in Toy Mode | Toy模式基于电池电压的最大推力限制 | `\ArduCopter\toy_mode.cpp` |
| [TILT](#tilt) | Tiltrotor tilt values | 倾斜旋翼倾斜值 | `\ArduPlane\Log.cpp` |
| [TRIG](#trig) | Camera shutter information | 相机快门信息 | `\libraries\AP_Camera\LogStructure.h` |
| [TRMP](#trmp) | Torqeedo Motor Param | Torqeedo电机参数 | `\libraries\AP_Torqeedo\AP_Torqeedo_TQBus.cpp` |
| [TRMS](#trms) | Torqeedo Motor Status | Torqeedo电机状态 | `\libraries\AP_Torqeedo\AP_Torqeedo_TQBus.cpp` |
| [TRQD](#trqd) | Torqeedo Status | Torqeedo状态 | `\libraries\AP_Torqeedo\AP_Torqeedo_TQBus.cpp` |
| [TRSE](#trse) | Torqeedo System Setup | Torqeedo系统设置 | `\libraries\AP_Torqeedo\AP_Torqeedo_TQBus.cpp` |
| [TRST](#trst) | Torqeedo System State | Torqeedo系统状态 | `\libraries\AP_Torqeedo\AP_Torqeedo_TQBus.cpp` |
| [TSIT](#tsit) | tailsitter speed scailing values | 倾转翼速度缩放值 | `\ArduPlane\Log.cpp` |
| [TSYN](#tsyn) | Time synchronisation response information | 时间同步响应信息 | `\libraries\AP_Logger\LogStructure.h` |
| [UART](#uart) | UART stats | UART统计 | `\libraries\AP_HAL\LogStructure.h` |
| [UBX1](#ubx1) | uBlox-specific GPS information (part 1) | uBlox特定GPS信息（第1部分） | `\libraries\AP_GPS\LogStructure.h` |
| [UBX2](#ubx2) | uBlox-specific GPS information (part 2) | uBlox特定GPS信息（第2部分） | `\libraries\AP_GPS\LogStructure.h` |
| [UBXT](#ubxt) | uBlox specific UBX-TIM-TM2 logging, see uBlox interface description | uBlox UBX-TIM-TM2日志 | `\libraries\AP_GPS\AP_GPS_UBLOX.cpp` |
| [UNIT](#unit) | Message mapping from single character to SI unit | 单字符到SI单位的映射 | `\libraries\AP_Logger\LogStructure.h` |
| [VAR](#var) | Variometer data | variometer数据 | `\libraries\AP_Soaring\Variometer.cpp` |
| [VBAR](#vbar) | Information received from tracked vehicle; barometer data | 跟踪飞行器气压计数据 | `\AntennaTracker\Log.cpp` |
| [VER](#ver) | Ardupilot version | ArduPilot版本 | `\libraries\AP_Logger\LogStructure.h` |
| [VIBE](#vibe) | Processed (acceleration) vibration information | 处理后振动信息 | `\libraries\AP_InertialSensor\LogStructure.h` |
| [VISO](#viso) | Visual Odometry | 视觉里程计 | `\libraries\AP_VisualOdom\LogStructure.h` |
| [VISP](#visp) | Vision Position | 视觉位置 | `\libraries\AP_VisualOdom\LogStructure.h` |
| [VISV](#visv) | Vision Velocity | 视觉速度 | `\libraries\AP_VisualOdom\LogStructure.h` |
| [VNAT](#vnat) | VectorNav Attitude data | VectorNav姿态数据 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_VectorNav.cpp` |
| [VNIM](#vnim) | VectorNav IMU data | VectorNav IMU数据 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_VectorNav.cpp` |
| [VNKF](#vnkf) | VectorNav INS Kalman Filter data | VectorNav INS卡尔曼滤波数据 | `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_VectorNav.cpp` |
| [VPOS](#vpos) | Information received from tracked vehicle; barometer position data | 跟踪飞行器位置数据 | `\AntennaTracker\Log.cpp` |
| [VSTB](#vstb) | Log message for video stabilisation software such as Gyroflow | 视频稳定软件日志消息 | `\libraries\AP_AHRS\LogStructure.h` |
| [WDOG](#wdog) | Watchdog diagnostics | 看门狗诊断 | `\libraries\AP_HAL_ChibiOS\LogStructure.h` |
| [WENC](#wenc) | Wheel encoder measurements | 轮编码器测量 | `\libraries\AP_Logger\LogStructure.h` |
| [WINC](#winc) | Winch | 绞盘 | `\libraries\AP_Logger\LogStructure.h` |
| [WIND](#wind) | Windvane readings | 风向标读数 | `\libraries\AP_WindVane\AP_WindVane.cpp` |
| [XKF0](#xkf0) | EKF3 beacon sensor diagnostics | EKF3信标传感器诊断 | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKF1](#xkf1) | EKF3 estimator outputs | EKF3估计器输出 | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKF2](#xkf2) | EKF3 estimator secondary outputs | EKF3估计器次级输出 | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKF3](#xkf3) | EKF3 innovations | EKF3新息 | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKF4](#xkf4) | EKF3 variances.  SV, SP, SH and SM are probably best described as 'Squ | EKF3方差 | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKF5](#xkf5) | EKF3 Sensor innovations (primary core) and general dumping ground | EKF3传感器新息（主核心） | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKFD](#xkfd) | EKF3 Body Frame Odometry errors | EKF3机体里程计误差 | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKFM](#xkfm) | EKF3 diagnostic data for on-ground-and-not-moving check | EKF3地面静止诊断数据 | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKFS](#xkfs) | EKF3 sensor selection | EKF3传感器选择 | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKQ](#xkq) | EKF3 quaternion defining the rotation from NED to XYZ (autopilot) axes | EKF3四元数（NED到机体轴旋转） | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKT](#xkt) | EKF3 timing information | EKF3时序信息 | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKTV](#xktv) | EKF3 Yaw Estimator States | EKF3偏航估计器状态 | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKV1](#xkv1) | EKF3 State variances (primary core) | EKF3状态方差（主核心） | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKV2](#xkv2) | more EKF3 State Variances (primary core) | EKF3状态方差（主核心） | `\libraries\AP_NavEKF3\LogStructure.h` |
| [XKY0](#xky0) | EKF Yaw Estimator States | EKF偏航估计器状态 | `\libraries\AP_NavEKF\LogStructure.h` |
| [XKY1](#xky1) | EKF Yaw Estimator Innovations | EKF偏航估计器新息 | `\libraries\AP_NavEKF\LogStructure.h` |

### ACC

- **Description:** IMU accelerometer data
- **Source:** `\libraries\AP_InertialSensor\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间（微秒） |
| I | accelerometer sensor instance number | 加速度计传感器实例编号 |
| SampleUS | time since system startup this sample was taken | 采样时间戳 |
| AccX | acceleration along X axis | X轴加速度 |
| AccY | acceleration along Y axis | Y轴加速度 |
| AccZ | acceleration along Z axis | Z轴加速度 |

---

### ADSB

- **Description:** Automatic Dependent Serveillance - Broadcast detected vehicle information
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间（微秒） |
| ICAO_address | Transponder address | 应答机地址 |
| Lat | Vehicle latitude | 飞行器纬度 |
| Lng | Vehicle longitude | 飞行器经度 |
| Alt | Vehicle altitude | 飞行器高度 |
| Heading | Vehicle heading | 飞行器航向 |
| Hor_vel | Vehicle horizontal velocity | 飞行器水平速度 |
| Ver_vel | Vehicle vertical velocity | 飞行器垂直速度 |
| Squark | Transponder squawk code | 应答机应答码 |

---

### AETR

- **Description:** Normalised pre-mixer control surface outputs
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间（微秒） |
| Ail | Pre-mixer value for aileron output (between -4500 and 4500) | 混控前副翼输出值 |
| Elev | Pre-mixer value for elevator output (between -4500 and 4500) | 混控前升降舵输出值 |
| Thr | Pre-mixer value for throttle output (between -100 and 100) | 混控前油门输出值 |
| Rudd | Pre-mixer value for rudder output (between -4500 and 4500) | 混控前方向舵输出值 |
| Flap | Pre-mixer value for flaps output (between 0 and 100) | 混控前襟翼输出值 |
| Steer | Pre-mixer value for steering output (between -4500 and 4500) | 混控前转向输出值 |
| SS | Surface movement / airspeed scaling value | 表面运动/空速比例值 |

---

### AHR2

- **Description:** Backup AHRS data
- **Source:** `\libraries\AP_AHRS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间（微秒） |
| Roll | Estimated roll | 横滚角估计值 |
| Pitch | Estimated pitch | 俯仰角估计值 |
| Yaw | Estimated yaw | 偏航角估计值 |
| Alt | Estimated altitude | 高度估计值 |
| Lat | Estimated latitude | 纬度估计值 |
| Lng | Estimated longitude | 经度估计值 |
| Q1 | Estimated attitude quaternion component 1 | 姿态四元数分量1 |
| Q2 | Estimated attitude quaternion component 2 | 姿态四元数分量2 |
| Q3 | Estimated attitude quaternion component 3 | 姿态四元数分量3 |
| Q4 | Estimated attitude quaternion component 4 | 姿态四元数分量4 |

---

### AIS1

- **Description:** Contents of 'position report' AIS message, see: https://gpsd.gitlab.io/gpsd/AIVDM.html#_types_1_2_and_3_position_report_class_a
- **Source:** `\libraries\AP_AIS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| US | Time since system startup | 系统启动后的时间 |
| typ | Message Type | 消息类型 |
| rep | Repeat Indicator | 重复指示器 |
| mmsi | MMSI | 海上移动识别码 |
| nav | Navigation Status | 航行状态 |
| rot | Rate of Turn (ROT) | 转向率 |
| sog | Speed Over Ground (SOG) | 对地速度 |
| pos | Position Accuracy | 位置精度 |
| lon | Longitude | 经度 |
| lat | Latitude | 纬度 |
| cog | Course Over Ground (COG) | 对地航向 |
| hed | True Heading (HDG) | 真航向 |
| sec | Time Stamp | 时间戳 |
| man | Maneuver Indicator | 机动指示器 |
| raim | RAIM flag | RAIM标志 |
| rad | Radio status | 无线电状态 |

---

### AIS4

- **Description:** Contents of 'Base Station Report' AIS message, see: https://gpsd.gitlab.io/gpsd/AIVDM.html#_type_4_base_station_report
- **Source:** `\libraries\AP_AIS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| US | Time since system startup | 系统启动后的时间 |
| rep | Repeat Indicator | 重复指示器 |
| mmsi | MMSI | 海上移动识别码 |
| year | Year (UTC) | 年（UTC） |
| mth | Month (UTC) | 月（UTC） |
| day | Day (UTC) | 日（UTC） |
| h | Hour (UTC) | 时（UTC） |
| m | Minute (UTC) | 分（UTC） |
| s | Second (UTC) | 秒（UTC） |
| fix | Fix quality | 定位质量 |
| lon | Longitude | 经度 |
| lat | Latitude | 纬度 |
| epfd | Type of EPFD | EPFD类型 |
| raim | RAIM flag | RAIM标志 |
| rad | Radio status | 无线电状态 |

---

### AIS5

- **Description:** Contents of 'static and voyage related data' AIS message, see: https://gpsd.gitlab.io/gpsd/AIVDM.html#_type_5_static_and_voyage_related_data
- **Source:** `\libraries\AP_AIS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| US | Time since system startup | 系统启动后的时间 |
| rep | Repeat Indicator | 重复指示器 |
| mmsi | MMSI | 海上移动识别码 |
| ver | AIS Version | AIS版本 |
| imo | IMO Number | IMO编号 |
| cal | Call Sign | 呼号 |
| nam | Vessel Name | 船名 |
| typ | Ship Type | 船舶类型 |
| bow | Dimension to Bow | 船首方向尺寸 |
| stn | Dimension to Stern | 船尾方向尺寸 |
| prt | Dimension to Port | 左舷方向尺寸 |
| str | Dimension to Starboard | 右舷方向尺寸 |
| fix | Position Fix Type | 定位类型 |
| dght | Draught | 吃水深度 |
| dst | Destination | 目的地 |
| dte | DTE | 数据终端就绪 |

---

### AISR

- **Description:** Raw AIS AVDIM messages contents, see: https://gpsd.gitlab.io/gpsd/AIVDM.html#_aivdmaivdo_sentence_layer
- **Source:** `\libraries\AP_AIS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间（微秒） |
| num | count of fragments in the currently accumulating message | 当前累积消息的片段数 |
| total | fragment number of this sentence | 此句子的片段编号 |
| ID | sequential message ID for multi-sentence messages | 多句消息的顺序消息ID |
| payload | data payload | 数据载荷 |

---

### ANG

- **Description:** Attitude control attitude
- **Source:** `\libraries\AC_AttitudeControl\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Timestamp of the current Attitude loop | 当前姿态循环时间戳 |
| DesRoll | vehicle desired roll | 横滚期望值 |
| Roll | achieved vehicle roll | 横滚实际值 |
| DesPitch | vehicle desired pitch | 俯仰期望值 |
| Pitch | achieved vehicle pitch | 俯仰实际值 |
| DesYaw | vehicle desired yaw | 偏航期望值 |
| Yaw | achieved vehicle yaw | 偏航实际值 |
| Dt | attitude delta time | 姿态时间增量 |

---

### AOA

- **Description:** Angle of attack and Side Slip Angle values
- **Source:** `\libraries\AP_AHRS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| AOA | Angle of Attack calculated from airspeed, wind vector,velocity vector | 攻角（由空速、风矢量、速度矢量计算） |
| SSA | Side Slip Angle calculated from airspeed, wind vector,velocity vector | 侧滑角（由空速、风矢量、速度矢量计算） |

---

### ARHS

- **Description:** helicopter AutoRotation Head Speed (ARHS) controller information
- **Source:** `\libraries\AC_Autorotation\AC_Autorotation.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tar | Normalised target head speed | 标准化旋翼目标转速 |
| Act | Normalised measured head speed | 标准化旋翼实际转速 |
| Err | Head speed controller error | 旋翼速度控制器误差 |
| P | P-term for head speed controller response | P项（响应） |
| FF | FF-term for head speed controller response | 前馈项（响应） |

---

### ARM

- **Description:** Arming status changes
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| ArmState | true if vehicle is now armed | 电机是否已解锁 |
| ArmChecks | arming bitmask at time of arming [Bitmask: AP_Arming::Check] | 解锁时的检查位掩码 |
| Forced | true if arm/disarm was forced | 是否强制解锁/上锁 |
| Method | method used for arming [Enum: AP_Arming::Method] | 解锁方式 |

---

### AROT

- **Description:** Helicopter AutoROTation (AROT) information
- **Source:** `\libraries\AC_Autorotation\AC_Autorotation.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| LR | Landed Reason state flags [Bitmask: AC_Autorotation_Landed_Reason] | 着陆原因状态标志 |

---

### ARSC

- **Description:** Helicopter AutoRotation Speed Controller (ARSC) information
- **Source:** `\libraries\AC_Autorotation\AC_Autorotation.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Des | Desired forward velocity | 期望前进速度 |
| Tar | Target forward velocity | 目标前进速度 |
| Act | Measured forward velocity | 实际前进速度 |
| P | Velocity to acceleration P-term component | P项（速度转加速度） |
| I | Velocity to acceleration I-term component | I项（速度转加速度） |
| D | Velocity to acceleration D-term component | D项（速度转加速度） |
| FF | Velocity to acceleration feed forward component | 前馈项（速度转加速度） |
| Lim | Accel limit flag | 加速度限制标志 |
| FA | Forward acceleration target | 前进加速度目标 |
| LA | Lateral acceleration target | 侧向加速度目标 |

---

### ARSP

- **Description:** Airspeed sensor data
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | Airspeed sensor instance number | 空速传感器实例编号 |
| Airspeed | Current airspeed | 当前空速 |
| DiffPress | Pressure difference between static and dynamic port | 静压与动压差 |
| Temp | Temperature used for calculation | 计算所用温度 |
| RawPress | Raw pressure less offset | 原始气压（减去偏移） |
| Offset | Offset from parameter | 参数偏移量 |
| U | True if sensor is being used | 是否正在使用该传感器 |
| H | True if sensor is healthy | 传感器是否健康 |
| Hp | Probability sensor is healthy | 传感器健康概率 |
| TR | innovation test ratio | 创新检验比率 |
| Pri | True if sensor is the primary sensor | 是否为主传感器 |

---

### ASM1

- **Description:** AirSim simulation data
- **Source:** `\libraries\SITL\SIM_AirSim.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| TUS | Simulation's timestamp | 仿真时间戳 |
| R | Simulation's roll | 仿真横滚角 |
| P | Simulation's pitch | 仿真俯仰角 |
| Y | Simulation's yaw | 仿真偏航角 |
| GX | Simulated gyroscope, X-axis | 仿真陀螺仪X轴 |
| GY | Simulated gyroscope, Y-axis | 仿真陀螺仪Y轴 |
| GZ | Simulated gyroscope, Z-axis | 仿真陀螺仪Z轴 |

---

### ASM2

- **Description:** More AirSim simulation data
- **Source:** `\libraries\SITL\SIM_AirSim.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| AX | simulation's acceleration, X-axis | 仿真加速度X轴 |
| AY | simulation's acceleration, Y-axis | 仿真加速度Y轴 |
| AZ | simulation's acceleration, Z-axis | 仿真加速度Z轴 |
| VX | simulation's velocity, X-axis | 仿真速度X轴 |
| VY | simulation's velocity, Y-axis | 仿真速度Y轴 |
| VZ | simulation's velocity, Z-axis | 仿真速度Z轴 |
| PX | simulation's position, X-axis | 仿真位置X轴 |
| PY | simulation's position, Y-axis | 仿真位置Y轴 |
| PZ | simulation's position, Z-axis | 仿真位置Z轴 |
| Alt | simulation's gps altitude | 仿真GPS高度 |
| SD | simulation's earth-frame speed-down | 仿真地球坐标系下沉速度 |

---

### ATDE

- **Description:** AutoTune data packet
- **Source:** `\libraries\AC_AutoTune\AC_AutoTune_Multi.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Angle | current angle | 当前角度 |
| Rate | current angular rate | 当前角速率 |

---

### ATDH

- **Description:** Heli AutoTune data packet
- **Source:** `\libraries\AC_AutoTune\AC_AutoTune_Heli.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Cmd | current motor command | 当前电机指令 |
| TRate | current target angular rate | 目标角速率 |
| Rate | current angular rate | 实际角速率 |
| TAng | current target angle | 目标角度 |
| Ang | current angle | 当前角度 |

---

### ATNH

- **Description:** Heli AutoTune
- **Source:** `\libraries\AC_AutoTune\AC_AutoTune_Heli.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Axis | which axis is currently being tuned | 当前调参轴 |
| TuneStep | step in autotune process | 自动调参步骤 |
| Freq | target dwell frequency | 目标驻留频率 |
| Gain | measured gain of dwell | 测量到的驻留增益 |
| Phase | measured phase of dwell | 测量到的驻留相位 |
| RFF | new rate gain FF term | 速率前馈项新值 |
| RP | new rate gain P term | 速率比例项新值 |
| RD | new rate gain D term | 速率微分项新值 |
| SP | new angle P term | 角度比例项新值 |
| ACC | new max accel term | 最大加速度新值 |

---

### ATRP

- **Description:** Plane AutoTune
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Axis | tuning axis | 调参轴 |
| State | tuning state | 调参状态 |
| Sur | control surface deflection | 舵面偏转量 |
| PSlew | P slew rate | P项变化率 |
| DSlew | D slew rate | D项变化率 |
| FF0 | FF value single sample | 前馈值单次采样 |
| FF | FF value | 前馈值 |
| P | P value | 比例项值 |
| I | I value | 积分项值 |
| D | D value | 微分项值 |
| Action | action taken | 采取的动作 |
| RMAX | Rate maximum | 最大速率 |
| TAU | time constant | 时间常数 |

---

### ATSC

- **Description:** Scale factors for attitude controller
- **Source:** `\libraries\AP_AHRS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| AngPScX | Angle P scale X | 角度P比例X |
| AngPScY | Angle P scale Y | 角度P比例Y |
| AngPScZ | Angle P scale Z | 角度P比例Z |
| PDScX | PD scale X | PD比例X |
| PDScY | PD scale Y | PD比例Y |
| PDScZ | PD scale Z | PD比例Z |

---

### ATSH

- **Description:** Heli AutoTune Sweep packet
- **Source:** `\libraries\AC_AutoTune\AC_AutoTune_Heli.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| freq_m | current frequency for motor input to rate | 电机输入到速率的当前频率 |
| gain_m | current response gain for motor input to rate | 电机输入到速率的当前响应增益 |
| phase_m | current response phase for motor input to rate | 电机输入到速率的当前响应相位 |
| freq_t | current frequency for target rate to rate | 目标速率到速率的当前频率 |
| gain_t | current response gain for target rate to rate | 目标速率到速率的当前响应增益 |
| phase_t | current response phase for target rate to rate | 目标速率到速率的当前响应相位 |

---

### ATT

- **Description:** Canonical vehicle attitude
- **Source:** `\libraries\AP_AHRS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| DesRoll | vehicle desired roll | 期望横滚角 |
| Roll | achieved vehicle roll | 实际横滚角 |
| DesPitch | vehicle desired pitch | 期望俯仰角 |
| Pitch | achieved vehicle pitch | 实际俯仰角 |
| DesYaw | vehicle desired yaw | 期望偏航角 |
| Yaw | achieved vehicle yaw | 实际偏航角 |
| AEKF | active EKF type | 当前EKF类型 |

---

### ATUN

- **Description:** Copter/QuadPlane AutoTune
- **Source:** `\libraries\AC_AutoTune\AC_AutoTune_Multi.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Axis | which axis is currently being tuned | 当前调参轴 |
| TuneStep | step in autotune process | 自动调参步骤 |
| Targ | target angle or rate, depending on tuning step | 目标角度或速率（取决于调参步骤） |
| Min | measured minimum target angle or rate | 测量最小目标值 |
| Max | measured maximum target angle or rate | 测量最大目标值 |
| RP | new rate gain P term | 速率P项新值 |
| RD | new rate gain D term | 速率D项新值 |
| SP | new angle P term | 角度P项新值 |
| ddt | maximum measured twitching acceleration | 最大测量抖动加速度 |

---

### AUXF

- **Description:** Auxiliary function invocation information
- **Source:** `\libraries\RC_Channel\RC_Channel.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| function | ID of triggered function [Enum: RC_Channel::AUX_FUNC] | 触发功能ID |
| pos | switch position when function triggered [Enum: RC_Channel::AuxSwitchPos] | 功能触发时开关位置 |
| source | source of auxiliary function invocation [Enum: RC_Channel::AuxFuncTrigger::Source] | 辅助功能触发源 |
| index | index within source. 0 indexed. Invalid for scripting. | 源内索引（0起始） |
| result | true if function was successful | 功能是否成功执行 |

---

### BARD

- **Description:** Barometer dynamic data
- **Source:** `\libraries\AP_Baro\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | barometer sensor instance number | 气压计传感器实例编号 |
| DynPrX | calculated dynamic pressure in the bodyframe X-axis | 机体坐标系X轴动压 |
| DynPrY | calculated dynamic pressure in the bodyframe Y-axis | 机体坐标系Y轴动压 |
| DynPrZ | calculated dynamic pressure in the bodyframe Z-axis | 机体坐标系Z轴动压 |

---

### BARO

- **Description:** Gathered Barometer data
- **Source:** `\libraries\AP_Baro\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | barometer sensor instance number | 气压计传感器实例编号 |
| Alt | calculated altitude | 计算高度 |
| AltAMSL | altitude AMSL | 平均海平面高度 |
| Press | measured atmospheric pressure | 测量大气压 |
| Temp | measured atmospheric temperature | 测量大气温度 |
| CRt | derived climb rate from primary barometer | 主气压计计算的爬升率 |
| SMS | time last sample was taken | 上次采样时间 |
| Offset | raw adjustment of barometer altitude, zeroed on calibration, possibly set by GCS | 气压高度原始调整值 |
| GndTemp | temperature on ground, specified by parameter or measured while on ground | 地面温度 |
| H | true if barometer is considered healthy | 气压计是否健康 |
| CPress | compensated atmospheric pressure | 补偿后大气压 |

---

### BAT

- **Description:** Gathered battery data
- **Source:** `\libraries\AP_BattMonitor\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Inst | battery instance number | 电池实例编号 |
| Volt | measured voltage | 测量电压 |
| VoltR | estimated resting voltage | 估计静置电压 |
| Curr | measured current | 测量电流 |
| CurrTot | consumed Ah, current * time | 消耗安时 |
| EnrgTot | consumed Wh, energy this battery has expended | 消耗瓦时 |
| Temp | measured temperature | 测量温度 |
| Res | estimated battery resistance | 估计电池内阻 |
| RemPct | remaining percentage | 剩余百分比 |
| H | health | 健康状态 |
| SH | state of health percentage.  0 if unknown | 健康状态百分比 |

---

### BBX1

- **Description:** BlackBox data1
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Lat | Latitude | 纬度 |
| Lon | Longitude | 经度 |
| Alt | altitude above sea level | 海平面高度 |
| Roll | euler roll | 横滚角 |
| Pitch | euler pitch | 俯仰角 |
| Yaw | euler yaw | 偏航角 |
| VN | velocity north | 北向速度 |
| VE | velocity east | 东向速度 |
| VD | velocity down | 下沉速度 |

---

### BBX2

- **Description:** BlackBox data2
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| GyrX | X axis gyro | 陀螺仪X轴 |
| GyrY | Y axis gyro | 陀螺仪Y轴 |
| GyrZ | Z axis gyro | 陀螺仪Z轴 |
| AccX | accel X axis (front) | 加速度计X轴（前） |
| AccY | accel Y axis (right) | 加速度计Y轴（右） |
| AccZ | accel Z axis (down) | 加速度计Z轴（下） |

---

### BCL

- **Description:** Battery cell voltage information
- **Source:** `\libraries\AP_BattMonitor\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Instance | battery instance number | 电池实例编号 |
| Volt | battery voltage | 电池电压 |
| V1 | first cell voltage | 第1节电芯电压 |
| V2 | second cell voltage | 第2节电芯电压 |
| V3 | third cell voltage | 第3节电芯电压 |
| V4 | fourth cell voltage | 第4节电芯电压 |
| V5 | fifth cell voltage | 第5节电芯电压 |
| V6 | sixth cell voltage | 第6节电芯电压 |
| V7 | seventh cell voltage | 第7节电芯电压 |
| V8 | eighth cell voltage | 第8节电芯电压 |
| V9 | ninth cell voltage | 第9节电芯电压 |
| V10 | tenth cell voltage | 第10节电芯电压 |
| V11 | eleventh cell voltage | 第11节电芯电压 |
| V12 | twelfth cell voltage | 第12节电芯电压 |

---

### BCL2

- **Description:** Battery cell voltage information
- **Source:** `\libraries\AP_BattMonitor\AP_BattMonitor_Logging.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Instance | battery instance number | 电池实例编号 |
| V13 | thirteenth cell voltage | 第13节电芯电压 |
| V14 | fourteenth cell voltage | 第14节电芯电压 |

---

### BCN

- **Description:** Beacon information
- **Source:** `\libraries\AP_Beacon\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Health | True if beacon sensor is healthy | 信标传感器是否健康 |
| Cnt | Number of beacons being used | 使用中的信标数量 |
| D0 | Distance to first beacon | 到第一信标距离 |
| D1 | Distance to second beacon | 到第二信标距离 |
| D2 | Distance to third beacon | 到第三信标距离 |
| D3 | Distance to fourth beacon | 到第四信标距离 |
| PosX | Calculated beacon position, x-axis | 信标计算位置X轴 |
| PosY | Calculated beacon position, y-axis | 信标计算位置Y轴 |
| PosZ | Calculated beacon position, z-axis | 信标计算位置Z轴 |

---

### CAFD

- **Description:** CANFD Frame
- **Source:** `\libraries\AP_CANManager\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Bus | bus number | 总线编号 |
| Id | frame identifier | 帧标识符 |
| DLC | data length code | 数据长度码 |
| D0 | data 0 | 数据字节0 |
| D1 | data 1 | 数据字节1 |
| D2 | data 2 | 数据字节2 |
| D3 | data 3 | 数据字节3 |
| D4 | data 4 | 数据字节4 |
| D5 | data 5 | 数据字节5 |
| D6 | data 6 | 数据字节6 |
| D7 | data 7 | 数据字节7 |

---

### CAM

- **Description:** Camera shutter information
- **Source:** `\libraries\AP_Camera\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | Instance number | 实例编号 |
| Img | Image number | 图像编号 |
| GPSTime | milliseconds since start of GPS week | GPS周内时间（毫秒） |
| GPSWeek | weeks since 5 Jan 1980 | GPS周数 |
| Lat | current latitude | 当前纬度 |
| Lng | current longitude | 当前经度 |
| Alt | current altitude | 当前高度 |
| RelAlt | current altitude relative to home | 相对家的高度 |
| GPSAlt | altitude as reported by GPS | GPS报告的高度 |
| R | current vehicle roll | 当前横滚角 |
| P | current vehicle pitch | 当前俯仰角 |
| Y | current vehicle yaw | 当前偏航角 |

---

### CAND

- **Description:** Info from GetNodeInfo request
- **Source:** `\libraries\AP_DroneCAN\AP_DroneCAN_DNA_Server.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Driver | Driver index | 驱动索引 |
| NodeId | Node ID | 节点ID |
| UID1 | Hardware ID, part 1 | 硬件ID第1部分 |
| UID2 | Hardware ID, part 2 | 硬件ID第2部分 |
| Name | Name string | 名称字符串 |
| Major | major revision id | 主版本号 |
| Minor | minor revision id | 次版本号 |
| Version | AP_Periph git hash | AP_Periph git哈希值 |

---

### CANF

- **Description:** CAN Frame
- **Source:** `\libraries\AP_CANManager\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Bus | bus number | 总线编号 |
| Id | frame identifier | 帧标识符 |
| DLC | data length code | 数据长度码 |
| B0 | byte 0 | 字节0 |
| B1 | byte 1 | 字节1 |
| B2 | byte 2 | 字节2 |
| B3 | byte 3 | 字节3 |
| B4 | byte 4 | 字节4 |
| B5 | byte 5 | 字节5 |
| B6 | byte 6 | 字节6 |
| B7 | byte 7 | 字节7 |

---

### CANS

- **Description:** CAN Bus Statistics
- **Source:** `\libraries\AP_DroneCAN\AP_DroneCAN.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | driver index | 驱动索引 |
| T | transmit success count | 发送成功计数 |
| Trq | transmit request count | 发送请求计数 |
| Trej | transmit reject count | 发送拒绝计数 |
| Tov | transmit overflow count | 发送溢出计数 |
| Tto | transmit timeout count | 发送超时计数 |
| Tab | transmit abort count | 发送中止计数 |
| R | receive count | 接收计数 |
| Rov | receive overflow count | 接收溢出计数 |
| Rer | receive error count | 接收错误计数 |
| Bo | bus offset error count | 总线偏移错误计数 |
| Etx | ESC successful send count | ESC发送成功计数 |
| Stx | Servo successful send count | 舵机发送成功计数 |
| Ftx | ESC/Servo failed-to-send count | ESC/舵机发送失败计数 |

---

### CC

- **Description:** Custom Controller data
- **Source:** `\libraries\AC_CustomControl\AC_CustomControl.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Type | controller type [Enum: AC_CustomControl::CustomControlType] | 控制器类型 |
| Act | true if controller is active | 控制器是否激活 |

---

### CMD

- **Description:** Uploaded mission command information
- **Source:** `\libraries\AP_Mission\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| CTot | Total number of mission commands | 任务命令总数 |
| CNum | This command's offset in mission | 此命令在任务中的偏移 |
| CId | Command type | 命令类型 |
| Prm1 | Parameter 1 | 参数1 |
| Prm2 | Parameter 2 | 参数2 |
| Prm3 | Parameter 3 | 参数3 |
| Prm4 | Parameter 4 | 参数4 |
| Lat | Command latitude | 命令纬度 |
| Lng | Command longitude | 命令经度 |
| Alt | Command altitude | 命令高度 |
| Frame | Frame used for position | 位置框架 |

---

### CRSE

- **Description:** Cruise Learn messages
- **Source:** `\Rover\cruise_learn.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| State | True if Cruise Learn has started | 巡航学习是否已开始 |
| Speed | Determined target Cruise speed in auto missions | 自动任务中目标巡航速度 |
| Throttle | Determined base throttle percentage to be used in auto missions | 自动任务中基础油门百分比 |

---

### CSRV

- **Description:** Servo feedback data
- **Source:** `\libraries\AP_Servo_Telem\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | Servo number this data relates to | 舵机编号 |
| Pos | Current servo position | 当前舵机位置 |
| Force | Force being applied | 施加的力 |
| Speed | Current servo movement speed | 当前舵机移动速度 |
| Pow | Amount of rated power being applied | 额定功率施加量 |
| PosCmd | commanded servo position | 舵机位置指令 |
| V | Voltage | 电压 |
| A | Current | 电流 |
| MotT | motor temperature | 电机温度 |
| PCBT | PCB temperature | PCB温度 |
| Err | error flags | 错误标志 |

---

### CTUN

- **Description:** Control Tuning information
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| ThI | throttle input | 油门输入 |
| ABst | angle boost | 角度增强 |
| ThO | throttle output | 油门输出 |
| ThH | calculated hover throttle | 计算悬停油门 |
| DAlt | desired altitude | 期望高度 |
| Alt | achieved altitude | 实际高度 |
| BAlt | barometric altitude | 气压高度 |
| DSAlt | desired rangefinder altitude | 期望测距仪高度 |
| SAlt | achieved rangefinder altitude | 实际测距仪高度 |
| TAlt | terrain altitude | 地形高度 |
| DCRt | desired climb rate | 期望爬升率 |
| CRt | climb rate | 实际爬升率 |

---

### D16

- **Description:** Generic 16-bit-signed-integer storage
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | Data type identifier | 数据类型标识符 |
| Value | Value | 值 |

---

### D32

- **Description:** Generic 32-bit-signed-integer storage
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | Data type identifier | 数据类型标识符 |
| Value | Value | 值 |

---

### DCM

- **Description:** DCM Estimator Data
- **Source:** `\libraries\AP_AHRS\AP_AHRS_DCM.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Roll | estimated roll | 估计横滚角 |
| Pitch | estimated pitch | 估计俯仰角 |
| Yaw | estimated yaw | 估计偏航角 |
| ErrRP | lowest estimated gyro drift error | 最低估计陀螺漂移误差 |
| ErrYaw | difference between measured yaw and DCM yaw estimate | 测量偏航与DCM估计偏差 |
| VWN | wind velocity, to-the-North component | 风速北向分量 |
| VWE | wind velocity, to-the-East component | 风速东向分量 |
| VWD | wind velocity, Up-to-Down component | 风速垂向分量 |

---

### DFLT

- **Description:** Generic float storage
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | Data type identifier | 数据类型标识符 |
| Value | Value | 值 |

---

### DMS

- **Description:** DataFlash-Over-MAVLink statistics
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| N | Current block number | 当前块编号 |
| Dp | Number of times we rejected a write to the backend | 拒绝写入后端次数 |
| RT | Number of blocks sent from the retry queue | 重试队列发送块数 |
| RS | Number of resends of unacknowledged data made | 未确认数据重发次数 |
| Fa | Average number of blocks on the free list | 空闲列表平均块数 |
| Fmn | Minimum number of blocks on the free list | 空闲列表最小块数 |
| Fmx | Maximum number of blocks on the free list | 空闲列表最大块数 |
| Pa | Average number of blocks on the pending list | 等待列表平均块数 |
| Pmn | Minimum number of blocks on the pending list | 等待列表最小块数 |
| Pmx | Maximum number of blocks on the pending list | 等待列表最大块数 |
| Sa | Average number of blocks on the sent list | 已发送列表平均块数 |
| Smn | Minimum number of blocks on the sent list | 已发送列表最小块数 |
| Smx | Maximum number of blocks on the sent list | 已发送列表最大块数 |

---

### DOCK

- **Description:** Dock mode target information
- **Source:** `\Rover\mode_dock.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| DockX | Docking Station position, X-Axis |  docking station 位置X轴 |
| DockY | Docking Station position, Y-Axis | docking station 位置Y轴 |
| DockDist | Distance to docking station | 到 docking station 距离 |
| TPosX | Current Position Target, X-Axis | 当前位置目标X轴 |
| TPosY | Current Position Target, Y-Axis | 当前位置目标Y轴 |
| DSpd | Desired speed | 期望速度 |
| DTrnRt | Desired Turn Rate | 期望转向速率 |

---

### DPTH

- **Description:** Depth messages on boats with downwards facing range finder
- **Source:** `\Rover\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Inst | Instance | 实例编号 |
| Lat | Latitude | 纬度 |
| Lng | Longitude | 经度 |
| Depth | Depth as detected by the sensor | 检测到的深度 |
| Temp | Temperature | 温度 |

---

### DSF

- **Description:** Onboard logging statistics
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Dp | Number of times we rejected a write to the backend | 拒绝写入后端次数 |
| Blk | Current block number | 当前块编号 |
| Bytes | Current write offset | 当前写入偏移 |
| FMn | Minimum free space in write buffer in last time period | 写缓冲区最小剩余空间 |
| FMx | Maximum free space in write buffer in last time period | 写缓冲区最大剩余空间 |
| FAv | Average free space in write buffer in last time period | 写缓冲区平均剩余空间 |

---

### DSTL

- **Description:** Deepstall Landing data
- **Source:** `\libraries\AP_Landing\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Stg | Deepstall landing stage | deep stall 着陆阶段 |
| THdg | Target heading | 目标航向 |
| Lat | Landing point latitude | 着陆点纬度 |
| Lng | Landing point longitude | 着陆点经度 |
| Alt | Landing point altitude | 着陆点高度 |
| XT | Crosstrack error | 偏航误差 |
| Travel | Expected travel distance vehicle will travel from this point | 预计继续飞行距离 |
| L1I | L1 controller crosstrack integrator value | L1控制器偏航积分项 |
| Loiter | wind estimate loiter angle flown | 风估计盘旋角度 |
| Des | Deepstall steering PID desired value | PID期望值 |
| P | Deepstall steering PID Proportional response component | PID比例项 |
| I | Deepstall steering PID Integral response component | PID积分项 |
| D | Deepstall steering PID Derivative response component | PID微分项 |

---

### DU16

- **Description:** Generic 16-bit-unsigned-integer storage
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | Data type identifier | 数据类型标识符 |
| Value | Value | 值 |

---

### DU32

- **Description:** Generic 32-bit-unsigned-integer storage
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | Data type identifier | 数据类型标识符 |
| Value | Value | 值 |

---

### EAHR

- **Description:** External AHRS data
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Roll | euler roll | 横滚角 |
| Pitch | euler pitch | 俯仰角 |
| Yaw | euler yaw | 偏航角 |
| VN | velocity north | 北向速度 |
| VE | velocity east | 东向速度 |
| VD | velocity down | 下沉速度 |
| Lat | latitude | 纬度 |
| Lon | longitude | 经度 |
| Alt | altitude AMSL | 平均海平面高度 |
| Flg | nav status flags | 导航状态标志 |

---

### EAHV

- **Description:** External AHRS variances
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Vel | velocity variance | 速度方差 |
| Pos | position variance | 位置方差 |
| Hgt | height variance | 高度方差 |
| MagX | magnetic variance, X | 磁力方差X |
| MagY | magnetic variance, Y | 磁力方差Y |
| MagZ | magnetic variance, Z | 磁力方差Z |
| TAS | true airspeed variance | 真空速方差 |

---

### ECYL

- **Description:** EFI per-cylinder information
- **Source:** `\libraries\AP_EFI\AP_EFI.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Inst | Cylinder this data belongs to | 气缸编号 |
| IgnT | Ignition timing | 点火正时 |
| InjT | Injection time | 喷油时间 |
| CHT | Cylinder head temperature | 气缸头温度 |
| EGT | Exhaust gas temperature | 排气温度 |
| Lambda | Estimated lambda coefficient (dimensionless ratio) | 空燃比系数 |
| CHT2 | Cylinder2 head temperature | 气缸2头温度 |
| EGT2 | Cylinder2 Exhaust gas temperature | 气缸2排气温度 |
| IDX | Index of the publishing ECU | 发布ECU索引 |

---

### EDT2

- **Description:** Status received from ESCs via Extended DShot telemetry v2
- **Source:** `\libraries\AP_ESC_Telem\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | microseconds since system startup | 系统启动后的时间（微秒） |
| Instance | ESC instance number | ESC实例编号 |
| Stress | current stress level (commutation effort), scaled to [0..255] | 当前应力水平 |
| MaxStress | maximum stress level (commutation effort) since arming, scaled to [0..15] | 最大应力水平 |
| Status | status bits [Bitmask: log_Edt2_Status] | 状态位 |

---

### EFI

- **Description:** Electronic Fuel Injection system data
- **Source:** `\libraries\AP_EFI\AP_EFI.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| LP | Reported engine load | 发动机负载 |
| Rpm | Reported engine RPM | 发动机转速 |
| SDT | Spark Dwell Time | 点火持续时间 |
| ATM | Atmospheric pressure | 大气压 |
| IMP | Intake manifold pressure | 进气歧管压力 |
| IMT | Intake manifold temperature | 进气歧管温度 |
| ECT | Engine Coolant Temperature | 发动机冷却液温度 |
| OilP | Oil Pressure | 机油压力 |
| OilT | Oil temperature | 机油温度 |
| FP | Fuel Pressure | 燃油压力 |
| FCR | Fuel Consumption Rate | 燃油消耗率 |
| CFV | Consumed fuel volume | 消耗燃油量 |
| TPS | Throttle Position | 节气门位置 |
| IDX | Index of the publishing ECU | 发布ECU索引 |

---

### EFI2

- **Description:** Electronic Fuel Injection system data - redux
- **Source:** `\libraries\AP_EFI\AP_EFI.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Healthy | True if EFI is healthy | EFI是否健康 |
| ES | Engine state | 发动机状态 |
| GE | General error | 常规错误 |
| CSE | Crankshaft sensor status | 曲轴传感器状态 |
| TS | Temperature status | 温度状态 |
| FPS | Fuel pressure status | 燃油压力状态 |
| OPS | Oil pressure status | 机油压力状态 |
| DS | Detonation status | 爆震状态 |
| MS | Misfire status | 缺火状态 |
| DebS | Debris status | 杂质状态 |
| SPU | Spark plug usage | 火花塞使用情况 |
| IDX | Index of the publishing ECU | 发布ECU索引 |

---

### EFIS

- **Description:** Electronic Fuel Injection data - Hirth specific Status information
- **Source:** `\libraries\AP_EFI\AP_EFI_Serial_Hirth.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| EET | Error Excess Temperature Bitfield [Bitmask: AP_EFI_Serial_Hirth:::Error_Excess_Temp_Bitfield] | 过温错误位域 |
| FLAG | Sensor Status Bitfield [Bitmask: AP_EFI_Serial_Hirth:::Sensor_Status_Bitfield] | 传感器状态位域 |
| CRF | CRC failure count | CRC失败计数 |
| AKF | ACK failure count | ACK失败计数 |
| Up | Uptime between 2 messages | 两消息间运行时间 |
| ThO | Throttle output as received by the engine | 发动机接收的油门输出 |
| ThM | Modified throttle_to_hirth output sent to the engine | 发送给发动机的修正油门输出 |

---

### ERR

- **Description:** Specifically coded error messages
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Subsys | Subsystem in which the error occurred [Enum: LogErrorSubsystem] | 发生错误的子系统 |
| ECode | Subsystem-specific error code | 子系统特定错误码 |

---

### ESC

- **Description:** Feedback received from ESCs
- **Source:** `\libraries\AP_ESC_Telem\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | microseconds since system startup | 系统启动后的时间（微秒） |
| Instance | ESC instance number | ESC实例编号 |
| RPM | reported motor rotation rate | 电机转速 |
| RawRPM | reported motor rotation rate without slew adjustment | 原始电机转速（未平滑） |
| Volt | Perceived input voltage for the ESC | ESC输入电压 |
| Curr | Perceived current through the ESC | ESC电流 |
| Temp | ESC temperature in centi-degrees C | ESC温度 |
| CTot | current consumed total mAh | 消耗总毫安时 |
| MotTemp | measured motor temperature in centi-degrees C | 电机温度 |
| Err | error rate | 错误率 |

---

### ESCX

- **Description:** ESC extended telemetry data
- **Source:** `\libraries\AP_ESC_Telem\AP_ESC_Telem.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Instance | starts from 0 | 实例编号（从0开始） |
| inpct | input duty cycle in percent | 输入占空比百分比 |
| outpct | output duty cycle in percent | 输出占空比百分比 |
| flags | manufacturer-specific status flags | 厂商特定状态标志 |
| Pwr | Power percentage | 功率百分比 |

---

### EV

- **Description:** Specifically coded event messages
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | Event identifier [Enum: LogEvent] | 事件标识符 |

---

### FCN

- **Description:** Filter Center Message - per motor
- **Source:** `\libraries\Filter\HarmonicNotchFilter.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | microseconds since system startup | 系统启动后的时间（微秒） |
| I | instance | 实例编号 |
| NF | total number of active harmonic notches | 活跃谐波陷波总数 |
| CF1 | First harmonic centre frequency for motor 1 | 电机1基频中心 |
| CF2 | First harmonic centre frequency for motor 2 | 电机2基频中心 |
| CF3 | First harmonic centre frequency for motor 3 | 电机3基频中心 |
| CF4 | First harmonic centre frequency for motor 4 | 电机4基频中心 |
| CF5 | First harmonic centre frequency for motor 5 | 电机5基频中心 |
| CF6 | First harmonic centre frequency for motor 6 | 电机6基频中心 |
| HF1 | Second harmonic centre frequency for motor 1 | 电机1二倍频中心 |
| HF2 | Second harmonic centre frequency for motor 2 | 电机2二倍频中心 |
| HF3 | Second harmonic centre frequency for motor 3 | 电机3二倍频中心 |
| HF4 | Second harmonic centre frequency for motor 4 | 电机4二倍频中心 |
| HF5 | Second harmonic centre frequency for motor 5 | 电机5二倍频中心 |
| HF6 | Second harmonic centre frequency for motor 6 | 电机6二倍频中心 |

---

### FCNS

- **Description:** Filter Center Message
- **Source:** `\libraries\Filter\HarmonicNotchFilter.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | microseconds since system startup | 系统启动后的时间（微秒） |
| I | instance | 实例编号 |
| CF | notch centre frequency | 陷波中心频率 |
| HF | 2nd harmonic frequency | 二倍频 |

---

### FENC

- **Description:** Fence status - development diagnostic message
- **Source:** `\libraries\AC_Fence\AC_Fence.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| EN | bitmask of enabled fences | 启用围栏位掩码 |
| AE | bitmask of automatically enabled fences | 自动启用围栏位掩码 |
| CF | bitmask of configured-in-parameters fences | 参数配置围栏位掩码 |
| EF | bitmask of enabled fences | 启用围栏位掩码 |
| DF | bitmask of currently disabled fences | 当前禁用围栏位掩码 |
| Alt | current vehicle altitude | 当前飞行器高度 |

---

### FHLD

- **Description:** FlowHold mode messages
- **Source:** `\ArduCopter\mode_flowhold.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| SFx | Filtered flow rate, X-Axis | 滤波后光流速率X轴 |
| SFy | Filtered flow rate, Y-Axis | 滤波后光流速率Y轴 |
| Ax | Target lean angle, X-Axis | 目标倾斜角X轴 |
| Ay | Target lean angle, Y-Axis | 目标倾斜角Y轴 |
| Qual | Flow sensor quality. If this value falls below FHLD_QUAL_MIN parameter, FlowHold will act just like AltHold. | 光流传感器质量 |
| Ix | Integral part of PI controller, X-Axis | 积分项X轴 |
| Iy | Integral part of PI controller, Y-Axis | 积分项Y轴 |

---

### FHXY

- **Description:** Height estimation using optical flow sensor
- **Source:** `\ArduCopter\mode_flowhold.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| DFx | Delta flow rate, X-Axis | 流量变化率X轴 |
| DFy | Delta flow rate, Y-Axis | 流量变化率Y轴 |
| DVx | Integrated delta velocity rate, X-Axis | 速度积分变化率X轴 |
| DVy | Integrated delta velocity rate, Y-Axis | 速度积分变化率Y轴 |
| Hest | Estimated Height | 估计高度 |
| DH | Delta Height | 高度变化量 |
| Hofs | Height offset | 高度偏移 |
| InsH | Height estimate from inertial navigation library | 惯性导航估计高度 |
| LastInsH | Last used INS height in optical flow sensor height estimation calculations | 光流高度估算中使用的最后INS高度 |
| DTms | Time between optical flow sensor updates. This should be less than 500ms for performing the height estimation calculations | 光流传感器更新间隔 |

---

### FILE

- **Description:** File data
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| FileName | File name | 文件名 |
| Offset | Offset into the file of this block | 文件块偏移量 |
| Length | Length of this data block | 数据块长度 |
| Data | File data of this block | 数据块内容 |

---

### FINI

- **Description:** Fin input
- **Source:** `\Blimp\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| R | Right | 右 |
| F | Front | 前 |
| D | Down | 下 |
| Y | Yaw | 偏航 |

---

### FINO

- **Description:** Fin output
- **Source:** `\Blimp\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| F1A | Fin 1 Amplitude | 翼鳍1幅值 |
| F1O | Fin 1 Offset | 翼鳍1偏移量 |
| F2A | Fin 2 Amplitude | 翼鳍2幅值 |
| F2O | Fin 2 Offset | 翼鳍2偏移量 |
| F3A | Fin 3 Amplitude | 翼鳍3幅值 |
| F3O | Fin 3 Offset | 翼鳍3偏移量 |
| F4A | Fin 4 Amplitude | 翼鳍4幅值 |
| F4O | Fin 4 Offset | 翼鳍4偏移量 |

---

### FMT

- **Description:** Message defining the format of messages in this file
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Type | unique-to-this-log identifier for message being defined | 消息类型标识符 |
| Length | the number of bytes taken up by this message (including all headers) | 消息字节数 |
| Name | name of the message being defined | 消息名称 |
| Format | character string defining the C-storage-type of the fields in this message | 格式字符串 |
| Columns | the labels of the message being defined | 列标签 |

---

### FMTU

- **Description:** Message defining units and multipliers used for fields of other messages
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| FmtType | numeric reference to associated FMT message | 关联FMT消息的编号引用 |
| UnitIds | each character refers to a UNIT message.  The unit at an offset corresponds to the field at the same offset in FMT.Format | 单位ID |
| MultIds | each character refers to a MULT message.  The multiplier at an offset corresponds to the field at the same offset in FMT.Format | 乘数ID |

---

### FNCE

- **Description:** currently loaded Geo Fence points
- **Source:** `\libraries\AC_Fence\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tot | total number of stored items | 存储项总数 |
| Seq | index in current sequence | 当前序列索引 |
| Type | point type | 点类型 |
| Lat | point latitude | 点纬度 |
| Lng | point longitude | 点经度 |
| Count | vertex cound in polygon if applicable | 多边形顶点数 |
| Radius | radius of circle if applicable | 圆半径 |

---

### FOLL

- **Description:** Follow library diagnostic data
- **Source:** `\libraries\AP_Follow\AP_Follow.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup (microseconds) | 系统启动后的时间 |
| Lat | Target latitude (degrees * 1E7) | 目标纬度 |
| Lon | Target longitude (degrees * 1E7) | 目标经度 |
| Alt | Target absolute altitude (centimeters) | 目标绝对高度 |
| VelN | Target velocity, North (m/s) | 目标北向速度 |
| VelE | Target velocity, East (m/s) | 目标东向速度 |
| VelD | Target velocity, Down (m/s) | 目标下沉速度 |
| LatE | Vehicle estimated latitude (degrees * 1E7) | 飞行器估计纬度 |
| LonE | Vehicle estimated longitude (degrees * 1E7) | 飞行器估计经度 |
| AltE | Vehicle estimated absolute altitude (centimeters) | 飞行器估计绝对高度 |

---

### FTN

- **Description:** Filter Tuning Message - per motor
- **Source:** `\libraries\AP_InertialSensor\AP_InertialSensor_Logging.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | microseconds since system startup | 系统启动后的时间（微秒） |
| I | instance | 实例编号 |
| NDn | number of active harmonic notches | 活跃谐波陷波数量 |
| NF1 | desired harmonic notch centre frequency for motor 1 | 电机1目标谐波陷波中心频率 |
| NF2 | desired harmonic notch centre frequency for motor 2 | 电机2目标谐波陷波中心频率 |
| NF3 | desired harmonic notch centre frequency for motor 3 | 电机3目标谐波陷波中心频率 |
| NF4 | desired harmonic notch centre frequency for motor 4 | 电机4目标谐波陷波中心频率 |
| NF5 | desired harmonic notch centre frequency for motor 5 | 电机5目标谐波陷波中心频率 |
| NF6 | desired harmonic notch centre frequency for motor 6 | 电机6目标谐波陷波中心频率 |
| NF7 | desired harmonic notch centre frequency for motor 7 | 电机7目标谐波陷波中心频率 |
| NF8 | desired harmonic notch centre frequency for motor 8 | 电机8目标谐波陷波中心频率 |
| NF9 | desired harmonic notch centre frequency for motor 9 | 电机9目标谐波陷波中心频率 |
| NF10 | desired harmonic notch centre frequency for motor 10 | 电机10目标谐波陷波中心频率 |
| NF11 | desired harmonic notch centre frequency for motor 11 | 电机11目标谐波陷波中心频率 |
| NF12 | desired harmonic notch centre frequency for motor 12 | 电机12目标谐波陷波中心频率 |

---

### FTN1

- **Description:** FFT Filter Tuning
- **Source:** `\libraries\AP_GyroFFT\AP_GyroFFT.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | microseconds since system startup | 系统启动后的时间（微秒） |
| PkAvg | peak noise frequency as an energy-weighted average of roll and pitch peak frequencies | 峰值噪声频率（能量加权平均） |
| BwAvg | bandwidth of weighted peak frequency where edges are determined by FFT_ATT_REF | 加权峰值频率带宽 |
| SnX | signal-to-noise ratio on the roll axis | 横滚轴信噪比 |
| SnY | signal-to-noise ratio on the pitch axis | 俯仰轴信噪比 |
| SnZ | signal-to-noise ratio on the yaw axis | 偏航轴信噪比 |
| FtX | harmonic fit on roll of the highest noise peak to the second highest noise peak | 横滚轴谐波拟合 |
| FtY | harmonic fit on pitch of the highest noise peak to the second highest noise peak | 俯仰轴谐波拟合 |
| FtZ | harmonic fit on yaw of the highest noise peak to the second highest noise peak | 偏航轴谐波拟合 |
| FHX | FFT health, X-axis | FFT健康状态X轴 |
| FHY | FFT health, Y-axis | FFT健康状态Y轴 |
| FHZ | FFT health, Z-axis | FFT健康状态Z轴 |
| Tc | FFT cycle time | FFT周期时间 |

---

### FTN2

- **Description:** FFT Noise Frequency Peak
- **Source:** `\libraries\AP_GyroFFT\AP_GyroFFT.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | microseconds since system startup | 系统启动后的时间（微秒） |
| Id | peak id where 0 is the centre peak, 1 is the lower shoulder and 2 is the upper shoulder | 峰值ID |
| PkX | noise frequency of the peak on roll | 横滚轴峰值噪声频率 |
| PkY | noise frequency of the peak on pitch | 俯仰轴峰值噪声频率 |
| PkZ | noise frequency of the peak on yaw | 偏航轴峰值噪声频率 |
| BwX | bandwidth of the peak frequency on roll where edges are determined by FFT_ATT_REF | 横滚轴峰值带宽 |
| BwY | bandwidth of the peak frequency on pitch where edges are determined by FFT_ATT_REF | 俯仰轴峰值带宽 |
| BwZ | bandwidth of the peak frequency on yaw where edges are determined by FFT_ATT_REF | 偏航轴峰值带宽 |
| SnX | signal-to-noise ratio on the roll axis | 横滚轴信噪比 |
| SnY | signal-to-noise ratio on the pitch axis | 俯仰轴信噪比 |
| SnZ | signal-to-noise ratio on the yaw axis | 偏航轴信噪比 |
| EnX | power spectral density bin energy of the peak on roll | 横滚轴功率谱密度 |
| EnY | power spectral density bin energy of the peak on roll | 俯仰轴功率谱密度 |
| EnZ | power spectral density bin energy of the peak on roll | 偏航轴功率谱密度 |

---

### FTN3

- **Description:** Additional FFT Noise Frequency Peak
- **Source:** `\libraries\AP_GyroFFT\AP_GyroFFT.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | microseconds since system startup | 系统启动后的时间（微秒） |
| Id | update axis | 更新轴 |
| Pk1 | Peak 1 frequency | 峰值1频率 |
| Pk2 | Peak 2 frequency | 峰值2频率 |
| Pk3 | Peak 3 Frequency | 峰值3频率 |
| Bw1 | Peak 1 noise bandwidth | 峰值1噪声带宽 |
| Bw2 | Peak 2 noise bandwidth | 峰值2噪声带宽 |
| Bw3 | Peak 3 noise bandwidth | 峰值3噪声带宽 |
| En1 | Peak 1 Maximum energy | 峰值1最大能量 |
| En2 | Peak 2 Maximum energy | 峰值2最大能量 |
| En3 | Peak 3 Maximum energy | 峰值3最大能量 |

---

### FTNS

- **Description:** Filter Tuning Message
- **Source:** `\libraries\AP_InertialSensor\AP_InertialSensor_Logging.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | microseconds since system startup | 系统启动后的时间（微秒） |
| I | instance | 实例编号 |
| NF | desired harmonic notch centre frequency | 目标谐波陷波中心频率 |

---

### FWDT

- **Description:** Forward Throttle calculations
- **Source:** `\ArduPlane\quadplane.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| fts | forward throttle scaler | 前进油门比例系数 |
| qfplcd | quadplane forward pitch limit | 倾转旋翼前进俯仰限制 |
| npllcd | navigation pitch lower limit | 导航俯仰下限 |
| npcd | demanded navigation pitch | 导航俯仰需求 |
| qft | quadplane forward throttle | 倾转旋翼前进油门 |
| npulcd | upper limit for navigation pitch | 导航俯仰上限 |

---

### GLT

- **Description:** Simulated Glider Angles and coefficients
- **Source:** `\libraries\SITL\SIM_Glider.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Alpha | alpha angle | 迎角 |
| Beta | beta angle | 侧滑角 |
| Cl | lift coefficent | 升力系数 |
| Cm | roll coffecient | 横滚系数 |
| Cn | yaw coefficient | 偏航系数 |

---

### GMB1

- **Description:** Solo Gimbal measurements
- **Source:** `\libraries\AP_Mount\SoloGimbal.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| dt | sum of time across measurements in this packet | 测量时间累加和 |
| dax | delta-angle sum, x-axis | 角度增量累加X轴 |
| day | delta-angle sum, y-axis | 角度增量累加Y轴 |
| daz | delta-angle sum, z-axis | 角度增量累加Z轴 |
| dvx | delta-velocity sum, x-axis | 速度增量累加X轴 |
| dvy | delta-velocity sum, y-axis | 速度增量累加Y轴 |
| dvz | delta-velocity sum, z-axis | 速度增量累加Z轴 |
| jx | joint angle, x | 关节角度X |
| jy | joint angle, y | 关节角度Y |
| jz | joint angle, z | 关节角度Z |

---

### GMB2

- **Description:** Solo Gimbal estimation and demands
- **Source:** `\libraries\AP_Mount\SoloGimbal.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| es | Solo Gimbal EKF status bits | 云台EKF状态位 |
| ex | Solo Gimbal EKF estimate of gimbal angle, x-axis | 云台EKF估计角度X |
| ey | Solo Gimbal EKF estimate of gimbal angle, y-axis | 云台EKF估计角度Y |
| ez | Solo Gimbal EKF estimate of gimbal angle, y-axis | 云台EKF估计角度Z |
| rx | Angular velocity demand around x-axis | 角速度需求X |
| ry | Angular velocity demand around y-axis | 角速度需求Y |
| rz | Angular velocity demand around z-axis | 角速度需求Z |
| tx | Angular position target around x-axis | 角度目标X |
| ty | Angular position target around y-axis | 角度目标Y |
| tz | Angular position target around z-axis | 角度目标Z |

---

### GPA

- **Description:** GPS accuracy information
- **Source:** `\libraries\AP_GPS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| I | GPS instance number | GPS实例编号 |
| TimeUS | Time since system startup | 系统启动后的时间 |
| VDop | vertical dilution of precision | 垂直精度衰减因子 |
| HAcc | horizontal position accuracy | 水平位置精度 |
| VAcc | vertical position accuracy | 垂直位置精度 |
| SAcc | speed accuracy | 速度精度 |
| YAcc | yaw accuracy | 航向精度 |
| VV | true if vertical velocity is available | 垂直速度是否可用 |
| SMS | time since system startup this sample was taken | 本次采样时间 |
| Delta | system time delta between the last two reported positions | 系统时间差 |
| AEl | altitude above WGS-84 ellipsoid; INT32_MIN (-2147483648) if unknown | WGS-84椭球高度 |
| RTCMFU | RTCM fragments used | 使用的RTCM片段数 |
| RTCMFD | RTCM fragments discarded | 丢弃的RTCM片段数 |

---

### GPS

- **Description:** Information received from GNSS systems attached to the autopilot
- **Source:** `\libraries\AP_GPS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | GPS instance number | GPS实例编号 |
| Status | GPS Fix type; 2D fix, 3D fix etc. [Enum: AP_GPS::GPS_Status] | GPS状态 |
| GMS | milliseconds since start of GPS Week | GPS周内时间（毫秒） |
| GWk | weeks since 5 Jan 1980 | GPS周数 |
| NSats | number of satellites visible | 可见卫星数 |
| HDop | horizontal dilution of precision | 水平精度衰减因子 |
| Lat | latitude | 纬度 |
| Lng | longitude | 经度 |
| Alt | altitude | 高度 |
| Spd | ground speed | 地速 |
| GCrs | ground course | 地面航迹 |
| VZ | vertical speed | 垂直速度 |
| Yaw | vehicle yaw | 飞行器偏航角 |
| U | boolean value indicating whether this GPS is in use | 是否正在使用 |

---

### GPYW

- **Description:** GPS Yaw
- **Source:** `\libraries\AP_GPS\GPS_Backend.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | instance | 实例编号 |
| RHD | reported heading,deg | 报告航向 |
| RDist | antenna separation,m | 天线间距 |
| RDown | vertical antenna separation,m | 垂直天线间距 |
| MinCDown | minimum tolerable vertical antenna separation,m | 最小容许垂直天线间距 |
| MaxCDown | maximum tolerable vertical antenna separation,m | 最大容许垂直天线间距 |
| OK | 1 if have yaw | 是否有航向数据 |

---

### GRAW

- **Description:** Raw uBlox data
- **Source:** `\libraries\AP_GPS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| WkMS | receiver TimeOfWeek measurement | 接收机周内时间测量 |
| Week | GPS week | GPS周 |
| numSV | number of space vehicles seen | 可见卫星数 |
| sv | space vehicle number of first vehicle | 第一颗卫星编号 |
| cpMes | carrier phase measurement | 载波相位测量 |
| prMes | pseudorange measurement | 伪距测量 |
| doMes | Doppler measurement | 多普勒测量 |
| mesQI | measurement quality index | 测量质量指数 |
| cno | carrier-to-noise density ratio | 载噪比 |
| lli | loss of lock indicator | 失锁指示器 |

---

### GRXH

- **Description:** Raw uBlox data - header
- **Source:** `\libraries\AP_GPS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| rcvTime | receiver TimeOfWeek measurement | 接收机周内时间测量 |
| week | GPS week | GPS周 |
| leapS | GPS leap seconds | GPS闰秒 |
| numMeas | number of space-vehicle measurements to follow | 后续卫星测量数 |
| recStat | receiver tracking status bitfield | 接收机跟踪状态位域 |

---

### GRXS

- **Description:** Raw uBlox data - space-vehicle data
- **Source:** `\libraries\AP_GPS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| prMes | Pseudorange measurement | 伪距测量 |
| cpMes | Carrier phase measurement | 载波相位测量 |
| doMes | Doppler measurement | 多普勒测量 |
| gnss | GNSS identifier | GNSS标识符 |
| sv | Satellite identifier | 卫星标识符 |
| freq | GLONASS frequency slot | GLONASS频率槽 |
| lock | carrier phase locktime counter | 载波相位锁定时间计数器 |
| cno | carrier-to-noise density ratio | 载噪比 |
| prD | estimated pseudorange measurement standard deviation | 伪距测量标准差估计 |
| cpD | estimated carrier phase measurement standard deviation | 载波相位测量标准差估计 |
| doD | estimated Doppler measurement standard deviation | 多普勒测量标准差估计 |
| trk | tracking status bitfield | 跟踪状态位域 |

---

### GUIA

- **Description:** Guided mode attitude target information
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Type | Type of guided mode | 引导模式类型 |
| Roll | Target attitude, Roll | 目标横滚角 |
| Pitch | Target attitude, Pitch | 目标俯仰角 |
| Yaw | Target attitude, Yaw | 目标偏航角 |
| RollRt | Roll rate | 横滚角速率 |
| PitchRt | Pitch rate | 俯仰角速率 |
| YawRt | Yaw rate | 偏航角速率 |
| Thrust | Thrust | 推力 |
| ClimbRt | Climb rate | 爬升率 |

---

### GUIP

- **Description:** Guided mode position target information
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Type | Type of guided mode | 引导模式类型 |
| pX | Target position, X-Axis | 目标位置X轴 |
| pY | Target position, Y-Axis | 目标位置Y轴 |
| pZ | Target position, Z-Axis | 目标位置Z轴 |
| Terrain | Target position, Z-Axis is alt above terrain | 目标位置Z轴为地形高度 |
| vX | Target velocity, X-Axis | 目标速度X轴 |
| vY | Target velocity, Y-Axis | 目标速度Y轴 |
| vZ | Target velocity, Z-Axis | 目标速度Z轴 |
| aX | Target acceleration, X-Axis | 目标加速度X轴 |
| aY | Target acceleration, Y-Axis | 目标加速度Y轴 |
| aZ | Target acceleration, Z-Axis | 目标加速度Z轴 |

---

### GYR

- **Description:** IMU gyroscope data
- **Source:** `\libraries\AP_InertialSensor\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | gyroscope sensor instance number | 陀螺仪传感器实例编号 |
| SampleUS | time since system startup this sample was taken | 本次采样时间 |
| GyrX | measured rotation rate about X axis | X轴角速率 |
| GyrY | measured rotation rate about Y axis | Y轴角速率 |
| GyrZ | measured rotation rate about Z axis | Z轴角速率 |

---

### HEAT

- **Description:** IMU Heater data
- **Source:** `\libraries\AP_BoardConfig\IMU_heater.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Temp | Current IMU temperature | 当前IMU温度 |
| Targ | Target IMU temperature | 目标IMU温度 |
| P | Proportional portion of response | 比例项 |
| I | Integral portion of response | 积分项 |
| Out | Controller output to heating element | 加热元件控制器输出 |

---

### HRSC

- **Description:** Helicopter related messages
- **Source:** `\libraries\AP_Motors\AP_MotorsHeli_RSC.cpp`

| Field | Description | 描述 |
|---|---|---|
| I | Instance, 0=Main, 1=Tail | 实例编号（0=主旋翼, 1=尾旋翼） |
| TimeUS | Time since system startup | 系统启动后的时间 |
| DRRPM | Desired rotor speed | 期望旋翼转速 |
| ERRPM | Estimated rotor speed | 估计旋翼转速 |
| Gov | Governor Output | 调速器输出 |
| Throt | Throttle output | 油门输出 |
| Ramp | throttle ramp up | 油门斜坡上升 |
| Stat | RSC state | RSC状态 |

---

### HYGR

- **Description:** Hygrometer data
- **Source:** `\libraries\AP_Airspeed\AP_Airspeed.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | sensor ID | 传感器ID |
| Humidity | percentage humidity | 湿度百分比 |
| Temp | temperature in degrees C | 温度 |

---

### ICMB

- **Description:** ICM20789 diagnostics
- **Source:** `\libraries\AP_Baro\AP_Baro_ICM20789.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Traw | raw temperature from sensor | 原始温度 |
| Praw | raw pressure from sensor | 原始气压 |
| P | pressure | 气压 |
| T | temperature | 温度 |

---

### IE24

- **Description:** Intelligent Energy Fuel Cell generator (legacy protocol)
- **Source:** `\libraries\AP_Generator\AP_Generator_IE_2400.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| FUEL | Fuel remaining | 剩余燃料 |
| SPMPWR | stack power module power draw | 堆栈功率模块功率消耗 |
| POUT | output power | 输出功率 |
| ERR | error codes [Enum: AP_Generator_IE_2400::ErrorCode] | 错误代码 |

---

### IEFC

- **Description:** Intelligent Energy Fuel Cell generator
- **Source:** `\libraries\AP_Generator\AP_Generator_IE_2400.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tank | Fuel remaining | 剩余燃料量 |
| Inlet | Inlet pressure | 入口压力 |
| BattV | battery voltage | 电池电压 |
| OutPwr | output power | 输出功率 |
| SPMPwr | stack power module power draw | 堆栈功率模块功率消耗 |
| FNo | fault number | 故障编号 |
| BPwr | battery power draw | 电池功率消耗 |
| State | generator state [Enum: AP_Generator_IE_2400::V2_State] | 发电机状态 |
| F1 | error code [Enum: AP_Generator_IE_2400::ErrorCode] | 错误代码 |
| F2 | sub-error code | 子错误代码 |

---

### ILB1

- **Description:** InertialLabs AHRS data1
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| GMS | GPS INS time (round) | GPS INS时间 |
| GyrX | Gyro X | 陀螺仪X |
| GyrY | Gyro Y | 陀螺仪Y |
| GyrZ | Gyro z | 陀螺仪Z |
| AccX | Accelerometer X | 加速度计X |
| AccY | Accelerometer Y | 加速度计Y |
| AccZ | Accelerometer Z | 加速度计Z |

---

### ILB2

- **Description:** InertialLabs AHRS data2
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| GMS | GPS INS time (round) | GPS INS时间 |
| MagX | Magnetometer X | 磁力计X |
| MagY | Magnetometer Y | 磁力计Y |
| MagZ | Magnetometer Z | 磁力计Z |

---

### ILB3

- **Description:** InertialLabs AHRS data3
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| GMS | GPS INS time (round) | GPS INS时间 |
| Press | Static pressure | 静压 |
| Diff | Differential pressure | 动压 |
| Temp | Temperature | 温度 |
| Alt | Baro altitude | 气压高度 |
| TAS | true airspeed | 真空速 |
| VWN | Wind velocity north | 北向风速 |
| VWE | Wind velocity east | 东向风速 |
| VWD | Wind velocity down | 垂向风速 |
| ADU | Air Data Unit status | 大气数据组件状态 |

---

### ILB4

- **Description:** InertialLabs AHRS data4
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| GMS | GNSS Position timestamp | GNSS位置时间戳 |
| GWk | GPS Week | GPS周 |
| NSat | Number of satellites | 卫星数 |
| NewGPS | Indicator of new update of GPS data | 新GPS数据指示器 |
| Lat | GNSS Latitude | GNSS纬度 |
| Lng | GNSS Longitude | GNSS经度 |
| Alt | GNSS Altitude | GNSS高度 |
| GCrs | GNSS Track over ground | GNSS地面航迹 |
| Spd | GNSS Horizontal speed | GNSS水平速度 |
| VZ | GNSS Vertical speed | GNSS垂直速度 |

---

### ILB5

- **Description:** InertialLabs AHRS data5
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| GMS | GNSS Position timestamp | GNSS位置时间戳 |
| FType | fix type | 定位类型 |
| GSS | GNSS spoofing status | GNSS欺骗状态 |
| GJS | GNSS jamming status | GNSS干扰状态 |
| GI1 | GNSS Info1 | GNSS信息1 |
| GI2 | GNSS Info2 | GNSS信息2 |
| GAPS | GNSS Angles position type | GNSS角度位置类型 |

---

### ILB6

- **Description:** InertialLabs AHRS data6
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| GMS | GNSS Position timestamp | GNSS位置时间戳 |
| GpsHTS | GNSS Heading timestamp | GNSS航向时间戳 |
| GpsYaw | GNSS Heading | GNSS航向 |
| GpsPitch | GNSS Pitch | GNSS俯仰 |
| GDOP | GNSS GDOP | GNSS几何精度衰减因子 |
| PDOP | GNSS PDOP | GNSS位置精度衰减因子 |
| HDOP | GNSS HDOP | GNSS水平精度衰减因子 |
| VDOP | GNSS VDOP | GNSS垂直精度衰减因子 |
| TDOP | GNSS TDOP | GNSS时间精度衰减因子 |

---

### ILB7

- **Description:** InertialLabs AHRS data7
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| GMS | GPS INS time (round) | GPS INS时间 |
| Roll | euler roll | 横滚角 |
| Pitch | euler pitch | 俯仰角 |
| Yaw | euler yaw | 偏航角 |
| VN | velocity north | 北向速度 |
| VE | velocity east | 东向速度 |
| VD | velocity down | 下沉速度 |
| Lat | latitude | 纬度 |
| Lng | longitude | 经度 |
| Alt | altitude MSL | 平均海平面高度 |
| USW | USW1 | 状态字1 |
| USW2 | USW2 | 状态字2 |
| Vdc | Supply voltage | 供电电压 |

---

### ILB8

- **Description:** InertialLabs AHRS data8
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_InertialLabs.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| GMS | GPS INS time (round) | GPS INS时间 |
| PVN | position variance north | 北向位置方差 |
| PVE | position variance east | 东向位置方差 |
| PVD | position variance down | 下沉位置方差 |
| VVN | velocity variance north | 北向速度方差 |
| VVE | velocity variance east | 东向速度方差 |
| VVD | velocity variance down | 下沉速度方差 |

---

### IMU

- **Description:** Inertial Measurement Unit data
- **Source:** `\libraries\AP_InertialSensor\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | IMU sensor instance number | IMU传感器实例编号 |
| GyrX | measured rotation rate about X axis | X轴角速率 |
| GyrY | measured rotation rate about Y axis | Y轴角速率 |
| GyrZ | measured rotation rate about Z axis | Z轴角速率 |
| AccX | acceleration along X axis | X轴加速度 |
| AccY | acceleration along Y axis | Y轴加速度 |
| AccZ | acceleration along Z axis | Z轴加速度 |
| EG | gyroscope error count | 陀螺仪错误计数 |
| EA | accelerometer error count | 加速度计错误计数 |
| T | IMU temperature | IMU温度 |
| GH | gyroscope health | 陀螺仪健康状态 |
| AH | accelerometer health | 加速度计健康状态 |
| GHz | gyroscope measurement rate | 陀螺仪采样率 |
| AHz | accelerometer measurement rate | 加速度计采样率 |

---

### IOMC

- **Description:** IOMCU diagnostic information
- **Source:** `\libraries\AP_IOMCU\AP_IOMCU.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| RSErr | Status Read error count (zeroed on successful read) | 状态读取错误计数 |
| Mem | Free memory | 空闲内存 |
| TS | IOMCU uptime | IOMCU运行时间 |
| NPkt | Number of packets received by IOMCU | IOMCU接收数据包数 |
| Nerr | Protocol failures on MCU side | MCU端协议失败数 |
| Nerr2 | Reported number of failures on IOMCU side | IOMCU端报告失败数 |
| NDel | Number of delayed packets received by MCU | MCU接收延迟数据包数 |

---

### IREG

- **Description:** IMU Register unexpected value change
- **Source:** `\libraries\AP_InertialSensor\AP_InertialSensor_Backend.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| DevID | bus ID | 总线ID |
| Bank | device register bank | 设备寄存器组 |
| Reg | device register | 设备寄存器 |
| Val | unexpected value | 意外值 |

---

### ISBD

- **Description:** InertialSensor Batch Logging Data
- **Source:** `\libraries\AP_InertialSensor\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| N | batch sequence number | 批序列号 |
| seqno | sample sequence number | 采样序列号 |
| x | x-axis sample value | X轴采样值 |
| y | y-axis sample value | Y轴采样值 |
| z | z-axis sample value | Z轴采样值 |

---

### ISBH

- **Description:** InertialSensor Batch Logging Header
- **Source:** `\libraries\AP_InertialSensor\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| N | batch sequence number | 批序列号 |
| type | indicates if this is accel or gyro data | 数据类型（加速度计或陀螺仪） |
| instance | IMU sensor instance | IMU传感器实例 |
| mul | multiplier to be applied to samples in this batch | 本批采样倍数 |
| smp_cnt | samples in this batch | 本批采样数量 |
| SampleUS | timestamp of first sample | 首次采样时间戳 |
| smp_rate | rate at which samples have been collected | 采样率 |

---

### JSN1

- **Description:** Log data received from JSON simulator
- **Source:** `\libraries\SITL\SIM_JSON.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup (us) | 系统启动后的时间（微秒） |
| TStamp | Simulation's timestamp (s) | 仿真时间戳（秒） |
| R | Simulation's roll (rad) | 仿真横滚角 |
| P | Simulation's pitch (rad) | 仿真俯仰角 |
| Y | Simulation's yaw (rad) | 仿真偏航角 |
| GX | Simulated gyroscope, X-axis (rad/sec) | 仿真陀螺仪X轴 |
| GY | Simulated gyroscope, Y-axis (rad/sec) | 仿真陀螺仪Y轴 |
| GZ | Simulated gyroscope, Z-axis (rad/sec) | 仿真陀螺仪Z轴 |

---

### JSN2

- **Description:** Log data received from JSON simulator
- **Source:** `\libraries\SITL\SIM_JSON.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup (us) | 系统启动后的时间（微秒） |
| VN | simulation's velocity, North-axis (m/s) | 仿真北向速度 |
| VE | simulation's velocity, East-axis (m/s) | 仿真东向速度 |
| VD | simulation's velocity, Down-axis (m/s) | 仿真下沉速度 |
| AX | simulation's acceleration, X-axis (m/s^2) | 仿真X轴加速度 |
| AY | simulation's acceleration, Y-axis (m/s^2) | 仿真Y轴加速度 |
| AZ | simulation's acceleration, Z-axis (m/s^2) | 仿真Z轴加速度 |
| AN | simulation's acceleration, North (m/s^2) | 仿真北向加速度 |
| AE | simulation's acceleration, East (m/s^2) | 仿真东向加速度 |
| AD | simulation's acceleration, Down (m/s^2) | 仿真下沉加速度 |

---

### LAND

- **Description:** Slope Landing data
- **Source:** `\libraries\AP_Landing\AP_Landing_Slope.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| stage | progress through landing sequence | 着陆阶段进度 |
| f1 | Landing flags | 着陆标志 |
| f2 | Slope-specific landing flags | 坡度着陆特定标志 |
| slope | Slope to landing point | 到着陆点坡度 |
| slopeInit | Initial slope to landing point | 到着陆点初始坡度 |
| altO | Rangefinder correction | 测距仪修正 |
| fh | Height for flare timing. | 拉平时机高度 |

---

### LDET

- **Description:** Land Detector State
- **Source:** `\ArduCopter\land_detector.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Flags | boolean state flags [Bitmask: Copter::LandDetectorLoggingFlag] | 状态标志位 |
| Count | landing_detector pass count | 着陆检测通过计数 |

---

### LGR

- **Description:** Landing gear information
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| LandingGear | Current landing gear state [Enum: AP_LandingGear::LG_LandingGear_State] | 起落架状态 |
| WeightOnWheels | Weight on wheels state [Enum: AP_LandingGear::LG_WOW_State] | 机轮负重状态 |

---

### LOEC

- **Description:** Gathered Loweheiser EFI/Governor telemetry
- **Source:** `\libraries\AP_Generator\AP_Generator_Loweheiser.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| SI | target system ID | 目标系统ID |
| CI | target component ID | 目标组件ID |
| C | command | 命令 |
| I | efi index | EFI索引 |
| ES | desired engine state (0:EFI off 1:EFI on) | 期望发动机状态 |
| GS | desired governor state (0:Governor off 1:Governor on) | 期望调速器状态 |
| Thr | manual throttle value | 手动油门值 |
| Strtr | desired electric start | 期望电动启动 |

---

### LOEG

- **Description:** Gathered Loweheiser EFI/Governor telemetry
- **Source:** `\libraries\AP_Generator\AP_Generator_Loweheiser.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | EFI/Gov sensor instance number | EFI/调速器传感器实例编号 |
| VB | battery voltage | 电池电压 |
| CB | battery current | 电池电流 |
| CG | generator current | 发电机电流 |
| Th | throttle input | 油门输入 |
| EB | EFI battery voltage | EFI电池电压 |
| RPM | generator RPM | 发电机转速 |
| PW | EFI pulse-width | EFI脉冲宽度 |
| FF | fuel flow | 燃油流量 |
| FC | fuel consumed | 燃油消耗量 |
| EP | EFI pressure | EFI压力 |
| EMT | EFI manifold air temperature | EFI进气温度 |
| CHT | cylinder head temperature | 气缸头温度 |
| TPS | throttle position sensor | 节气门位置传感器 |

---

### MAG

- **Description:** Information received from compasses
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | magnetometer sensor instance number | 磁力计传感器实例编号 |
| MagX | magnetic field strength in body frame | 机体磁场X |
| MagY | magnetic field strength in body frame | 机体磁场Y |
| MagZ | magnetic field strength in body frame | 机体磁场Z |
| OfsX | magnetic field offset in body frame | 机体磁场偏移X |
| OfsY | magnetic field offset in body frame | 机体磁场偏移Y |
| OfsZ | magnetic field offset in body frame | 机体磁场偏移Z |
| MOX | motor interference magnetic field offset in body frame | 电机干扰磁场偏移X |
| MOY | motor interference magnetic field offset in body frame | 电机干扰磁场偏移Y |
| MOZ | motor interference magnetic field offset in body frame | 电机干扰磁场偏移Z |
| Health | true if the compass is considered healthy | 磁力计是否健康 |
| S | time measurement was taken | 测量时间 |

---

### MAGH

- **Description:** Magnetometer high resolution data
- **Source:** `\libraries\AP_Compass\AP_Compass_DroneCAN.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Node | CAN node | CAN节点 |
| Sensor | sensor ID on node | 节点上传感器ID |
| Bus | CAN bus | CAN总线 |
| Mx | X axis field | X轴磁场 |
| My | y axis field | Y轴磁场 |
| Mz | z axis field | Z轴磁场 |

---

### MAV

- **Description:** GCS MAVLink link statistics
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| chan | mavlink channel number | MAVLink通道编号 |
| txp | transmitted packet count | 已发送数据包计数 |
| rxp | received packet count | 已接收数据包计数 |
| rxdp | perceived number of packets we never received | 未收到数据包数 |
| flags | compact representation of some state of the channel [Bitmask: GCS_MAVLINK::Flags] | 通道状态标志 |
| ss | stream slowdown is the number of ms being added to each message to fit within bandwidth | 流减速毫秒数 |
| tf | times buffer was full when a message was going to be sent | 缓冲区满次数 |
| mgs | time MAV_GCS_SYSID heartbeat (or manual control) last seen | 最后收到心跳时间 |

---

### MAVC

- **Description:** MAVLink command we have just executed
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| TS | target system for command | 目标系统 |
| TC | target component for command | 目标组件 |
| SS | source system for command | 源系统 |
| SC | source component for command | 源组件 |
| Fr | command frame | 命令框架 |
| Cmd | mavlink command enum value | MAVLink命令枚举值 |
| P1 | first parameter from mavlink packet | 参数1 |
| P2 | second parameter from mavlink packet | 参数2 |
| P3 | third parameter from mavlink packet | 参数3 |
| P4 | fourth parameter from mavlink packet | 参数4 |
| X | X coordinate from mavlink packet | X坐标 |
| Y | Y coordinate from mavlink packet | Y坐标 |
| Z | Z coordinate from mavlink packet | Z坐标 |
| Res | command result being returned from autopilot |
| WL | true if this command arrived via a COMMAND_LONG rather than COMMAND_INT |

---

### MCU

- **Description:** MCU voltage and temprature monitering
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| MTemp | Temperature | 温度 |
| MVolt | Voltage | 电压 |
| MVmin | Voltage min | 最低电压 |
| MVmax | Voltage max | 最高电压 |

---

### MISE

- **Description:** Executed mission command information; emitted when we start to run an item
- **Source:** `\libraries\AP_Mission\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| CTot | Total number of mission commands | 任务命令总数 |
| CNum | This command's offset in mission | 此命令在任务中的偏移 |
| CId | Command type | 命令类型 |
| Prm1 | Parameter 1 | 参数1 |
| Prm2 | Parameter 2 | 参数2 |
| Prm3 | Parameter 3 | 参数3 |
| Prm4 | Parameter 4 | 参数4 |
| Lat | Command latitude | 命令纬度 |
| Lng | Command longitude | 命令经度 |
| Alt | Command altitude | 命令高度 |
| Frame | Frame used for position | 位置框架 |

---

### MMO

- **Description:** MMC3416 compass data
- **Source:** `\libraries\AP_Compass\AP_Compass_MMC3416.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Nx | new measurement X axis | 新测量X轴 |
| Ny | new measurement Y axis | 新测量Y轴 |
| Nz | new measurement Z axis | 新测量Z轴 |
| Ox | new offset X axis | 新偏移X轴 |
| Oy | new offset Y axis | 新偏移Y轴 |
| Oz | new offset Z axis | 新偏移Z轴 |

---

### MNT

- **Description:** Mount's desired and actual roll, pitch and yaw angles
- **Source:** `\libraries\AP_Mount\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | Instance number | 实例编号 |
| DRoll | Desired roll | 期望横滚角 |
| Roll | Actual roll | 实际横滚角 |
| DPitch | Desired pitch | 期望俯仰角 |
| Pitch | Actual pitch | 实际俯仰角 |
| DYawB | Desired yaw in body frame | 期望偏航角（机体） |
| YawB | Actual yaw in body frame | 实际偏航角（机体） |
| DYawE | Desired yaw in earth frame | 期望偏航角（地球） |
| YawE | Actual yaw in earth frame | 实际偏航角（地球） |
| Dist | Rangefinder distance | 测距仪距离 |

---

### MODE

- **Description:** vehicle control mode information
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Mode | vehicle-specific mode number | 飞行器模式编号 |
| ModeNum | alias for Mode | 模式编号别名 |
| Rsn | reason for entering this mode; enumeration value [Enum: ModeReason] | 进入此模式的原因 |

---

### MON

- **Description:** Main loop performance monitoring message.
- **Source:** `\libraries\AP_HAL_ChibiOS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Dly | Loop delay so far | 当前循环延迟 |
| Tsk | Current task | 当前任务 |
| IErr | Internal error mask | 内部错误掩码 |
| IErrCnt | Count of internal error occurances | 内部错误发生计数 |
| IErrLn | Internal Error line | 内部错误行号 |
| MM | MAVLink message currently being processed | 当前处理的MAVLink消息 |
| MC | MAVLink command currently being processed | 当前处理的MAVLink命令 |
| SmLn | If semaphore taken, line of semaphore take call | 信号量获取行号 |
| SPICnt | count of SPI transactions | SPI事务计数 |
| I2CCnt | count of i2c transactions | I2C事务计数 |

---

### MOTB

- **Description:** Motor mixer information
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| LiftMax | Maximum motor compensation gain | 最大电机补偿增益 |
| BatVolt | Ratio between detected battery voltage and maximum battery voltage | 检测电压与最大电池电压比 |
| ThLimit | Throttle limit set due to battery current limitations | 电池电流限制导致的油门限制 |
| ThrAvMx | Maximum average throttle that can be used to maintain attitude control, derived from throttle mix params | 最大可用平均油门 |
| ThrOut | Throttle output | 油门输出 |
| FailFlags | bit 0 motor failed, bit 1 motors balanced, should be 2 in normal flight | 故障标志 |

---

### MSG

- **Description:** Textual messages
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Message | message text | 消息文本 |

---

### MULT

- **Description:** Message mapping from single character to numeric multiplier
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | character referenced by FMTU | FMTU引用的字符 |
| Mult | numeric multiplier | 数值乘数 |

---

### NKF0

- **Description:** EKF2 beacon sensor diagnostics
- **Source:** `\libraries\AP_NavEKF2\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF2 core this data is for | EKF2核心编号 |
| ID | Beacon sensor ID | 信标传感器ID |
| rng | Beacon range | 信标距离 |
| innov | Beacon range innovation | 信标距离创新值 |
| SIV | sqrt of beacon range innovation variance | 信标距离创新方差平方根 |
| TR | Beacon range innovation consistency test ratio | 信标距离创新一致性检验比率 |
| BPN | Beacon north position | 信标北向位置 |
| BPE | Beacon east position | 信标东向位置 |
| BPD | Beacon down position | 信标下沉位置 |
| OFH | High estimate of vertical position offset of beacons rel to EKF origin | 信标垂直位置偏移高估计 |
| OFL | Low estimate of vertical position offset of beacons rel to EKF origin | 信标垂直位置偏移低估计 |
| OFN | always zero | 始终为零 |
| OFE | always zero | 始终为零 |
| OFD | always zero | 始终为零 |

---

### NKF1

- **Description:** EKF2 estimator outputs
- **Source:** `\libraries\AP_NavEKF2\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF2 core this data is for | EKF2核心编号 |
| Roll | Estimated roll | 估计横滚角 |
| Pitch | Estimated pitch | 估计俯仰角 |
| Yaw | Estimated yaw | 估计偏航角 |
| VN | Estimated velocity (North component) | 北向速度估计 |
| VE | Estimated velocity (East component) | 东向速度估计 |
| VD | Estimated velocity (Down component) | 下沉速度估计 |
| dPD | Filtered derivative of vertical position (down) | 垂直位置滤波导数 |
| PN | Estimated distance from origin (North component) | 北向距离估计 |
| PE | Estimated distance from origin (East component) | 东向距离估计 |
| PD | Estimated distance from origin (Down component) | 下沉距离估计 |
| GX | Estimated gyro bias, X axis | X轴陀螺仪偏置估计 |
| GY | Estimated gyro bias, Y axis | Y轴陀螺仪偏置估计 |
| GZ | Estimated gyro bias, Z axis | Z轴陀螺仪偏置估计 |
| OH | Height of origin above WGS-84 | 原点高度 |

---

### NKF2

- **Description:** EKF2 estimator secondary outputs
- **Source:** `\libraries\AP_NavEKF2\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF2 core this data is for | EKF2核心编号 |
| AZbias | Estimated accelerometer Z bias | Z轴加速度计偏置估计 |
| GSX | Gyro Scale Factor (X-axis) | X轴陀螺仪比例因子 |
| GSY | Gyro Scale Factor (Y-axis) | Y轴陀螺仪比例因子 |
| GSZ | Gyro Scale Factor (Z-axis) | Z轴陀螺仪比例因子 |
| VWN | Estimated wind velocity (moving-to-North component) | 北向风速估计 |
| VWE | Estimated wind velocity (moving-to-East component) | 东向风速估计 |
| MN | Magnetic field strength (North component) | 北向磁场强度 |
| ME | Magnetic field strength (East component) | 东向磁场强度 |
| MD | Magnetic field strength (Down component) | 下向磁场强度 |
| MX | Magnetic field strength (body X-axis) | 机体X轴磁场强度 |
| MY | Magnetic field strength (body Y-axis) | 机体Y轴磁场强度 |
| MZ | Magnetic field strength (body Z-axis) | 机体Z轴磁场强度 |
| MI | Magnetometer used for data | 用于数据的磁力计 |

---

### NKF3

- **Description:** EKF2 innovations
- **Source:** `\libraries\AP_NavEKF2\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF2 core this data is for | EKF2核心编号 |
| IVN | Innovation in velocity (North component) | 北向速度创新值 |
| IVE | Innovation in velocity (East component) | 东向速度创新值 |
| IVD | Innovation in velocity (Down component) | 下沉速度创新值 |
| IPN | Innovation in position (North component) | 北向位置创新值 |
| IPE | Innovation in position (East component) | 东向位置创新值 |
| IPD | Innovation in position (Down component) | 下沉位置创新值 |
| IMX | Innovation in magnetic field strength (X-axis component) | X轴磁场创新值 |
| IMY | Innovation in magnetic field strength (Y-axis component) | Y轴磁场创新值 |
| IMZ | Innovation in magnetic field strength (Z-axis component) | Z轴磁场创新值 |
| IYAW | Innovation in vehicle yaw | 偏航创新值 |
| IVT | Innovation in true-airspeed | 真空速创新值 |
| RErr | Accumulated relative error of this core with respect to active primary core | 相对累积误差 |
| ErSc | A consolidated error score where higher numbers are less healthy | 综合健康分数 |

---

### NKF4

- **Description:** EKF2 variances  SV, SP, SH and SM are probably best described as 'Squared Innovation Test Ratios' where values <1 tells us the measurement was accepted and >1 tells us it was rejected. They represent the square of the (innovation / maximum allowed innovation) where the innovation is the difference between predicted and measured value and the maximum allowed innovation is determined from the uncertainty of the measurement, uncertainty of the prediction and scaled using the number of standard deviations set by the innovation gate parameter for that measurement, eg EK2_MAG_I_GATE, EK2_HGT_I_GATE, etc
- **Source:** `\libraries\AP_NavEKF2\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF2 core this data is for | EKF2核心编号 |
| SV | Square root of the velocity variance | 速度方差平方根 |
| SP | Square root of the position variance | 位置方差平方根 |
| SH | Square root of the height variance | 高度方差平方根 |
| SM | Magnetic field variance | 磁场方差 |
| SVT | tilt error convergence metric | 倾斜误差收敛度量 |
| errRP | Filtered error in roll/pitch estimate | 横滚/俯仰估计滤波误差 |
| OFN | Most recent position reset (North component) | 最近位置重置北向分量 |
| OFE | Most recent position reset (East component) | 最近位置重置东向分量 |
| FS | Filter fault status | 滤波器故障状态 |
| TS | Filter timeout status bitmask (0:position measurement, 1:velocity measurement, 2:height measurement, 3:magnetometer measurement, 4:airspeed measurement) | 滤波器超时状态位掩码 |
| SS | Filter solution status [Bitmask: NavFilterStatusBit] | 滤波器解算状态 |
| GPS | Filter GPS status | 滤波器GPS状态 |
| PI | Primary core index | 主核心索引 |

---

### NKF5

- **Description:** EKF2 Sensor innovations (primary core) and general dumping ground
- **Source:** `\libraries\AP_NavEKF2\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF2 core this data is for | EKF2核心编号 |
| NI | Normalised flow variance | 归一化光流方差 |
| FIX | Optical flow LOS rate vector innovations from the main nav filter (X-axis) | 主导航滤波器光流X轴创新值 |
| FIY | Optical flow LOS rate vector innovations from the main nav filter (Y-axis) | 主导航滤波器光流Y轴创新值 |
| AFI | Optical flow LOS rate innovation from terrain offset estimator | 地形偏移估计器光流创新值 |
| HAGL | Height above ground level | 离地高度 |
| offset | Estimated vertical position of the terrain relative to the nav filter zero datum | 地形相对导航滤波器零点的垂直位置估计 |
| RI | Range finder innovations | 测距仪创新值 |
| rng | Measured range | 测量距离 |
| Herr | Filter ground offset state error | 滤波器地面偏移状态误差 |
| eAng | Magnitude of angular error | 角度误差量级 |
| eVel | Magnitude of velocity error | 速度误差量级 |
| ePos | Magnitude of position error | 位置误差量级 |

---

### NKQ

- **Description:** EKF2 quaternion defining the rotation from NED to XYZ (autopilot) axes
- **Source:** `\libraries\AP_NavEKF2\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF2 core this data is for | EKF2核心编号 |
| Q1 | Quaternion a term | 四元数分量1 |
| Q2 | Quaternion b term | 四元数分量2 |
| Q3 | Quaternion c term | 四元数分量3 |
| Q4 | Quaternion d term | 四元数分量4 |

---

### NKT

- **Description:** EKF2 timing information
- **Source:** `\libraries\AP_NavEKF2\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF core this message instance applies to | EKF核心编号 |
| Cnt | count of samples used to create this message | 采样计数 |
| IMUMin | smallest IMU sample interval | 最小IMU采样间隔 |
| IMUMax | largest IMU sample interval | 最大IMU采样间隔 |
| EKFMin | low-passed achieved average time step rate for the EKF (minimum) | EKF最小平均时间步长 |
| EKFMax | low-passed achieved average time step rate for the EKF (maximum) | EKF最大平均时间步长 |
| AngMin | accumulated measurement time interval for the delta angle (minimum) | 最小角度测量间隔 |
| AngMax | accumulated measurement time interval for the delta angle (maximum) | 最大角度测量间隔 |
| VMin | accumulated measurement time interval for the delta velocity (minimum) | 最小速度测量间隔 |
| VMax | accumulated measurement time interval for the delta velocity (maximum) | 最大速度测量间隔 |

---

### NKY0

- **Description:** EKF Yaw Estimator States
- **Source:** `\libraries\AP_NavEKF\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF core this data is for | EKF核心编号 |
| YC | GSF yaw estimate (deg) | GSF偏航估计 |
| YCS | GSF yaw estimate 1-Sigma uncertainty (deg) | GSF偏航估计1-σ不确定度 |
| Y0 | Yaw estimate from individual EKF filter 0 (deg) | EKF滤波器0偏航估计 |
| Y1 | Yaw estimate from individual EKF filter 1 (deg) | EKF滤波器1偏航估计 |
| Y2 | Yaw estimate from individual EKF filter 2 (deg) | EKF滤波器2偏航估计 |
| Y3 | Yaw estimate from individual EKF filter 3 (deg) | EKF滤波器3偏航估计 |
| Y4 | Yaw estimate from individual EKF filter 4 (deg) | EKF滤波器4偏航估计 |
| W0 | Weighting applied to yaw estimate from individual EKF filter 0 | EKF滤波器0权重 |
| W1 | Weighting applied to yaw estimate from individual EKF filter 1 | EKF滤波器1权重 |
| W2 | Weighting applied to yaw estimate from individual EKF filter 2 | EKF滤波器2权重 |
| W3 | Weighting applied to yaw estimate from individual EKF filter 3 | EKF滤波器3权重 |
| W4 | Weighting applied to yaw estimate from individual EKF filter 4 | EKF滤波器4权重 |

---

### NKY1

- **Description:** EKF Yaw Estimator Innovations
- **Source:** `\libraries\AP_NavEKF\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF core this data is for | EKF核心编号 |
| IVN0 | North velocity innovation from individual EKF filter 0 (m/s) | EKF滤波器0北向速度创新值 |
| IVN1 | North velocity innovation from individual EKF filter 1 (m/s) | EKF滤波器1北向速度创新值 |
| IVN2 | North velocity innovation from individual EKF filter 2 (m/s) | EKF滤波器2北向速度创新值 |
| IVN3 | North velocity innovation from individual EKF filter 3 (m/s) | EKF滤波器3北向速度创新值 |
| IVN4 | North velocity innovation from individual EKF filter 4 (m/s) | EKF滤波器4北向速度创新值 |
| IVE0 | East velocity innovation from individual EKF filter 0 (m/s) | EKF滤波器0东向速度创新值 |
| IVE1 | East velocity innovation from individual EKF filter 1 (m/s) | EKF滤波器1东向速度创新值 |
| IVE2 | East velocity innovation from individual EKF filter 2 (m/s) | EKF滤波器2东向速度创新值 |
| IVE3 | East velocity innovation from individual EKF filter 3 (m/s) | EKF滤波器3东向速度创新值 |
| IVE4 | East velocity innovation from individual EKF filter 4 (m/s) | EKF滤波器4东向速度创新值 |

---

### NTUN

- **Description:** Navigation Tuning information - e.g. vehicle destination
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Dist | distance to the current navigation waypoint | 到当前导航航点距离 |
| TBrg | bearing to the current navigation waypoint | 到当前导航航点方位 |
| NavBrg | the vehicle's desired heading | 期望航向 |
| AltE | difference between current vehicle height and target height | 当前高度与目标高度差 |
| XT | the vehicle's current distance from the current travel segment | 偏离当前航段距离 |
| XTi | integration of the vehicle's crosstrack error | 偏航误差积分 |
| AsE | difference between vehicle's airspeed and desired airspeed | 空速与期望空速差 |
| TLat | target latitude | 目标纬度 |
| TLng | target longitude | 目标经度 |
| TAW | target altitude WP | 航点目标高度 |
| TAT | target altitude TECS | TECS目标高度 |
| TAsp | target airspeed | 目标空速 |

---

### NVF

- **Description:** Named Value Float messages; messages sent to GCS via NAMED_VALUE_FLOAT
- **Source:** `\libraries\GCS_MAVLink\GCS.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Name | Name of float | 浮点数名称 |
| Value | Value of float | 浮点数值 |

---

### NVS

- **Description:** Named Value String messages; messages sent to GCS via NAMED_VALUE_STRING
- **Source:** `\libraries\GCS_MAVLink\GCS.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Name | Name of string | 字符串名称 |
| Value | Value of string | 字符串值 |

---

### OABR

- **Description:** Object avoidance (Bendy Ruler) diagnostics
- **Source:** `\libraries\AC_Avoidance\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Type | Type of BendyRuler currently active | 当前激活的BendyRuler类型 |
| Act | True if Bendy Ruler avoidance is being used | 是否使用避障 |
| DYaw | Best yaw chosen to avoid obstacle | 避障最佳偏航角 |
| Yaw | Current vehicle yaw | 当前偏航角 |
| DP | Desired pitch chosen to avoid obstacle | 避障期望俯仰角 |
| RChg | True if BendyRuler resisted changing bearing and continued in last calculated bearing | 是否保持航向 |
| Mar | Margin from path to obstacle on best yaw chosen | 最佳航向与障碍物距离 |
| DLt | Destination latitude | 目的地纬度 |
| DLg | Destination longitude | 目的地经度 |
| DAlt | Desired alt above EKF Origin | 期望高度 |
| OLt | Intermediate location chosen for avoidance | 避障中间点纬度 |
| OLg | Intermediate location chosen for avoidance | 避障中间点经度 |
| OAlt | Intermediate alt chosen for avoidance above EKF origin | 避障中间点高度 |

---

### OADJ

- **Description:** Object avoidance (Dijkstra) diagnostics
- **Source:** `\libraries\AC_Avoidance\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| State | Dijkstra avoidance library state | Dijkstra避障库状态 |
| Err | Dijkstra library error condition | Dijkstra库错误状态 |
| CurrPoint | Destination point in calculated path to destination | 路径中目标点序号 |
| TotPoints | Number of points in path to destination | 路径总点数 |
| DLat | Destination latitude | 目的地纬度 |
| DLng | Destination longitude | 目的地经度 |
| OALat | Object Avoidance chosen destination point latitude | 避障选择目的地纬度 |
| OALng | Object Avoidance chosen destination point longitude | 避障选择目的地经度 |

---

### OAVG

- **Description:** Object avoidance path planning visgraph points
- **Source:** `\libraries\AC_Avoidance\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| version | Visgraph version, increments each time the visgraph is re-generated | 可视化图版本 |
| point_num | point number in visgraph | 可视化图点编号 |
| Lat | Latitude | 纬度 |
| Lon | longitude | 经度 |

---

### OF

- **Description:** Optical flow sensor data
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Qual | Estimated sensor data quality | 传感器数据质量估计 |
| flowX | Sensor flow rate, X-axis | 传感器光流速率X轴 |
| flowY | Sensor flow rate,Y-axis | 传感器光流速率Y轴 |
| bodyX | derived rotational velocity, X-axis | 机体旋转角速度X轴 |
| bodyY | derived rotational velocity, Y-axis | 机体旋转角速度Y轴 |

---

### OFCA

- **Description:** Optical Flow Calibration sample
- **Source:** `\libraries\AP_OpticalFlow\AP_OpticalFlow_Calibrator.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Axis | Axis (X=0 Y=1) | 轴（X=0 Y=1） |
| Num | Sample number | 样本编号 |
| FRate | Flow rate | 光流速率 |
| BRate | Body rate | 机体角速率 |
| LPred | Los pred | 光流预测 |

---

### OFG

- **Description:** OFfboard-Guided - an advanced version of GUIDED for companion computers that includes rate/s.
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Arsp | target airspeed cm | 目标空速 |
| ArspA | target airspeed accel | 目标空速加速度 |
| Alt | target alt | 目标高度 |
| AltA | target alt velocity (rate of change) | 目标高度变化率 |
| AltF | target alt frame (MAVLink) | 目标高度坐标系 |
| Hdg | target heading | 目标航向 |
| HdgA | target heading lim | 目标航向限制 |
| AltL | target alt frame (Location) | 目标高度坐标系位置 |

---

### ORGN

- **Description:** Vehicle navigation origin or other notable position
- **Source:** `\libraries\AP_AHRS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Type | Position type [Enum: AP_AHRS::LogOriginType] | 位置类型 |
| Lat | Position latitude | 纬度 |
| Lng | Position longitude | 经度 |
| Alt | Position altitude | 高度 |

---

### PARM

- **Description:** parameter value
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Name | parameter name | 参数名称 |
| Value | parameter value | 参数值 |
| Default | default parameter value for this board and config | 默认参数值 |

---

### PIDD

- **Description:** Proportional/Integral/Derivative gain values
- **Source:** `\Blimp\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tar | desired value | 期望值 |
| Act | achieved value | 实际值 |
| Err | error between target and achieved | 误差 |
| P | proportional part of PID | 比例项 |
| I | integral part of PID | 积分项 |
| D | derivative part of PID | 微分项 |
| FF | controller feed-forward portion of response | 前馈项 |
| DFF | controller derivative feed-forward portion of response | 微分前馈项 |
| Dmod | scaler applied to D gain to reduce limit cycling | D增益调整系数 |
| SRate | slew rate | 变化率 |
| Flags | bitmask of PID state flags [Bitmask: log_PID_Flags] | PID状态标志 |

---

### PIDG

- **Description:** Plane Proportional/Integral/Derivative gain values for Heading when using COMMAND_INT control.
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tar | desired value | 期望值 |
| Act | achieved value | 实际值 |
| Err | error between target and achieved | 误差 |
| P | proportional part of PID | 比例项 |
| I | integral part of PID | 积分项 |
| D | derivative part of PID | 微分项 |
| FF | controller feed-forward portion of response | 前馈项 |
| DFF | controller derivative feed-forward portion of response | 微分前馈项 |
| Dmod | scaler applied to D gain to reduce limit cycling | D增益调整系数 |
| SRate | slew rate | 变化率 |
| Flags | bitmask of PID state flags [Bitmask: log_PID_Flags] | PID状态标志 |

---

### PIDR

- **Description:** Proportional/Integral/Derivative gain values for East/West velocity
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tar | desired value | 期望值 |
| Act | achieved value | 实际值 |
| Err | error between target and achieved | 误差 |
| P | proportional part of PID | 比例项 |
| I | integral part of PID | 积分项 |
| D | derivative part of PID | 微分项 |
| FF | controller feed-forward portion of response | 前馈项 |
| DFF | controller derivative feed-forward portion of response | 微分前馈项 |
| Dmod | scaler applied to D gain to reduce limit cycling | D增益调整系数 |
| SRate | slew rate used in slew limiter | 斜坡限制器变化率 |
| Flags | bitmask of PID state flags [Bitmask: log_PID_Flags] | PID状态标志 |

---

### PIQR

- **Description:** QuadPlane Proportional/Integral/Derivative gain values for vertical acceleration
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tar | desired value | 期望值 |
| Act | achieved value | 实际值 |
| Err | error between target and achieved | 误差 |
| P | proportional part of PID | 比例项 |
| I | integral part of PID | 积分项 |
| D | derivative part of PID | 微分项 |
| FF | controller feed-forward portion of response | 前馈项 |
| DFF | controller derivative feed-forward portion of response | 微分前馈项 |
| Dmod | scaler applied to D gain to reduce limit cycling | D增益调整系数 |
| SRate | slew rate | 变化率 |
| Flags | bitmask of PID state flags [Bitmask: log_PID_Flags] | PID状态标志 |

---

### PIVD

- **Description:** Proportional/Integral/Derivative gain values
- **Source:** `\Blimp\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tar | desired value | 期望值 |
| Act | achieved value | 实际值 |
| Err | error between target and achieved | 误差 |
| P | proportional part of PID | 比例项 |
| I | integral part of PID | 积分项 |
| D | derivative part of PID | 微分项 |
| FF | controller feed-forward portion of response | 前馈项 |
| DFF | controller derivative feed-forward portion of response | 微分前馈项 |
| Dmod | scaler applied to D gain to reduce limit cycling | D增益调整系数 |
| SRate | slew rate | 变化率 |
| Flags | bitmask of PID state flags [Bitmask: log_PID_Flags] | PID状态标志 |

---

### PIVE

- **Description:** Proportional/Integral/Derivative gain values
- **Source:** `\Blimp\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tar | desired value | 期望值 |
| Act | achieved value | 实际值 |
| Err | error between target and achieved | 误差 |
| P | proportional part of PID | 比例项 |
| I | integral part of PID | 积分项 |
| D | derivative part of PID | 微分项 |
| FF | controller feed-forward portion of response | 前馈项 |
| DFF | controller derivative feed-forward portion of response | 微分前馈项 |
| Dmod | scaler applied to D gain to reduce limit cycling | D增益调整系数 |
| SRate | slew rate | 变化率 |
| Flags | bitmask of PID state flags [Bitmask: log_PID_Flags] | PID状态标志 |

---

### PIVN

- **Description:** Proportional/Integral/Derivative gain values
- **Source:** `\Blimp\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tar | desired value | 期望值 |
| Act | achieved value | 实际值 |
| Err | error between target and achieved | 误差 |
| P | proportional part of PID | 比例项 |
| I | integral part of PID | 积分项 |
| D | derivative part of PID | 微分项 |
| FF | controller feed-forward portion of response | 前馈项 |
| DFF | controller derivative feed-forward portion of response | 微分前馈项 |
| Dmod | scaler applied to D gain to reduce limit cycling | D增益调整系数 |
| SRate | slew rate | 变化率 |
| Flags | bitmask of PID state flags [Bitmask: log_PID_Flags] | PID状态标志 |

---

### PIVY

- **Description:** Proportional/Integral/Derivative gain values
- **Source:** `\Blimp\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tar | desired value | 期望值 |
| Act | achieved value | 实际值 |
| Err | error between target and achieved | 误差 |
| P | proportional part of PID | 比例项 |
| I | integral part of PID | 积分项 |
| D | derivative part of PID | 微分项 |
| FF | controller feed-forward portion of response | 前馈项 |
| DFF | controller derivative feed-forward portion of response | 微分前馈项 |
| Dmod | scaler applied to D gain to reduce limit cycling | D增益调整系数 |
| SRate | slew rate | 变化率 |
| Flags | bitmask of PID state flags [Bitmask: log_PID_Flags] | PID状态标志 |

---

### PL

- **Description:** Precision Landing messages
- **Source:** `\libraries\AC_PrecLand\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Heal | True if Precision Landing is healthy | 精确着陆是否健康 |
| TAcq | True if landing target is detected | 是否检测到着陆目标 |
| pX | Target position relative to vehicle, X-Axis (0 if target not found) | 目标相对位置X轴 |
| pY | Target position relative to vehicle, Y-Axis (0 if target not found) | 目标相对位置Y轴 |
| vX | Target velocity relative to vehicle, X-Axis (0 if target not found) | 目标相对速度X轴 |
| vY | Target velocity relative to vehicle, Y-Axis (0 if target not found) | 目标相对速度Y轴 |
| mX | Target's relative to origin position as 3-D Vector, X-Axis | 目标相对原点位置X轴 |
| mY | Target's relative to origin position as 3-D Vector, Y-Axis | 目标相对原点位置Y轴 |
| mZ | Target's relative to origin position as 3-D Vector, Z-Axis | 目标相对原点位置Z轴 |
| LastMeasMS | Time when target was last detected | 最后检测到目标的时间 |
| EKFOutl | EKF's outlier count | EKF异常值计数 |
| Est | Type of estimator used | 估计器类型 |

---

### PM

- **Description:** autopilot system performance and general data dumping ground
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| LR | Main loop rate | 主循环频率 |
| NLon | Number of long loops detected | 检测到的慢循环数 |
| NL | Number of measurement loops for this message | 本消息测量循环数 |
| MaxT | Maximum loop time | 最大循环时间 |
| Mem | Free memory available | 可用空闲内存 |
| Load | System processor load | 系统处理器负载 |
| InE | Internal error mask; which internal errors have been detected [Bitmask: AP_InternalError::error_t] | 内部错误掩码 |
| ErrL | Internal error line number; last line number on which a internal error was detected | 内部错误行号 |
| ErC | Internal error count; how many internal errors have been detected | 内部错误计数 |
| SPIC | Number of SPI transactions processed | SPI事务处理数 |
| I2CC | Number of i2c transactions processed | I2C事务处理数 |
| I2CI | Number of i2c interrupts serviced | I2C中断服务数 |
| Ex | number of microseconds being added to each loop to address scheduler overruns | 调度器超时补偿微秒数 |
| R | RTC time, time since Unix epoch | RTC时间 |

---

### POS

- **Description:** Canonical vehicle position
- **Source:** `\libraries\AP_AHRS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Lat | Canonical vehicle latitude | 飞行器纬度 |
| Lng | Canonical vehicle longitude | 飞行器经度 |
| Alt | Canonical vehicle altitude | 飞行器高度 |
| RelHomeAlt | Canonical vehicle altitude relative to home | 相对家的高度 |
| RelOriginAlt | Canonical vehicle altitude relative to navigation origin | 相对导航原点的高度 |

---

### POWR

- **Description:** System power information
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Vcc | Flight board voltage | 飞控板电压 |
| VServo | Servo rail voltage | 舵机 rail 电压 |
| Flags | System power flags [Bitmask: AP_HAL::AnalogIn::PowerStatusFlag] | 系统电源标志 |
| AccFlags | Accumulated System power flags; all flags which have ever been set [Bitmask: AP_HAL::AnalogIn::PowerStatusFlag] | 累积系统电源标志 |
| Safety | Hardware Safety Switch status | 硬件安全开关状态 |

---

### PRTN

- **Description:** Plane Parameter Tuning data
- **Source:** `\libraries\AP_Tuning\AP_Tuning.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Set | Parameter set being tuned | 被调参数集 |
| Parm | Parameter being tuned | 被调参数 |
| Value | Current parameter value | 当前参数值 |
| CenterValue | Center value (startpoint of current modifications) of parameter being tuned | 中心值 |

---

### PRX

- **Description:** Proximity Filtered sensor data
- **Source:** `\libraries\AP_Proximity\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Layer | Pitch(instance) at which the obstacle is at. 0th layer {-75,-45} degrees. 1st layer {-45,-15} degrees. 2nd layer {-15, 15} degrees. 3rd layer {15, 45} degrees. 4th layer {45,75} degrees. Minimum distance in each layer will be logged. | 障碍物所在层 |
| He | True if proximity sensor is healthy | 传感器是否健康 |
| D0 | Nearest object in sector surrounding 0-degrees | 0度方向最近障碍物 |
| D45 | Nearest object in sector surrounding 45-degrees | 45度方向最近障碍物 |
| D90 | Nearest object in sector surrounding 90-degrees | 90度方向最近障碍物 |
| D135 | Nearest object in sector surrounding 135-degrees | 135度方向最近障碍物 |
| D180 | Nearest object in sector surrounding 180-degrees | 180度方向最近障碍物 |
| D225 | Nearest object in sector surrounding 225-degrees | 225度方向最近障碍物 |
| D270 | Nearest object in sector surrounding 270-degrees | 270度方向最近障碍物 |
| D315 | Nearest object in sector surrounding 315-degrees | 315度方向最近障碍物 |
| DUp | Nearest object in upwards direction | 向上最近障碍物 |
| CAn | Angle to closest object | 最近障碍物角度 |
| CDis | Distance to closest object | 最近障碍物距离 |

---

### PRXR

- **Description:** Proximity Raw sensor data
- **Source:** `\libraries\AP_Proximity\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Layer | Pitch(instance) at which the obstacle is at. 0th layer {-75,-45} degrees. 1st layer {-45,-15} degrees. 2nd layer {-15, 15} degrees. 3rd layer {15, 45} degrees. 4th layer {45,75} degrees. Minimum distance in each layer will be logged. | 障碍物所在层 |
| D0 | Nearest object in sector surrounding 0-degrees | 0度方向最近障碍物 |
| D45 | Nearest object in sector surrounding 45-degrees | 45度方向最近障碍物 |
| D90 | Nearest object in sector surrounding 90-degrees | 90度方向最近障碍物 |
| D135 | Nearest object in sector surrounding 135-degrees | 135度方向最近障碍物 |
| D180 | Nearest object in sector surrounding 180-degrees | 180度方向最近障碍物 |
| D225 | Nearest object in sector surrounding 225-degrees | 225度方向最近障碍物 |
| D270 | Nearest object in sector surrounding 270-degrees | 270度方向最近障碍物 |
| D315 | Nearest object in sector surrounding 315-degrees | 315度方向最近障碍物 |

---

### PSCD

- **Description:** Position Control Down
- **Source:** `\libraries\AC_AttitudeControl\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| DPD | Desired position relative to EKF origin + Offsets | 期望下沉位置 |
| TPD | Target position relative to EKF origin | 目标下沉位置 |
| PD | Position relative to EKF origin | 实际下沉位置 |
| DVD | Desired velocity Down | 期望下沉速度 |
| TVD | Target velocity Down | 目标下沉速度 |
| VD | Velocity Down | 实际下沉速度 |
| DAD | Desired acceleration Down | 期望下沉加速度 |
| TAD | Target acceleration Down | 目标下沉加速度 |
| AD | Acceleration Down | 实际下沉加速度 |

---

### PSCE

- **Description:** Position Control East
- **Source:** `\libraries\AC_AttitudeControl\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| DPE | Desired position relative to EKF origin + Offsets | 期望东向位置 |
| TPE | Target position relative to EKF origin | 目标东向位置 |
| PE | Position relative to EKF origin | 实际东向位置 |
| DVE | Desired velocity East | 期望东向速度 |
| TVE | Target velocity East | 目标东向速度 |
| VE | Velocity East | 实际东向速度 |
| DAE | Desired acceleration East | 期望东向加速度 |
| TAE | Target acceleration East | 目标东向加速度 |
| AE | Acceleration East | 实际东向加速度 |

---

### PSCN

- **Description:** Position Control North
- **Source:** `\libraries\AC_AttitudeControl\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| DPN | Desired position relative to EKF origin | 期望北向位置 |
| TPN | Target position relative to EKF origin | 目标北向位置 |
| PN | Position relative to EKF origin | 实际北向位置 |
| DVN | Desired velocity North | 期望北向速度 |
| TVN | Target velocity North | 目标北向速度 |
| VN | Velocity North | 实际北向速度 |
| DAN | Desired acceleration North | 期望北向加速度 |
| TAN | Target acceleration North | 目标北向加速度 |
| AN | Acceleration North | 实际北向加速度 |

---

### PSOD

- **Description:** Position Control Offsets Down
- **Source:** `\libraries\AC_AttitudeControl\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| TPOD | Target position offset Down | 目标位置偏移下沉 |
| POD | Position offset Down | 位置偏移下沉 |
| TVOD | Target velocity offset Down | 目标速度偏移下沉 |
| VOD | Velocity offset Down | 速度偏移下沉 |
| TAOD | Target acceleration offset Down | 目标加速度偏移下沉 |
| AOD | Acceleration offset Down | 加速度偏移下沉 |

---

### PSOE

- **Description:** Position Control Offsets East
- **Source:** `\libraries\AC_AttitudeControl\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| TPOE | Target position offset East | 目标位置偏移东向 |
| POE | Position offset East | 位置偏移东向 |
| TVOE | Target velocity offset East | 目标速度偏移东向 |
| VOE | Velocity offset East | 速度偏移东向 |
| TAOE | Target acceleration offset East | 目标加速度偏移东向 |
| AOE | Acceleration offset East | 加速度偏移东向 |

---

### PSON

- **Description:** Position Control Offsets North
- **Source:** `\libraries\AC_AttitudeControl\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| TPON | Target position offset North | 目标位置偏移北向 |
| PON | Position offset North | 位置偏移北向 |
| TVON | Target velocity offset North | 目标速度偏移北向 |
| VON | Velocity offset North | 速度偏移北向 |
| TAON | Target acceleration offset North | 目标加速度偏移北向 |
| AON | Acceleration offset North | 加速度偏移北向 |

---

### PSOT

- **Description:** Position Control Offsets Terrain (Down)
- **Source:** `\libraries\AC_AttitudeControl\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| TPOT | Target position offset Terrain | 目标地形位置偏移 |
| POT | Position offset Terrain | 地形位置偏移 |
| TVOT | Target velocity offset Terrain | 目标地形速度偏移 |
| VOT | Velocity offset Terrain | 地形速度偏移 |
| TAOT | Target acceleration offset Terrain | 目标地形加速度偏移 |
| AOT | Acceleration offset Terrain | 地形加速度偏移 |

---

### PTUN

- **Description:** Parameter Tuning information
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Param | Parameter being tuned | 被调参数 |
| TunVal | Normalized value used inside tuning() function | 归一化调参值 |
| TunMin | Tuning minimum limit | 调参最小限制 |
| TunMax | Tuning maximum limit | 调参最大限制 |
| NIn | normalaised control input (normalised -1 to 1 value) | 归一化控制输入 |

---

### QBRK

- **Description:** Quadplane Braking
- **Source:** `\ArduPlane\quadplane.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| SpdScaler | braking speed scaler | 制动速度比例系数 |
| NPULCD | upper limit for navigation pitch | 导航俯仰上限 |
| QBPLCD | upper limit for back transition pitch | 回转换俯仰上限 |
| NPCD | demanded navigation pitch | 导航俯仰需求 |

---

### QPOS

- **Description:** Quadplane position data
- **Source:** `\ArduPlane\quadplane.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| State | Position control state [Enum: QuadPlane::position_control_state] | 位置控制状态 |
| Dist | Distance to next waypoint | 到下一航点距离 |
| TSpd | Target speed | 目标速度 |
| TAcc | Target acceleration | 目标加速度 |
| OShoot | True if landing point is overshot or heading off by more than 60 degrees | 是否错过着陆点 |

---

### QTUN

- **Description:** QuadPlane vertical tuning message
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| ThI | throttle input | 油门输入 |
| ABst | angle boost | 角度增强 |
| ThO | throttle output | 油门输出 |
| ThH | calculated hover throttle | 计算悬停油门 |
| DAlt | desired altitude | 期望高度 |
| Alt | achieved altitude | 实际高度 |
| BAlt | barometric altitude | 气压高度 |
| DCRt | desired climb rate | 期望爬升率 |
| CRt | climb rate | 实际爬升率 |
| TMix | transition throttle mix value | 转换油门混合值 |
| Trn | Transition state: 0-AirspeedWait,1-Timer,2-Done / TailSitter: 0-FW Wait,1-VTOL Wait,2-Done | 转换状态 |
| Ast | bitmask of assistance flags [Bitmask: log_assistance_flags] | 辅助标志 |

---

### QWIK

- **Description:** Quicktune
- **Source:** `\libraries\AP_Quicktune\AP_Quicktune.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| ParamNo | number of parameter being tuned | 被调参数编号 |
| SRate | slew rate | 变化率 |
| Gain | test gain for current axis and PID element | 当前轴和PID元的测试增益 |
| Param | name of parameter being being tuned | 被调参数名称 |

---

### RAD

- **Description:** Telemetry radio statistics
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| RSSI | RSSI | RSSI |
| RemRSSI | RSSI reported from remote radio | 遥控器报告的RSSI |
| TxBuf | number of bytes in radio ready to be sent | 待发送字节数 |
| Noise | local noise floor | 本地噪声底 |
| RemNoise | local noise floor reported from remote radio | 遥控器报告的噪声底 |
| RxErrors | damaged packet count | 损坏数据包计数 |
| Fixed | fixed damaged packet count | 已修复损坏数据包计数 |

---

### RALY

- **Description:** Rally point information
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tot | total number of rally points onboard | 机载集结点总数 |
| Seq | this rally point's sequence number | 集结点序号 |
| Lat | latitude of rally point | 集结点纬度 |
| Lng | longitude of rally point | 集结点经度 |
| Alt | altitude of rally point | 集结点高度 |
| Flags | altitude frame flags | 高度框架标志 |

---

### RASH

- **Description:** Replay Airspeed Sensor Header
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Primary | airspeed instance number | 空速实例编号 |
| NumInst | number of airspeed instances | 空速实例数量 |

---

### RASI

- **Description:** Replay Airspeed Sensor Instance data
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| pd | measured airspeed | 测量空速 |
| UpdateMS | timestamp of measured airspeed | 空速测量时间戳 |
| H | indicator of airspeed sensor health | 空速传感器健康指示 |
| Use | true if airspeed is configured to be used | 是否配置使用空速 |
| I | airspeed instance number | 空速实例编号 |

---

### RATE

- **Description:** Desired and achieved vehicle attitude rates. Not logged in Fixed Wing Plane modes.
- **Source:** `\libraries\AC_AttitudeControl\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| RDes | vehicle desired roll rate | 期望横滚角速率 |
| R | achieved vehicle roll rate | 实际横滚角速率 |
| ROut | normalized output for Roll | 横滚标准化输出 |
| PDes | vehicle desired pitch rate | 期望俯仰角速率 |
| P | vehicle pitch rate | 实际俯仰角速率 |
| POut | normalized output for Pitch | 俯仰标准化输出 |
| Y | achieved vehicle yaw rate | 实际偏航角速率 |
| YOut | normalized output for Yaw | 偏航标准化输出 |
| YDes | vehicle desired yaw rate | 期望偏航角速率 |
| ADes | desired vehicle vertical acceleration | 期望垂直加速度 |
| A | achieved vehicle vertical acceleration | 实际垂直加速度 |
| AOut | percentage of vertical thrust output current being used | 垂直推力输出百分比 |
| AOutSlew | vertical thrust output slew rate | 垂直推力输出变化率 |

---

### RBCH

- **Description:** Replay Data Beacon Header
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| PX | zero, unused | 零（未使用） |
| PY | zero, unused | 零（未使用） |
| PZ | zero, unused | 零（未使用） |
| AE | zero, unused | 零（未使用） |
| OLat | origin latitude | 原点纬度 |
| OLng | origin longitude | 原点经度 |
| OAlt | origin altitude | 原点高度 |
| Flags | vehicle_position_ned_returncode,get_origin_returncode,enabled | 标志 |
| NumInst | number of beacons | 信标数量 |

---

### RBCI

- **Description:** Replay Data Beacon Instance
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| LU | last update from this beacon instance | 最后更新时间 |
| PX | beacon distance from origin, X-axis | 信标相对原点X轴距离 |
| PY | beacon distance from origin, Y-axis | 信标相对原点Y轴距离 |
| PZ | beacon distance from origin, Z-axis | 信标相对原点Z轴距离 |
| Dist | distance to beacon | 到信标距离 |
| H | beacon data health |
| I | beacon instance number |

---

### RBOH

- **Description:** Replay body odometry data
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Q | data quality measure | 数据质量度量 |
| DPX | delta-position-X | 位置变化量X |
| DPY | delta-position-Y | 位置变化量Y |
| DPZ | delta-position-Z | 位置变化量Z |
| DAX | delta-angle-X | 角度变化量X |
| DAY | delta-angle-Y | 角度变化量Y |
| DAZ | delta-angle-Z | 角度变化量Z |
| DT | delta-time | 时间增量 |
| TS | data timestamp | 数据时间戳 |
| OX | zero, unused | 零（未使用） |
| OY | zero, unused | 零（未使用） |
| OZ | zero, unused | 零（未使用） |
| D | zero, unused | 零（未使用） |

---

### RBRH

- **Description:** Replay Data Barometer Header
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Primary | primary barometer instance number | 主气压计实例编号 |
| NumInst | number of barometer sensors | 气压计数量 |

---

### RBRI

- **Description:** Replay Data Barometer Instance
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| LastUpdate | timestamp of barometer data | 气压计数据时间戳 |
| Alt | barometer altitude estimate | 气压计高度估计 |
| H | barometer sensor health indication | 气压计健康指示 |
| I | barometer instance number | 气压计实例编号 |

---

### RCDA

- **Description:** Raw RC data
- **Source:** `\libraries\AP_RCProtocol\AP_RCProtocol_Backend.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| TS | data arrival timestamp | 数据到达时间戳 |
| Prot | Protocol currently being decoded | 当前解码协议 |
| Len | Number of valid bytes in message | 消息有效字节数 |
| U0 | first quartet of bytes | 第一个四字节组 |
| U1 | second quartet of bytes | 第二个四字节组 |
| U2 | third quartet of bytes | 第三个四字节组 |
| U3 | fourth quartet of bytes | 第四个四字节组 |
| U4 | fifth quartet of bytes | 第五个四字节组 |
| U5 | sixth quartet of bytes | 第六个四字节组 |
| U6 | seventh quartet of bytes | 第七个四字节组 |
| U7 | eight quartet of bytes | 第八个四字节组 |
| U8 | ninth quartet of bytes | 第九个四字节组 |
| U9 | tenth quartet of bytes | 第十个四字节组 |

---

### RCI2

- **Description:** (More) RC input channels to vehicle
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C15 | channel 15 input | 通道15输入 |
| C16 | channel 16 input | 通道16输入 |
| OMask | bitmask of RC channels being overridden by mavlink input | 被MAVLink覆盖的RC通道位掩码 |
| Flags | bitmask of RC state flags [Bitmask: AP_Logger::RCLoggingFlags] | RC状态标志 |

---

### RCIN

- **Description:** RC input channels to vehicle
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C1 | channel 1 input | 通道1输入 |
| C2 | channel 2 input | 通道2输入 |
| C3 | channel 3 input | 通道3输入 |
| C4 | channel 4 input | 通道4输入 |
| C5 | channel 5 input | 通道5输入 |
| C6 | channel 6 input | 通道6输入 |
| C7 | channel 7 input | 通道7输入 |
| C8 | channel 8 input | 通道8输入 |
| C9 | channel 9 input | 通道9输入 |
| C10 | channel 10 input | 通道10输入 |
| C11 | channel 11 input | 通道11输入 |
| C12 | channel 12 input | 通道12输入 |
| C13 | channel 13 input | 通道13输入 |
| C14 | channel 14 input | 通道14输入 |

---

### RCO2

- **Description:** Servo channel output values 15 to 18
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C15 | channel 15 output | 通道15输出 |
| C16 | channel 16 output | 通道16输出 |
| C17 | channel 17 output | 通道17输出 |
| C18 | channel 18 output | 通道18输出 |

---

### RCO3

- **Description:** Servo channel output values 19 to 32
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C19 | channel 19 output | 通道19输出 |
| C20 | channel 20 output | 通道20输出 |
| C21 | channel 21 output | 通道21输出 |
| C22 | channel 22 output | 通道22输出 |
| C23 | channel 23 output | 通道23输出 |
| C24 | channel 24 output | 通道24输出 |
| C25 | channel 25 output | 通道25输出 |
| C26 | channel 26 output | 通道26输出 |
| C27 | channel 27 output | 通道27输出 |
| C28 | channel 28 output | 通道28输出 |
| C29 | channel 29 output | 通道29输出 |
| C30 | channel 30 output | 通道30输出 |
| C31 | channel 31 output | 通道31输出 |
| C32 | channel 32 output | 通道32输出 |

---

### RCOU

- **Description:** Servo channel output values 1 to 14
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C1 | channel 1 output | 通道1输出 |
| C2 | channel 2 output | 通道2输出 |
| C3 | channel 3 output | 通道3输出 |
| C4 | channel 4 output | 通道4输出 |
| C5 | channel 5 output | 通道5输出 |
| C6 | channel 6 output | 通道6输出 |
| C7 | channel 7 output | 通道7输出 |
| C8 | channel 8 output | 通道8输出 |
| C9 | channel 9 output | 通道9输出 |
| C10 | channel 10 output | 通道10输出 |
| C11 | channel 11 output | 通道11输出 |
| C12 | channel 12 output | 通道12输出 |
| C13 | channel 13 output | 通道13输出 |
| C14 | channel 14 output | 通道14输出 |

---

### RELY

- **Description:** Relay state
- **Source:** `\libraries\AP_Relay\AP_Relay.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Instance | relay instance number | 继电器实例编号 |
| State | current state | 当前状态 |

---

### REPH

- **Description:** Replay external position data
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| PX | external position estimate, X-axis | 外部位置估计，X轴 |
| PY | external position estimate, Y-axis | 外部位置估计，Y轴 |
| PZ | external position estimate, Z-axis | 外部位置估计，Z轴 |
| Q1 | external attitude quaternion | 外部姿态四元数 |
| Q2 | external attitude quaternion | 外部姿态四元数 |
| Q3 | external attitude quaternion | 外部姿态四元数 |
| Q4 | external attitude quaternion | 外部姿态四元数 |
| PEr | external position error estimate | 外部位置误差估计 |
| AEr | external attitude error estimate | 外部姿态误差估计 |
| TS | timestamp on external error estimate | 外部误差估计的时间戳 |
| RT | timestamp of last external reset | 最后一次外部重置的时间戳 |
| D | delay on external data | 外部数据的延迟 |

---

### REV2

- **Description:** Replay Event (EKF2)
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Event | external event injected into EKF [Enum: AP_DAL::Event] | 注入EKF的外部事件 |

---

### REV3

- **Description:** Replay Event (EKF3)
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Event | external event injected into EKF [Enum: AP_DAL::Event] | 注入EKF的外部事件 |

---

### REVH

- **Description:** Replay external velocity data
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| VX | external velocity estimate, X-axis | 外部速度估计，X轴 |
| VY | external velocity estimate, Y-axis | 外部速度估计，Y轴 |
| VZ | external velocity estimate, Z-axis | 外部速度估计，Z轴 |
| Er | error in velocity estimate | 速度估计误差 |
| TS | timestamp of velocity estimate | 速度估计的时间戳 |
| D | delay in external velocity data | 外部速度数据的延迟 |

---

### REY3

- **Description:** Replay Euler Yaw event
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| yawangle | externally supplied yaw angle | 外部提供的偏航角 |
| yawangleerr | error in externally supplied yaw angle | 外部提供的偏航角误差 |
| timestamp_ms | timestamp associated with yaw angle and yaw angle error | 与偏航角和偏航角误差关联的时间戳 |
| type | number that needs documenting | 需要记录的数字 |

---

### RFND

- **Description:** Rangefinder sensor information
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Instance | rangefinder instance number this data is from | 此数据来源的测距仪实例编号 |
| Dist | Reported distance from sensor | 传感器报告的距离 |
| Stat | Sensor state [Enum: RangeFinder::Status] | 传感器状态 |
| Orient | Sensor orientation [Enum: Rotation] | 传感器方向 |
| Quality | Signal quality. -1 means invalid, 0 is no signal, 100 is perfect signal | 信号质量，-1表示无效，0表示无信号，100表示完美信号 |

---

### RFRF

- **Description:** Replay FRame data - Finished frame
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| FTypes | accumulated method calls made during frame [Bitmask: AP_DAL::FrameType] | 帧期间累积的方法调用 |
| Slow | true if we are not keeping up with IMU loop rate | 如果无法跟上IMU循环率则为真 |

---

### RFRH

- **Description:** Replay FRame Header
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| TF | Time flying | 飞行时间 |

---

### RFRN

- **Description:** Replay FRame - aNother frame header
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| HLat | home latitude | 家用纬度 |
| HLon | home latitude | 家用经度 |
| HAlt | home altitude AMSL | 家用海拔高度 |
| E2T | EAS to TAS factor | 空速转真空速因子 |
| AM | available memory | 可用内存 |
| TX | AHRS trim X | AHRS配平X |
| TY | AHRS trim Y | AHRS配平Y |
| TZ | AHRS trim Z | AHRS配平Z |
| VC | AHRS Vehicle Class | AHRS飞行器类别 |
| EKT | configured EKF type [Enum: AP_DAL::EKFType] | 配置的EKF类型 |
| Flags | bitmask of boolean state [Bitmask: AP_DAL::RFRNFlags] | 布尔状态位掩码 |

---

### RGPH

- **Description:** Replay Data GPS Header
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| NumInst | number of GPS sensors | GPS传感器数量 |
| Primary | instance number of primary sensor | 主传感器实例编号 |

---

### RGPI

- **Description:** Replay Data GPS Instance, infrequently changing data
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| OX | antenna body-frame offset, X-axis | 天线机体坐标系偏移，X轴 |
| OY | antenna body-frame offset, Y-axis | 天线机体坐标系偏移，Y轴 |
| OZ | antenna body-frame offset, Z-axis | 天线机体坐标系偏移，Z轴 |
| Lg | GPS time lag | GPS时间延迟 |
| Flags | various GPS flags | 各种GPS标志 |
| Stat | GPS fix status | GPS定位状态 |
| NSats | number of satellites GPS is using | GPS使用的卫星数量 |
| I | GPS sensor instance number | GPS传感器实例编号 |

---

### RGPJ

- **Description:** Replay Data GPS Instance - rapidly changing data
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TS | GPS data timestamp | GPS数据时间戳 |
| VX | GPS velocity, North | GPS速度，北向 |
| VY | GPS velocity, East | GPS速度，东向 |
| VZ | GPS velocity, Down | GPS速度，向下 |
| SA | speed accuracy | 速度精度 |
| Y | GPS yaw | GPS偏航 |
| YA | GPS yaw accuracy | GPS偏航精度 |
| YT | timestamp of GPS yaw estimate | GPS偏航估计的时间戳 |
| Lat | latitude | 纬度 |
| Lon | longitude | 经度 |
| Alt | altitude | 高度 |
| HA | horizontal accuracy | 水平精度 |
| VA | vertical accuracy | 垂直精度 |
| HD | HDOP | HDOP |
| I | GPS sensor instance number | GPS传感器实例编号 |

---

### RICH

- **Description:** Richenpower generator telemetry
- **Source:** `\libraries\AP_Generator\AP_Generator_RichenPower.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| runTime | total generator runtime | 发电机总运行时间 |
| maintTime | time until generator requires maintenance | 发电机需要维护的剩余时间 |
| errors | bitmask of error received from generator | 发电机接收错误的位掩码 |
| rpm | current generator RPM | 当前发电机转速 |
| ovolt | output voltage | 输出电压 |
| ocurr | output current | 输出电流 |
| mode | generator mode; idle/run/charge/balance | 发电机模式；怠速/运行/充电/平衡 |

---

### RISH

- **Description:** Replay Inertial Sensor header
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| LR | INS loop rate | INS循环速率 |
| PG | primary gyro index | 主陀螺仪索引 |
| PA | primary accel index | 主加速度计索引 |
| LD | INS loop-delta-t | INS循环时间差 |
| AC | accel count | 加速度计计数 |
| GC | gyro count | 陀螺仪计数 |

---

### RISI

- **Description:** Replay Inertial Sensor instance data
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| DVX | x-axis delta-velocity | X轴速度增量 |
| DVY | y-axis delta-velocity | Y轴速度增量 |
| DVZ | z-axis delta-velocity | Z轴速度增量 |
| DAX | x-axis delta-angle | X轴角度增量 |
| DAY | y-axis delta-angle | Y轴角度增量 |
| DAZ | z-axis delta-angle | Z轴角度增量 |
| DVDT | delta-velocity-delta-time | 速度增量与时间增量之比 |
| DADT | delta-angle-delta-time | 角度增量与时间增量之比 |
| Flags | use-accel, use-gyro, delta-vel-valid, delta-accel-valid | 标志位 |
| I | IMU instance | IMU实例 |

---

### RMGH

- **Description:** Replay Data Magnetometer Header
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Dec | vehicle declination | 飞行器磁偏角 |
| Avail | true if the compass library is marking itself as available | 罗盘库标记自身可用时为真 |
| NumInst | number of compass instances | 罗盘实例数量 |
| AutoDec | true if compass autodeclination is enabled | 罗盘自动磁偏角启用时为真 |
| NumEna | number of enabled compass instances | 启用的罗盘实例数量 |
| LOE | true if compass learning of offsets is enabled | 罗盘偏移学习启用时为真 |
| C | true if compasses are consistent | 罗盘一致时为真 |
| FUsable | index of first usable compass | 第一个可用罗盘的索引 |

---

### RMGI

- **Description:** Replay Data Magnetometer Instance
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| LU | last update time for magnetometer data | 磁力计数据最后更新时间 |
| OX | mag sensor offset, X-axis | 磁传感器偏移，X轴 |
| OY | mag sensor offset, Y-axis | 磁传感器偏移，Y轴 |
| OZ | mag sensor offset, Z-axis | 磁传感器偏移，Z轴 |
| FX | field strength, X-axis | 磁场强度，X轴 |
| FY | field strength, Y-axis | 磁场强度，Y轴 |
| FZ | field strength, Z-axis | 磁场强度，Z轴 |
| UFY | true if compass is being used for yaw | 罗盘用于偏航时为真 |
| H | sensor health | 传感器健康状态 |
| HSF | compass has scale factor | 罗盘有比例因子 |
| I | magnetometer instance number | 磁力计实例编号 |

---

### ROFH

- **Description:** Replay optical flow data
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| FX | raw flow rate, X-axis | 原始光流速率，X轴 |
| FY | raw flow rate, Y-axis | 原始光流速率，Y轴 |
| GX | gyro rate, X-axis | 陀螺仪速率，X轴 |
| GY | gyro rate, Y-axis | 陀螺仪速率，Y轴 |
| Tms | measurement timestamp | 测量时间戳 |
| PX | gyro rate, X-axis | 陀螺仪速率，X轴 |
| PY | body-frame offset, Y-axis | 机体坐标系偏移，Y轴 |
| PZ | body-frame offset, Z-axis | 机体坐标系偏移，Z轴 |
| HgtOvr | sensor height override | 传感器高度覆盖 |
| Qual | flow quality measurement | 光流质量测量 |

---

### RPM

- **Description:** Data from RPM sensors
- **Source:** `\libraries\AP_RPM\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | Instance | 实例 |
| RPM | Sensor's rpm measurement | 传感器的转速测量值 |
| Qual | Signal quality | 信号质量 |
| H | Sensor Health (Bool) | 传感器健康状态 |

---

### RRNH

- **Description:** Replay Data Rangefinder Header
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| GCl | rangefinder ground clearance for downward-facing rangefinders | 向下测距仪的地面净空 |
| MaxD | rangefinder maximum distance for downward-facing rangefinders | 向下测距仪的最大距离 |
| NumSensors | number of rangefinder instances | 测距仪实例数量 |

---

### RRNI

- **Description:** Replay Data Rangefinder Instance
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| PX | rangefinder body-frame offset, X-axis | 测距仪机体坐标系偏移，X轴 |
| PY | rangefinder body-frame offset, Y-axis | 测距仪机体坐标系偏移，Y轴 |
| PZ | rangefinder body-frame offset, Z-axis | 测距仪机体坐标系偏移，Z轴 |
| Dist | Measured rangefinder distance | 测距仪测量距离 |
| Orient | orientation | 朝向 |
| Status | status | 状态 |
| I | rangefinder instance number | 测距仪实例编号 |

---

### RSLL

- **Description:** Replay Set Lat Lng event
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Lat | latitude | 纬度 |
| Lng | longitude | 经度 |
| PosAccSD | position accuracy, 1-StD | 位置精度，1标准差 |
| TS | timestamp of latitude/longitude | 纬度/经度的时间戳 |

---

### RSO2

- **Description:** Replay Set Origin event (EKF2)
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Lat | origin latitude | 原点纬度 |
| Lon | origin longitude | 原点经度 |
| Alt | origin altitude | 原点高度 |

---

### RSO3

- **Description:** Replay Set Origin event (EKF3)
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Lat | origin latitude | 原点纬度 |
| Lon | origin longitude | 原点经度 |
| Alt | origin altitude | 原点高度 |

---

### RSSI

- **Description:** Received Signal Strength Indicator for RC receiver
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| RXRSSI | RSSI | 接收信号强度指示 |
| RXLQ | RX Link Quality | 接收链路质量 |

---

### RTC

- **Description:** Information about RTC clock resets
- **Source:** `\libraries\AP_RTC\AP_RTC.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| old_utc | old time | 旧时间 |
| new_utc | new time | 新时间 |

---

### RTCM

- **Description:** GPS atmospheric perturbation data
- **Source:** `\libraries\AP_GPS\AP_GPS.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Chan | mavlink channel number this data was received on | 接收此数据的MAVLink通道编号 |
| RTCMId | ID field from RTCM packet | RTCM数据包的ID字段 |
| Len | RTCM packet length | RTCM数据包长度 |
| CRC | calculated crc32 for the packet | 数据包的CRC32校验值 |

---

### RTDT

- **Description:** Attitude controller time deltas
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| dt | current time delta | 当前时间增量 |
| dtAvg | current time delta average | 当前时间增量平均值 |
| dtMax | Max time delta since last log output | 自上次日志输出以来的最大时间增量 |
| dtMin | Min time delta since last log output | 自上次日志输出以来的最小时间增量 |

---

### RTER

- **Description:** Replay Terrain SRTM Altitude
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Alt | altitude above origin in meters | 相对于原点的高度，单位米 |

---

### RVOH

- **Description:** Replay Data Visual Odometry data
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| OX | offset, x-axis | 偏移量，X轴 |
| OY | offset, y-axis | 偏移量，Y轴 |
| OZ | offset, z-axis | 偏移量，Z轴 |
| Del | data delay | 数据延迟 |
| H | sensor health | 传感器健康状态 |
| Ena | sensor enabled | 传感器使能状态 |

---

### RWA2

- **Description:** Replay set-default-airspeed event (EKF2)
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Airspeed | default airspeed | 默认空速 |
| uncertainty | uncertainty in default airspeed | 默认空速的不确定度 |

---

### RWA3

- **Description:** Replay set-default-airspeed event (EKF3)
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| Airspeed | default airspeed | 默认空速 |
| Uncertainty | uncertainty in default airspeed | 默认空速的不确定度 |

---

### RWOH

- **Description:** Replay wheel odometry data
- **Source:** `\libraries\AP_DAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| DA | delta-angle | 角度增量 |
| DT | delta-time | 时间增量 |
| TS | data timestamp | 数据时间戳 |
| PX | sensor body-frame offset, x-axis | 传感器机体坐标系偏移，X轴 |
| PY | sensor body-frame offset, y-axis | 传感器机体坐标系偏移，Y轴 |
| PZ | sensor body-frame offset, z-axis | 传感器机体坐标系偏移，Z轴 |
| R | wheel radius | 轮子半径 |

---

### SA

- **Description:** Simple Avoidance messages
- **Source:** `\libraries\AC_Avoidance\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| State | True if Simple Avoidance is active | 简单避障激活时为真 |
| DVelX | Desired velocity, X-Axis (Velocity before Avoidance) | 期望速度，X轴（避障前的速度） |
| DVelY | Desired velocity, Y-Axis (Velocity before Avoidance) | 期望速度，Y轴（避障前的速度） |
| DVelZ | Desired velocity, Z-Axis (Velocity before Avoidance) | 期望速度，Z轴（避障前的速度） |
| MVelX | Modified velocity, X-Axis (Velocity after Avoidance) | 修改后的速度，X轴（避障后的速度） |
| MVelY | Modified velocity, Y-Axis (Velocity after Avoidance) | 修改后的速度，Y轴（避障后的速度） |
| MVelZ | Modified velocity, Z-Axis (Velocity after Avoidance) | 修改后的速度，Z轴（避障后的速度） |
| Back | True if vehicle is backing away | 飞行器正在后退时为真 |

---

### SAF1

- **Description:** Simulated Blimp Sin-Angles
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| afx | sin(x angle) | sin(X角度) |
| afy | sin(y angle) | sin(Y角度) |
| afz | sin(z angle) | sin(Z角度) |

---

### SAIL

- **Description:** Sailboat information
- **Source:** `\Rover\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tack | Current tack, 0 = port, 1 = starboard | 当前抢风，0=左舷，1=右舷 |
| TackThr | Apparent wind angle used for tack threshold | 用于抢风阈值的视风角 |
| MainOut | Normalized mainsail output | 标准化主帆输出 |
| WingOut | Normalized wingsail output | 标准化翼帆输出 |
| MastRotOut | Normalized direct-rotation mast output | 标准化直接旋转桅杆输出 |
| VMG | Velocity made good (speed at which vehicle is making progress directly towards destination) | 有效速度（飞行器直接朝向目的地的速度） |

---

### SAN1

- **Description:** Simulated Blimp Angles
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| anx | x angle | X角度 |
| any | y angle | Y角度 |
| anz | z angle | Z角度 |

---

### SAN2

- **Description:** Simulated Blimp Angles
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| anx | x earth-frame angle | X地心地轴角度 |
| any | y earth-frame angle | Y地心地轴角度 |
| anz | z earth-frame angle | Z地心地轴角度 |

---

### SBA1

- **Description:** Simulated Blimp Body-Frame accelerations
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| ax | x-axis acceleration | X轴加速度 |
| ay | y-axis acceleration | Y轴加速度 |
| az | z-axis acceleration | Z轴加速度 |

---

### SBLM

- **Description:** Simulated Blimp Rotational Accelerations
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| RAx | acceleration around X axis | X轴周围加速度 |
| RAy | acceleration around Y axis | Y轴周围加速度 |
| RAz | acceleration around Z axis | Z轴周围加速度 |

---

### SBPH

- **Description:** Swift Health Data
- **Source:** `\libraries\AP_GPS\LogStructure_SBP.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| CrcError | Number of packet CRC errors on serial connection | 串行连接上的数据包CRC错误数 |
| LastInject | Timestamp of last raw data injection to GPS | 上一次GPS原始数据注入的时间戳 |
| IARhyp | Current number of integer ambiguity hypotheses | 整数模糊假设的当前数量 |

---

### SBRE

- **Description:** Swift Time Data
- **Source:** `\libraries\AP_GPS\LogStructure_SBP.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| GWk | GPS week number | GPS周数 |
| GMS | Milliseconds through GPS week | GPS周内的毫秒数 |
| ns_residual | residual of milliseconds rounding in ns | 毫秒四舍五入的纳秒残差 |
| level | GPIO pin levels | GPIO引脚电平 |
| quality | time quality | 时间质量 |

---

### SCR

- **Description:** Scripting runtime stats
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Name | script name | 脚本名称 |
| Runtime | run time | 运行时间 |
| Total_mem | total memory usage of all scripts | 所有脚本的总内存使用量 |
| Run_mem | run memory usage | 运行内存使用量 |

---

### SCTL

- **Description:** Simulated Glider Drop control outputs
- **Source:** `\libraries\SITL\SIM_Glider.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Ail | aileron output | 副翼输出 |
| Elev | elevator output | 升降舵输出 |
| Rudd | rudder output | 方向舵输出 |

---

### SCVE

- **Description:** Debug message for SCurve internal error
- **Source:** `\libraries\AP_Math\SCurve.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Sm | duration of the raised cosine jerk profile | 升余弦加加速度轮廓的持续时间 |
| Jm | maximum value of the raised cosine jerk profile | 升余弦加加速度轮廓的最大值 |
| V0 | initial velocity magnitude | 初始速度大小 |
| Am | maximum constant acceleration | 最大恒定加速度 |
| Vm | maximum constant velocity | 最大恒定速度 |
| L | Length of the path | 路径长度 |
| Jm_out | maximum value of the raised cosine jerk profile | 升余弦加加速度轮廓的最大值 |
| tj_out | segment duration | 段持续时间 |
| t2_out | segment duration | 段持续时间 |
| t4_out | segment duration | 段持续时间 |
| t6_out | segment duration | 段持续时间 |

---

### SFA1

- **Description:** Simulated Blimp Fin Angles
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| f0 | fin 0 angle | 鳍0角度 |
| f1 | fin 1 angle | 鳍1角度 |
| f2 | fin 2 angle | 鳍2角度 |
| f3 | fin 3 angle | 鳍3角度 |

---

### SFAN

- **Description:** Simulated Blimp Servo Angles
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| f0 | fin 0 servo angle | 鳍0舵机角度 |
| f1 | fin 1 servo angle | 鳍1舵机角度 |
| f2 | fin 2 servo angle | 鳍2舵机角度 |
| f3 | fin 3 servo angle | 鳍3舵机角度 |

---

### SFN

- **Description:** Simulated Blimp Fin Forces
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| n0 | Fin 0 normal force | 鳍0法向力 |
| n1 | Fin 1 normal force | 鳍1法向力 |
| n2 | Fin 2 normal force | 鳍2法向力 |
| n3 | Fin 3 normal force | 鳍3法向力 |

---

### SFT

- **Description:** Simulated Blimp Fin Thrust
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| f0 | Fin 0 tangential thrust | 鳍0切向推力 |
| f1 | Fin 1 tangential thrust | 鳍1切向推力 |
| f2 | Fin 2 tangential thrust | 鳍2切向推力 |
| f3 | Fin 3 tangential thrust | 鳍3切向推力 |

---

### SFV1

- **Description:** Simulated Blimp Fin Velocities
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| f0 | fin 0 velocity | 鳍0速度 |
| f1 | fin 1 velocity | 鳍1速度 |
| f2 | fin 2 velocity | 鳍2速度 |
| f3 | fin 3 velocity | 鳍3速度 |

---

### SIDD

- **Description:** System ID data
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Time | Time reference for waveform | 波形时间参考 |
| Targ | Current waveform sample | 当前波形样本 |
| F | Instantaneous waveform frequency | 瞬时波形频率 |
| Gx | Delta angle, X-Axis | 角度增量，X轴 |
| Gy | Delta angle, Y-Axis | 角度增量，Y轴 |
| Gz | Delta angle, Z-Axis | 角度增量，Z轴 |
| Ax | Delta velocity, X-Axis | 速度增量，X轴 |
| Ay | Delta velocity, Y-Axis | 速度增量，Y轴 |
| Az | Delta velocity, Z-Axis | 速度增量，Z轴 |

---

### SIDS

- **Description:** System ID settings
- **Source:** `\ArduCopter\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Ax | The axis which is being excited | 被激励的轴 |
| Mag | Magnitude of the chirp waveform | 线性调频波形的幅度 |
| FSt | Frequency at the start of chirp | 线性调频开始时的频率 |
| FSp | Frequency at the end of chirp | 线性调频结束时的频率 |
| TFin | Time to reach maximum amplitude of chirp | 达到线性调频最大振幅的时间 |
| TC | Time at constant frequency before chirp starts | 线性调频开始前恒定频率的时间 |
| TR | Time taken to complete chirp waveform | 完成线性调频波形所需的时间 |
| TFout | Time to reach zero amplitude after chirp finishes | 线性调频结束后达到零振幅的时间 |

---

### SIM

- **Description:** SITL simulator state
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Roll | Simulated roll | 仿真横滚 |
| Pitch | Simulated pitch | 仿真俯仰 |
| Yaw | Simulated yaw | 仿真偏航 |
| Alt | Simulated altitude | 仿真高度 |
| Lat | Simulated latitude | 仿真纬度 |
| Lng | Simulated longitude | 仿真经度 |
| Q1 | Attitude quaternion component 1 | 姿态四元数分量1 |
| Q2 | Attitude quaternion component 2 | 姿态四元数分量2 |
| Q3 | Attitude quaternion component 3 | 姿态四元数分量3 |
| Q4 | Attitude quaternion component 4 | 姿态四元数分量4 |

---

### SIM2

- **Description:** Additional simulator state
- **Source:** `\libraries\SITL\SIM_Aircraft.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| PN | North position from home | 相对于家的北向位置 |
| PE | East position from home | 相对于家的东向位置 |
| PD | Down position from home | 相对于家的向下位置 |
| VN | Velocity north | 北向速度 |
| VE | Velocity east | 东向速度 |
| VD | Velocity down | 向下速度 |
| As | Airspeed | 空速 |
| ASpdU | Achieved simulation speedup value | 达到的仿真加速值 |
| UFC | Number of times simulation paused for serial0 output | 仿真因serial0输出而暂停的次数 |

---

### SITL

- **Description:** Simulation data
- **Source:** `\libraries\SITL\SIM_Aircraft.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| VN | Velocity - North component | 速度北向分量 |
| VE | Velocity - East component | 速度东向分量 |
| VD | Velocity - Down component | 速度向下分量 |
| AN | Acceleration - North component | 加速度北向分量 |
| AE | Acceleration - East component | 加速度东向分量 |
| AD | Acceleration - Down component | 加速度向下分量 |
| PN | Position - North component | 位置北向分量 |
| PE | Position - East component | 位置东向分量 |
| PD | Position - Down component | 位置向下分量 |

---

### SL2

- **Description:** More Simulated Glider Dropped Calculations
- **Source:** `\libraries\SITL\SIM_Glider.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| AltFt | altitude in feet | 高度，单位英尺 |
| KEAS | equivalent airspeed in knots | 等效空速，单位节 |
| KTAS | true airspeed in knots | 真空速，单位节 |
| AD | air density | 空气密度 |
| Fl | lift | 升力 |
| Fd | drag | 阻力 |
| LD | lift/drag ratio | 升阻比 |
| Elev | elevator output | 升降舵输出 |
| Ail | aileron output | 副翼输出 |
| Rud | rudder output | 方向舵输出 |
| AoA | Angle of Attack | 迎角 |
| SSA | Side Slip Angle | 侧滑角 |
| q | air pressire | 气压 |
| Az | z-axis body-frame acceleration | Z轴机体加速度 |

---

### SLD

- **Description:** Simulated Glider Dropped Calculations
- **Source:** `\libraries\SITL\SIM_Glider.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| AltFt | altitude in feet | 高度，单位英尺 |
| AltM | altitude in metres | 高度，单位米 |
| EAS | equivalent airspeed | 等效空速 |
| TAS | true airspeed | 真空速 |
| AD | air density | 空气密度 |
| Fl | lift | 升力 |
| Fd | drag | 阻力 |
| LD | lift/drag ratio | 升阻比 |
| Elev | elevator output | 升降舵输出 |
| AoA | angle of attack | 迎角 |
| Fx | X-axis force | X轴力 |
| Fy | Y-axis force | Y轴力 |
| Fz | Z-axis force | Z轴力 |
| q | air pressure | 气压 |

---

### SLUP

- **Description:** Slung payload
- **Source:** `\libraries\SITL\SIM_SlungPayload.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Land | 1 if payload is landed, 0 otherwise | 有效载荷已着陆为1，否则为0 |
| Tens | Tension ratio, 1 if line is taut, 0 if slack | 张力比，线紧绷为1，松弛为0 |
| Len | Line length | 线长度 |
| PN | Payload position as offset from vehicle in North direction | 有效载荷位置相对于飞行器北向偏移 |
| PE | Payload position as offset from vehicle in East direction | 有效载荷位置相对于飞行器东向偏移 |
| PD | Payload position as offset from vehicle in Down direction | 有效载荷位置相对于飞行器下向偏移 |
| VN | Payload velocity in North direction | 有效载荷北向速度 |
| VE | Payload velocity in East direction | 有效载荷东向速度 |
| VD | Payload velocity in Down direction | 有效载荷下向速度 |
| AN | Payload acceleration in North direction | 有效载荷北向加速度 |
| AE | Payload acceleration in East direction | 有效载荷东向加速度 |
| AD | Payload acceleration in Down direction | 有效载荷下向加速度 |
| VFN | Force on vehicle in North direction | 飞行器北向受力 |
| VFE | Force on vehicle in East direction | 飞行器东向受力 |
| VFD | Force on vehicle in Down direction | 飞行器下向受力 |

---

### SLV1

- **Description:** Log data received from JSON simulator 1
- **Source:** `\libraries\SITL\SIM_JSON_Master.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup (us) | 系统启动后的时间 |
| Instance | Slave instance | 从实例 |
| magic | magic JSON protocol key | JSON协议密钥 |
| frame_rate | Slave instance's desired frame rate | 从实例期望的帧率 |
| frame_count | Slave instance's current frame count | 从实例当前帧计数 |
| active | 1 if the servo outputs are being used from this instance | 舵机输出使用此实例时为1 |

---

### SLV2

- **Description:** Log data received from JSON simulator 2
- **Source:** `\libraries\SITL\SIM_JSON_Master.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Instance | Slave instance | 从实例 |
| C1 | channel 1 output | 通道1输出 |
| C2 | channel 2 output | 通道2输出 |
| C3 | channel 3 output | 通道3输出 |
| C4 | channel 4 output | 通道4输出 |
| C5 | channel 5 output | 通道5输出 |
| C6 | channel 6 output | 通道6输出 |
| C7 | channel 7 output | 通道7输出 |
| C8 | channel 8 output | 通道8输出 |
| C9 | channel 9 output | 通道9输出 |
| C10 | channel 10 output | 通道10输出 |
| C11 | channel 11 output | 通道11输出 |
| C12 | channel 12 output | 通道12输出 |
| C13 | channel 13 output | 通道13输出 |
| C14 | channel 14 output | 通道14输出 |

---

### SMGC

- **Description:** Simulated Blimp Mass and COG
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| m | mass | 质量 |
| g | gravity | 重力 |
| cz | centre-of-gravity, z-axis | 重心，Z轴 |

---

### SMOO

- **Description:** Smoothed sensor data fed to EKF to avoid inconsistencies
- **Source:** `\libraries\SITL\SIM_Aircraft.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| AEx | Angular Velocity (around x-axis) | 角速度（绕X轴） |
| AEy | Angular Velocity (around y-axis) | 角速度（绕Y轴） |
| AEz | Angular Velocity (around z-axis) | 角速度（绕Z轴） |
| DPx | Velocity (along x-axis) | 速度（沿X轴） |
| DPy | Velocity (along y-axis) | 速度（沿Y轴） |
| DPz | Velocity (along z-axis) | 速度（沿Z轴） |
| R | Roll | 横滚 |
| P | Pitch | 俯仰 |
| Y | Yaw | 偏航 |
| R2 | DCM Roll | DCM横滚 |
| P2 | DCM Pitch | DCM俯仰 |
| Y2 | DCM Yaw | DCM偏航 |

---

### SMVZ

- **Description:** Simulated Volz servo information
- **Source:** `\libraries\SITL\SIM_Volz.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | Volz servo ID | Volz舵机ID |
| Pos | Current Simulated Position | 当前仿真位置 |
| DesPos | Desired Simulated Position | 期望仿真位置 |
| V | simulated servo voltage | 仿真舵机电压 |
| A | simulated servo current | 仿真舵机电流 |
| PCBT | simulated PCB Temperature | 仿真PCB温度 |
| MotT | simulated motor Temperature | 仿真电机温度 |

---

### SOAR

- **Description:** Logged data from soaring feature
- **Source:** `\libraries\AP_Soaring\AP_Soaring.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | microseconds since system startup | 系统启动后的微秒数 |
| nettorate | Estimate of vertical speed of surrounding airmass | 周围气团的垂直速度估计 |
| x0 | Thermal strength estimate | 热气流强度估计 |
| x1 | Thermal radius estimate | 热气流半径估计 |
| x2 | Thermal position estimate north from home | 热气流位置估计（北向） |
| x3 | Thermal position estimate east from home | 热气流位置估计（东向） |
| north | Aircraft position north from home | 飞行器位置（北向） |
| east | Aircraft position east from home | 飞行器位置（东向） |
| alt | Aircraft altitude | 飞行器高度 |
| dx_w | Wind speed north | 风速北向分量 |
| dy_w | Wind speed east | 风速东向分量 |
| th | Estimate of achievable climbrate in thermal | 热气流中可达到的爬升率估计 |

---

### SORC

- **Description:** Soaring Cruise-phase data
- **Source:** `\libraries\AP_Soaring\AP_Soaring.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| wx | body-frame wind estimate, x-axis | 机体坐标系风估计，X轴 |
| wz | body-frame wind estimate, z-axis | 机体坐标系风估计，Z轴 |
| wexp | estimated thermal vertical speed | 热气流垂直速度估计 |
| CLmin | expected climb-rate lower-limit | 预期爬升率下限 |
| CLmax | expected climb-rate upper-limit | 预期爬升率上限 |
| Vopt | calculated optimal speed to fly | 计算的最优飞行速度 |

---

### SRT1

- **Description:** Simulated Blimp Rotational forces
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| rtx | zero | 零 |
| rty | zero | 零 |
| rtz | zero | 零 |

---

### SRT2

- **Description:** Transformed Simulated Blimp Rotational forces
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| rtx | x-axis wobble rotational force | X轴摆动旋转力 |
| rty | y-axis wobble rotational force | Y轴摆动旋转力 |
| rtz | z-axis wobble rotational force | Z轴摆动旋转力 |

---

### SRT3

- **Description:** Simulated Blimp Torques
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| rtx | torque around x axis | 绕X轴扭矩 |
| rty | torque around y axis | 绕Y轴扭矩 |
| rtz | torque around z axis | 绕Z轴扭矩 |

---

### SRTL

- **Description:** SmartRTL statistics
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Active | true if SmartRTL could be used right now | SmartRTL现在可以使用时为真 |
| NumPts | number of points currently in use | 当前使用的点数 |
| MaxPts | maximum number of points that could be used | 最大可用点数 |
| Action | most recent internal action taken by SRTL library [Enum: AP_SmartRTL::Action] | SRTL库最近采取的内部动作 |
| N | point associated with most recent action (North component) | 与最近动作关联的点的北向分量 |
| E | point associated with most recent action (East component) | 与最近动作关联的点的东向分量 |
| D | point associated with most recent action (Down component) | 与最近动作关联的点的下向分量 |

---

### SSAN

- **Description:** Simulated Blimp Servo Inputs
- **Source:** `\libraries\SITL\SIM_Blimp.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| f0 | fin 0 servo angle input | 鳍0舵机角度输入 |
| f1 | fin 1 servo angle input | 鳍1舵机角度输入 |
| f2 | fin 2 servo angle input | 鳍2舵机角度输入 |
| f3 | fin 3 servo angle input | 鳍3舵机角度输入 |

---

### STAK

- **Description:** Stack information
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | thread ID | 线程ID |
| Pri | thread priority | 线程优先级 |
| Total | total stack | 总栈大小 |
| Free | free stack | 空闲栈大小 |
| Name | thread name | 线程名称 |

---

### STAT

- **Description:** Current status of the aircraft
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| isFlying | True if aircraft is probably flying | 飞行器可能在飞行时为真 |
| isFlyProb | Probability that the aircraft is flying | 飞行器正在飞行的概率 |
| Armed | Arm status of the aircraft | 飞行器解锁状态 |
| Safety | State of the safety switch | 安全开关状态 |
| Crash | True if crash is detected | 检测到碰撞时为真 |
| Still | True when vehicle is not moving in any axis | 飞行器在任意轴上不移动时为真 |
| Stage | Current stage of the flight | 当前飞行阶段 |
| Hit | True if impact is detected | 检测到撞击时为真 |
| Sup | True if throttle is suppressed | 油门被抑制时为真 |

---

### STER

- **Description:** Steering related messages
- **Source:** `\Rover\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| SteerIn | Steering input | 转向输入 |
| SteerOut | Normalized steering output | 标准化转向输出 |
| DesLatAcc | Desired lateral acceleration | 期望侧向加速度 |
| LatAcc | Actual lateral acceleration | 实际侧向加速度 |
| DesTurnRate | Desired turn rate | 期望转弯速率 |
| TurnRate | Actual turn rate | 实际转弯速率 |

---

### SURF

- **Description:** Surface distance measurement
- **Source:** `\libraries\AP_SurfaceDistance\AP_SurfaceDistance.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | Instance | 实例 |
| D | Raw Distance | 原始距离 |
| FD | Filtered Distance | 滤波后距离 |
| TO | Terrain Offset | 地形偏移 |

---

### SWSH

- **Description:** Helicopter swashplate logging
- **Source:** `\libraries\AP_Motors\AP_MotorsHeli_Swash.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | Swashplate instance | 旋翼实例 |
| Col | Blade pitch angle contribution from collective | 周期变距提供的桨叶俯仰角贡献 |
| TCyc | Total blade pitch angle contribution from cyclic | 周期变距提供的总桨叶俯仰角贡献 |
| PCyc | Blade pitch angle contribution from pitch cyclic | 俯仰周期变距提供的桨叶俯仰角贡献 |
| RCyc | Blade pitch angle contribution from roll cyclic | 横滚周期变距提供的桨叶俯仰角贡献 |

---

### TCLR

- **Description:** Temperature Calibration Information
- **Source:** `\libraries\AP_InertialSensor\AP_InertialSensor_tempcal.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | temperature calibration instance number | 温度校准实例编号 |
| SType | sensor type (0==accel, 1==gyro) | 传感器类型（0=加速度计，1=陀螺仪） |
| Temp | current temperature | 当前温度 |
| X | x-axis sample sum | X轴样本和 |
| Y | y-axis sample sum | Y轴样本和 |
| Z | z-axis sample sum | Z轴样本和 |
| NSamp | sample count | 样本计数 |

---

### TEC2

- **Description:** Additional information about the Total Energy Control System
- **Source:** `\libraries\AP_TECS\AP_TECS.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| PEW | Potential energy weighting | 势能权重 |
| KEW | Kinetic energy weighting | 动能权重 |
| EBD | Energy balance demand | 能量平衡需求 |
| EBE | Energy balance estimate | 能量平衡估计 |
| EBDD | Energy balance rate demand | 能量平衡速率需求 |
| EBDE | Energy balance rate estimate | 能量平衡速率估计 |
| EBDDT | Energy balance rate demand + Energy balance rate error*pitch_damping | 能量平衡速率需求+能量平衡速率误差*俯仰阻尼 |
| Imin | Minimum integrator value | 积分器最小值 |
| Imax | Maximum integrator value | 积分器最大值 |
| I | Energy balance error integral | 能量平衡误差积分 |
| KI | Pitch demand kinetic energy integral | 俯仰需求动能积分 |
| tmin | Throttle min | 油门最小值 |
| tmax | Throttle max | 油门最大值 |

---

### TEC3

- **Description:** Additional additional information about the Total Energy Control System
- **Source:** `\libraries\AP_TECS\AP_TECS.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| KED | Kinetic Energy Dot (1st derivative of KE) | 动能导数（动能的一阶导数） |
| PED | Potential Energy Dot (1st derivative of PE) | 势能导数（势能的一阶导数） |
| KEDD | Kinetic Energy Dot Demand | 动能导数需求 |
| PEDD | Potential Energy Dot Demand | 势能导数需求 |
| TEE | Total energy error | 总能量误差 |
| TEDE | Total energy dot error (1st derivative of total energy error) | 总能量导数误差（总能量误差的一阶导数） |
| FFT | feed-forward throttle | 前馈油门 |
| Imin | integrator limit based on throttle values | 基于油门值的积分器限制 |
| Imax | integrator limit based on throttle values | 基于油门值的积分器限制 |
| I | integrator state for throttle | 油门积分器状态 |
| Emin | lower limit for potential energy error | 势能误差下限 |
| Emax | upper limit for potential energy error | 势能误差上限 |

---

### TEC4

- **Description:** Additional additional additional information about the Total Energy Control System
- **Source:** `\libraries\AP_TECS\AP_TECS.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| P | estimate of potential energy | 势能估计 |
| K | estimate of kinetic energy | 动能估计 |
| Pdem | demanded potential energy | 期望势能 |
| Kdem | demanded kinetic energy | 期望动能 |

---

### TECS

- **Description:** Information about the Total Energy Control System
- **Source:** `\libraries\AP_TECS\AP_TECS.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| h | height estimate (UP) currently in use by TECS | TECS当前使用的高度估计（向上） |
| dh | current climb rate ("delta-height") | 当前爬升率（高度变化量） |
| hin | height demand received by TECS | TECS接收的高度需求 |
| hdem | height demand after rate limiting and filtering that TECS is currently trying to achieve | TECS当前试图实现的限速滤波后的高度需求 |
| dhdem | climb rate TECS is currently trying to achieve | TECS当前试图实现的爬升率 |
| spdem | True AirSpeed TECS is currently trying to achieve | TECS当前试图实现的真空速 |
| sp | current estimated True AirSpeed | 当前估计的真空速 |
| dsp | x-axis acceleration estimate ("delta-speed") | X轴加速度估计（速度变化量） |
| th | throttle output | 油门输出 |
| ph | pitch output | 俯仰输出 |
| pmin | pitch lower limit | 俯仰下限 |
| pmax | pitch upper limit | 俯仰上限 |
| dspdem | demanded acceleration output ("delta-speed demand") | 需求加速度输出（速度需求） |
| f | flags | 标志位 |

---

### TEMP

- **Description:** Temperature Sensor Data
- **Source:** `\libraries\AP_TemperatureSensor\AP_TemperatureSensor_Backend.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Instance | temperature sensor instance | 温度传感器实例 |
| Temp | temperature | 温度 |

---

### TERR

- **Description:** Terrain database information
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Status | Terrain database status [Enum: AP_Terrain::TerrainStatus] | 地形数据库状态 |
| Lat | Current vehicle latitude | 当前飞行器纬度 |
| Lng | Current vehicle longitude | 当前飞行器经度 |
| Spacing | terrain Tile spacing | 地形瓦片间距 |
| TerrH | current Terrain height | 当前地形高度 |
| CHeight | Vehicle height above terrain | 飞行器离地高度 |
| Pending | Number of tile requests outstanding | 待处理的瓦片请求数量 |
| Loaded | Number of tiles in memory | 内存中加载的瓦片数量 |
| ROfs | terrain reference offset for arming altitude |

---

### TETH

- **Description:** Tether state
- **Source:** `\libraries\SITL\SIM_Tether.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Len | Tether length | 缆绳长度 |
| VFN | Force on vehicle in North direction | 飞行器北向受力 |
| VFE | Force on vehicle in East direction | 飞行器东向受力 |
| VFD | Force on vehicle in Down direction | 飞行器下向受力 |

---

### THR

- **Description:** Throttle related messages
- **Source:** `\Rover\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| ThrIn | Throttle Input | 油门输入 |
| ThrOut | Throttle Output | 油门输出 |
| DesSpeed | Desired speed | 期望速度 |
| Speed | Actual speed | 实际速度 |
| AccX | Acceleration | 加速度 |

---

### THRO

- **Description:** Throw Mode messages
- **Source:** `\ArduCopter\mode_throw.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Stage | Current stage of the Throw Mode | 抛掷模式的当前阶段 |
| Vel | Magnitude of the velocity vector | 速度矢量大小 |
| VelZ | Vertical Velocity | 垂直速度 |
| Acc | Magnitude of the vector of the current acceleration | 当前加速度矢量大小 |
| AccEfZ | Vertical earth frame accelerometer value | 垂直地球坐标系加速度计值 |
| Throw | True if a throw has been detected since entering this mode | 自进入此模式以来检测到抛掷时为真 |
| AttOk | True if the vehicle is upright | 飞行器直立时为真 |
| HgtOk | True if the vehicle is within 0.5 m of the demanded height | 飞行器在需求高度0.5米范围内时为真 |
| PosOk | True if the vehicle is within 0.5 m of the demanded horizontal position | 飞行器在需求水平位置0.5米范围内时为真 |

---

### THST

- **Description:** Maximum thrust limitation based on battery voltage in Toy Mode
- **Source:** `\ArduCopter\toy_mode.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Vol | Filtered battery voltage | 滤波后的电池电压 |
| Mul | Thrust multiplier between 0 and 1 to limit the output thrust based on battery voltage | 基于电池电压限制输出推力的推力倍数（0到1之间） |
| M1 | Motor 1 pwm output | 电机1 PWM输出 |
| M2 | Motor 2 pwm output | 电机2 PWM输出 |
| M3 | Motor 3 pwm output | 电机3 PWM输出 |
| M4 | Motor 4 pwm output | 电机4 PWM输出 |

---

### TILT

- **Description:** Tiltrotor tilt values
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tilt | Current tilt angle, 0 deg vertical, 90 deg horizontal | 当前倾斜角度，0度垂直，90度水平 |
| FL | Front left tilt angle, 0 deg vertical, 90 deg horizontal | 左前倾斜角度，0度垂直，90度水平 |
| FR | Front right tilt angle, 0 deg vertical, 90 deg horizontal | 右前倾斜角度，0度垂直，90度水平 |

---

### TRIG

- **Description:** Camera shutter information
- **Source:** `\libraries\AP_Camera\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | Instance number | 实例编号 |
| Img | Image number | 图像编号 |
| GPSTime | milliseconds since start of GPS week | GPS周开始的毫秒数 |
| GPSWeek | weeks since 5 Jan 1980 | 1980年1月5日以来的周数 |
| Lat | current latitude | 当前纬度 |
| Lng | current longitude | 当前经度 |
| Alt | current altitude | 当前高度 |
| RelAlt | current altitude relative to home | 相对于家的当前高度 |
| GPSAlt | altitude as reported by GPS | GPS报告的高度 |
| R | current vehicle roll | 当前飞行器横滚 |
| P | current vehicle pitch | 当前飞行器俯仰 |
| Y | current vehicle yaw | 当前飞行器偏航 |

---

### TRMP

- **Description:** Torqeedo Motor Param
- **Source:** `\libraries\AP_Torqeedo\AP_Torqeedo_TQBus.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | instance | 实例 |
| RPM | Motor RPM | 电机转速 |
| Pow | Motor power | 电机功率 |
| Volt | Motor voltage | 电机电压 |
| Cur | Motor current | 电机电流 |
| ETemp | ESC Temp | ESC温度 |
| MTemp | Motor Temp | 电机温度 |

---

### TRMS

- **Description:** Torqeedo Motor Status
- **Source:** `\libraries\AP_Torqeedo\AP_Torqeedo_TQBus.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | instance | 实例 |
| State | Motor status flags | 电机状态标志 |
| Err | Motor error flags | 电机错误标志 |

---

### TRQD

- **Description:** Torqeedo Status
- **Source:** `\libraries\AP_Torqeedo\AP_Torqeedo_TQBus.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | instance | 实例 |
| Health | Health | 健康状态 |
| DesMotSpeed | Desired Motor Speed (-1000 to 1000) | 期望电机速度 |
| MotSpeed | Motor Speed (-1000 to 1000) | 电机速度 |
| SuccCnt | Success Count | 成功计数 |
| ErrCnt | Error Count | 错误计数 |

---

### TRSE

- **Description:** Torqeedo System Setup
- **Source:** `\libraries\AP_Torqeedo\AP_Torqeedo_TQBus.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | instance | 实例 |
| Flag | Flags | 标志 |
| MotType | Motor type | 电机类型 |
| MotVer | Motor software version | 电机软件版本 |
| BattCap | Battery capacity | 电池容量 |
| BattPct | Battery charge percentage | 电池充电百分比 |
| BattType | Battery type | 电池类型 |
| SwVer | Master software version | 主软件版本 |

---

### TRST

- **Description:** Torqeedo System State
- **Source:** `\libraries\AP_Torqeedo\AP_Torqeedo_TQBus.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | instance | 实例 |
| F | Flags bitmask | 标志位掩码 |
| Err | Master error code | 主错误代码 |
| MVolt | Motor voltage | 电机电压 |
| MCur | Motor current | 电机电流 |
| Pow | Motor power | 电机功率 |
| RPM | Motor RPM | 电机转速 |
| MTemp | Motor Temp (higher of pcb or stator) | 电机温度（PCB或定子中较高的） |
| BPct | Battery charge percentage | 电池充电百分比 |
| BVolt | Battery voltage | 电池电压 |
| BCur | Battery current | 电池电流 |

---

### TSIT

- **Description:** tailsitter speed scailing values
- **Source:** `\ArduPlane\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Ts | throttle scaling used for tilt motors | 用于倾斜电机的油门比例 |
| Ss | speed scailing used for control surfaces method from Q_TAILSIT_GSCMSK | 来自Q_TAILSIT_GSCMSK的控制面方法使用的速度比例 |
| Tmin | minimum output throttle calculated from disk thoery gain scale with Q_TAILSIT_MIN_VO | 根据磁盘理论增益比例和Q_TAILSIT_MIN_VO计算的最小输出油门 |

---

### TSYN

- **Description:** Time synchronisation response information
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| SysID | system ID this data is for | 此数据对应的系统ID |
| RTT | round trip time for this system | 此系统的往返时间 |

---

### UART

- **Description:** UART stats
- **Source:** `\libraries\AP_HAL\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | instance | 实例 |
| Tx | transmitted data rate bytes per second | 发送数据速率，字节/秒 |
| Rx | received data rate bytes per second, this is all incoming data, it may not all be processed by the driver using this port. | 接收数据速率，字节/秒，这是所有传入数据，可能并非所有都被使用此端口的驱动程序处理 |
| RxDp | Data rate of dropped received bytes, ideally should be 0. This is the difference between the received data rate and the processed data rate. | 丢弃接收字节的数据速率，理想情况下应为0，这是接收数据速率与处理数据速率之间的差异 |

---

### UBX1

- **Description:** uBlox-specific GPS information (part 1)
- **Source:** `\libraries\AP_GPS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Instance | GPS instance number | GPS实例编号 |
| noisePerMS | noise level as measured by GPS | GPS测量的噪声水平 |
| jamInd | jamming indicator; higher is more likely jammed | 干扰指示器，值越高越可能被干扰 |
| aPower | antenna power indicator; 2 is don't know | 天线功率指示器，2表示未知 |
| agcCnt | automatic gain control monitor | 自动增益控制监视器 |
| config | bitmask for messages which haven't been seen | 未见消息的位掩码 |

---

### UBX2

- **Description:** uBlox-specific GPS information (part 2)
- **Source:** `\libraries\AP_GPS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Instance | GPS instance number | GPS实例编号 |
| ofsI | imbalance of I part of complex signal | 复信号I部分的不平衡度 |
| magI | magnitude of I part of complex signal | 复信号I部分的幅度 |
| ofsQ | imbalance of Q part of complex signal | 复信号Q部分的不平衡度 |
| magQ | magnitude of Q part of complex signal | 复信号Q部分的幅度 |

---

### UBXT

- **Description:** uBlox specific UBX-TIM-TM2 logging, see uBlox interface description
- **Source:** `\libraries\AP_GPS\AP_GPS_UBLOX.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| I | GPS instance number | GPS实例编号 |
| ch | Channel (i.e. EXTINT) upon which the pulse was measured | 测量脉冲的通道（即EXTINT） |
| flags | Bitmask | 位掩码 |
| count | Rising edge counter | 上升沿计数器 |
| wnR | Week number of last rising edge | 最后上升沿的周数 |
| MsR | Tow of rising edge | 上升沿的Tow |
| SubMsR | Millisecond fraction of tow of rising edge in nanoseconds | 上升沿Tow的毫秒分数，单位纳秒 |
| wnF | Week number of last falling edge | 最后下降沿的周数 |
| MsF | Tow of falling edge | 下降沿的Tow |
| SubMsF | Millisecond fraction of tow of falling edge in nanoseconds | 下降沿Tow的毫秒分数，单位纳秒 |
| accEst | Accuracy estimate | 精度估计 |

---

### UNIT

- **Description:** Message mapping from single character to SI unit
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Id | character referenced by FMTU | FMTU引用的字符 |
| Label | Unit - SI where available | 单位（尽可能使用SI单位） |

---

### VAR

- **Description:** Variometer data
- **Source:** `\libraries\AP_Soaring\Variometer.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| aspd_raw | always zero | 始终为零 |
| aspd_filt | filtered and constrained airspeed | 滤波和约束后的空速 |
| alt | AHRS altitude | AHRS高度 |
| roll | AHRS roll | AHRS横滚 |
| raw | estimated air vertical speed | 估计的空速垂直分量 |
| filt | low-pass filtered air vertical speed | 低通滤波后的空速垂直分量 |
| cl | raw climb rate | 原始爬升率 |
| fc | filtered climb rate | 滤波后的爬升率 |
| exs | expected sink rate relative to air in thermalling turn | 热气流转弯中相对于空气的预期下沉率 |
| dsp | average acceleration along X axis | X轴平均加速度 |
| dspb | detected bias in average acceleration along X axis | X轴平均加速度中检测到的偏置 |

---

### VBAR

- **Description:** Information received from tracked vehicle; barometer data
- **Source:** `\AntennaTracker\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Press | vehicle barometric pressure | 飞行器气压 |
| AltDiff | altitude difference based on difference on barometric pressure | 基于气压差的高度差 |

---

### VER

- **Description:** Ardupilot version
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| BT | Board type [Enum: HAL_BOARD] | 板卡类型 |
| BST | Board subtype [Enum: HAL_BOARD_SUBTYPE] | 板卡子类型 |
| Maj | Major version number | 主版本号 |
| Min | Minor version number | 次版本号 |
| Pat | Patch number | 补丁号 |
| FWT | Firmware type | 固件类型 |
| GH | Github commit | Github提交 |
| FWS | Firmware version string | 固件版本字符串 |
| APJ | Board ID | 板卡ID |
| BU | Build vehicle type [Enum: APM_BUILD] | 构建飞行器类型 |
| FV | Filter version | 滤波器版本 |
| IMI | IOMCU MCU ID | IOMCU微控制器ID |
| ICI | IOMCU CPU ID | IOMCU处理器ID |

---

### VIBE

- **Description:** Processed (acceleration) vibration information
- **Source:** `\libraries\AP_InertialSensor\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| IMU | Vibration instance number | 振动实例编号 |
| VibeX | Primary accelerometer filtered vibration, x-axis | 主加速度计滤波振动，X轴 |
| VibeY | Primary accelerometer filtered vibration, y-axis | 主加速度计滤波振动，Y轴 |
| VibeZ | Primary accelerometer filtered vibration, z-axis | 主加速度计滤波振动，Z轴 |
| Clip | Number of clipping events on 1st accelerometer | 第一个加速度计的削波事件数量 |

---

### VISO

- **Description:** Visual Odometry
- **Source:** `\libraries\AP_VisualOdom\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | System time | 系统时间 |
| dt | Time period this data covers | 此数据覆盖的时间段 |
| AngDX | Angular change for body-frame roll axis | 机体坐标系横滚轴的角度变化 |
| AngDY | Angular change for body-frame pitch axis | 机体坐标系俯仰轴的角度变化 |
| AngDZ | Angular change for body-frame z axis | 机体坐标系Z轴的角度变化 |
| PosDX | Position change for body-frame X axis (Forward-Back) | 机体坐标系X轴的位置变化（前后） |
| PosDY | Position change for body-frame Y axis (Right-Left) | 机体坐标系Y轴的位置变化（左右） |
| PosDZ | Position change for body-frame Z axis (Down-Up) | 机体坐标系Z轴的位置变化（上下） |
| conf | Confidence | 置信度 |

---

### VISP

- **Description:** Vision Position
- **Source:** `\libraries\AP_VisualOdom\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | System time | 系统时间 |
| RTimeUS | Remote system time | 远程系统时间 |
| CTimeMS | Corrected system time | 校正后的系统时间 |
| PX | Position X-axis (North-South) | 位置X轴（北-南） |
| PY | Position Y-axis (East-West) | 位置Y轴（东-西） |
| PZ | Position Z-axis (Down-Up) | 位置Z轴（下-上） |
| R | Roll lean angle | 横滚倾斜角 |
| P | Pitch lean angle | 俯仰倾斜角 |
| Y | Yaw angle | 偏航角 |
| PErr | Position estimate error | 位置估计误差 |
| AErr | Attitude estimate error | 姿态估计误差 |
| Rst | Position reset counter | 位置重置计数器 |
| Ign | Ignored | 忽略 |
| Q | Quality | 质量 |

---

### VISV

- **Description:** Vision Velocity
- **Source:** `\libraries\AP_VisualOdom\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | System time | 系统时间 |
| RTimeUS | Remote system time | 远程系统时间 |
| CTimeMS | Corrected system time | 校正后的系统时间 |
| VX | Velocity X-axis (North-South) | 速度X轴（北-南） |
| VY | Velocity Y-axis (East-West) | 速度Y轴（东-西） |
| VZ | Velocity Z-axis (Down-Up) | 速度Z轴（下-上） |
| VErr | Velocity estimate error | 速度估计误差 |
| Rst | Velocity reset counter | 速度重置计数器 |
| Ign | Ignored | 忽略 |
| Q | Quality | 质量 |

---

### VNAT

- **Description:** VectorNav Attitude data
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_VectorNav.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Q1 | Attitude quaternion 1 | 姿态四元数1 |
| Q2 | Attitude quaternion 2 | 姿态四元数2 |
| Q3 | Attitude quaternion 3 | 姿态四元数3 |
| Q4 | Attitude quaternion 4 | 姿态四元数4 |
| Yaw | Yaw | 偏航 |
| Pitch | Pitch | 俯仰 |
| Roll | Roll | 横滚 |
| YU | Yaw unceratainty | 偏航不确定度 |
| PU | Pitch uncertainty | 俯仰不确定度 |
| RU | Roll uncertainty | 横滚不确定度 |

---

### VNIM

- **Description:** VectorNav IMU data
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_VectorNav.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Temp | Temprature | 温度 |
| Pres | Pressure | 气压 |
| MX | Magnetic feild X-axis | 磁场X轴 |
| MY | Magnetic feild Y-axis | 磁场Y轴 |
| MZ | Magnetic feild Z-axis | 磁场Z轴 |
| AX | Acceleration X-axis | 加速度X轴 |
| AY | Acceleration Y-axis | 加速度Y轴 |
| AZ | Acceleration Z-axis | 加速度Z轴 |
| GX | Rotation rate X-axis | 旋转速率X轴 |
| GY | Rotation rate Y-axis | 旋转速率Y轴 |
| GZ | Rotation rate Z-axis | 旋转速率Z轴 |

---

### VNKF

- **Description:** VectorNav INS Kalman Filter data
- **Source:** `\libraries\AP_ExternalAHRS\AP_ExternalAHRS_VectorNav.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| InsStatus | VectorNav INS health status | VectorNav INS健康状态 |
| Lat | Latitude | 纬度 |
| Lon | Longitude | 经度 |
| Alt | Altitude | 高度 |
| VelN | Velocity Northing | 北向速度 |
| VelE | Velocity Easting | 东向速度 |
| VelD | Velocity Downing | 下向速度 |
| PosU | Filter estimated position uncertainty | 滤波器估计的位置不确定度 |
| VelU | Filter estimated Velocity uncertainty | 滤波器估计的速度不确定度 |

---

### VPOS

- **Description:** Information received from tracked vehicle; barometer position data
- **Source:** `\AntennaTracker\Log.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Lat | tracked vehicle latitude | 被追踪飞行器纬度 |
| Lng | tracked vehicle longitude | 被追踪飞行器经度 |
| Alt | tracked vehicle altitude | 被追踪飞行器高度 |
| VelX | tracked vehicle velocity, latitude component | 被追踪飞行器速度，纬度分量 |
| VelY | tracked vehicle velocity, longitude component | 被追踪飞行器速度，经度分量 |
| VelZ | tracked vehicle velocity, vertical component, down | 被追踪飞行器速度，垂直分量，向下 |

---

### VSTB

- **Description:** Log message for video stabilisation software such as Gyroflow
- **Source:** `\libraries\AP_AHRS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| GyrX | measured rotation rate about X axis | X轴测量旋转速率 |
| GyrY | measured rotation rate about Y axis | Y轴测量旋转速率 |
| GyrZ | measured rotation rate about Z axis | Z轴测量旋转速率 |
| AccX | acceleration along X axis | X轴加速度 |
| AccY | acceleration along Y axis | Y轴加速度 |
| AccZ | acceleration along Z axis | Z轴加速度 |
| Q1 | Estimated attitude quaternion component 1 | 估计姿态四元数分量1 |
| Q2 | Estimated attitude quaternion component 2 | 估计姿态四元数分量2 |
| Q3 | Estimated attitude quaternion component 3 | 估计姿态四元数分量3 |
| Q4 | Estimated attitude quaternion component 4 | 估计姿态四元数分量4 |

---

### WDOG

- **Description:** Watchdog diagnostics
- **Source:** `\libraries\AP_HAL_ChibiOS\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Tsk | current task number | 当前任务编号 |
| IE | internal error mast | 内部错误标记 |
| IEC | internal error count | 内部错误计数 |
| IEL | line internal error was raised on | 发生内部错误的行 |
| MvMsg | mavlink message being acted on | 正在处理的MAVLink消息 |
| MvCmd | mavlink command being acted on | 正在处理的MAVLink命令 |
| SmLn | line semaphore was taken on | 获取信号量的行 |
| FL | fault_line | 故障行 |
| FT | fault_type | 故障类型 |
| FA | fault address | 故障地址 |
| FP | fault thread priority | 故障线程优先级 |
| ICSR | ICS regiuster | ICS寄存器 |
| LR | long return address | 长返回地址 |
| TN | Thread name | 线程名称 |

---

### WENC

- **Description:** Wheel encoder measurements
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Dist0 | First wheel distance travelled | 第一个轮子行驶的距离 |
| Qual0 | Quality measurement of Dist0 | Dist0的质量测量 |
| Dist1 | Second wheel distance travelled | 第二个轮子行驶的距离 |
| Qual1 | Quality measurement of Dist1 | Dist1的质量测量 |

---

### WINC

- **Description:** Winch
- **Source:** `\libraries\AP_Logger\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| Heal | Healthy | 健康状态 |
| ThEnd | Reached end of thread | 到达线末端 |
| Mov | Motor is moving | 电机正在移动 |
| Clut | Clutch is engaged (motor can move freely) | 离合器已接合（电机可自由移动） |
| Mode | 0 is Relaxed, 1 is Position Control, 2 is Rate Control | 0为放松，1为位置控制，2为速率控制 |
| DLen | Desired Length | 期望长度 |
| Len | Estimated Length | 估计长度 |
| DRate | Desired Rate | 期望速率 |
| Tens | Tension on line | 线张力 |
| Vcc | Voltage to Motor | 电机电压 |
| Temp | Motor temperature | 电机温度 |

---

### WIND

- **Description:** Windvane readings
- **Source:** `\libraries\AP_WindVane\AP_WindVane.cpp`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| DrRaw | raw apparent wind direction direct from sensor, in body-frame | 来自传感器的原始表观风向（机体坐标系） |
| DrApp | Apparent wind direction, in body-frame | 表观风向（机体坐标系） |
| DrTru | True wind direction | 真实风向 |
| SpdRaw | raw wind speed direct from sensor | 来自传感器的原始风速 |
| SpdApp | Apparent wind Speed | 表观风速 |
| SpdTru | True wind speed | 真实风速 |

---

### XKF0

- **Description:** EKF3 beacon sensor diagnostics
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF3 core this data is for | EKF3核心编号 |
| ID | Beacon sensor ID | 信标传感器ID |
| rng | Beacon range | 信标距离 |
| innov | Beacon range innovation | 信标距离新息 |
| SIV | sqrt of beacon range innovation variance | 信标距离新息方差的平方根 |
| TR | Beacon range innovation consistency test ratio | 信标距离新息一致性检验比 |
| BPN | Beacon north position | 信标北向位置 |
| BPE | Beacon east position | 信标东向位置 |
| BPD | Beacon down position | 信标下向位置 |
| OFH | High estimate of vertical position offset of beacons rel to EKF origin | 信标相对于EKF原点垂直位置偏移的高估值 |
| OFL | Low estimate of vertical position offset of beacons rel to EKF origin | 信标相对于EKF原点垂直位置偏移的低估值 |
| OFN | North position of receiver rel to EKF origin | 接收器相对于EKF原点的北向位置 |
| OFE | East position of receiver rel to EKF origin | 接收器相对于EKF原点的东向位置 |
| OFD | Down position of receiver rel to EKF origin | 接收器相对于EKF原点的下向位置 |

---

### XKF1

- **Description:** EKF3 estimator outputs
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF3 core this data is for | EKF3核心编号 |
| Roll | Estimated roll | 估计横滚角 |
| Pitch | Estimated pitch | 估计俯仰角 |
| Yaw | Estimated yaw | 估计偏航角 |
| VN | Estimated velocity (North component) | 估计速度（北分量） |
| VE | Estimated velocity (East component) | 估计速度（东分量） |
| VD | Estimated velocity (Down component) | 估计速度（下分量） |
| dPD | Filtered derivative of vertical position (down) | 垂直位置（向下）的滤波导数 |
| PN | Estimated distance from origin (North component) | 距离原点估计（北分量） |
| PE | Estimated distance from origin (East component) | 距离原点估计（东分量） |
| PD | Estimated distance from origin (Down component) | 距离原点估计（下分量） |
| GX | Estimated gyro bias, X axis | 估计陀螺仪偏置，X轴 |
| GY | Estimated gyro bias, Y axis | 估计陀螺仪偏置，Y轴 |
| GZ | Estimated gyro bias, Z axis | 估计陀螺仪偏置，Z轴 |
| OH | Height of origin above WGS-84 | 原点高于WGS-84的高度 |

---

### XKF2

- **Description:** EKF3 estimator secondary outputs
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF3 core this data is for | EKF3核心编号 |
| AX | Estimated accelerometer X bias | 估计加速度计X轴偏置 |
| AY | Estimated accelerometer Y bias | 估计加速度计Y轴偏置 |
| AZ | Estimated accelerometer Z bias | 估计加速度计Z轴偏置 |
| VWN | Estimated wind velocity (moving-to-North component) | 估计风速（北分量） |
| VWE | Estimated wind velocity (moving-to-East component) | 估计风速（东分量） |
| MN | Magnetic field strength (North component) | 磁场强度（北分量） |
| ME | Magnetic field strength (East component) | 磁场强度（东分量） |
| MD | Magnetic field strength (Down component) | 磁场强度（下分量） |
| MX | Magnetic field strength (body X-axis) | 磁场强度（机体X轴） |
| MY | Magnetic field strength (body Y-axis) | 磁场强度（机体Y轴） |
| MZ | Magnetic field strength (body Z-axis) | 磁场强度（机体Z轴） |
| IDX | Innovation in vehicle drag acceleration (X-axis component) | 车辆阻力加速度新息（X轴分量） |
| IDY | Innovation in vehicle drag acceleration (Y-axis component) | 车辆阻力加速度新息（Y轴分量） |
| IS | Innovation in vehicle sideslip | 车辆侧滑新息 |

---

### XKF3

- **Description:** EKF3 innovations
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间（微秒） |
| C | EKF3 core this data is for | EKF3核心编号 |
| IVN | Innovation in velocity (North component) | 速度新息（北分量） |
| IVE | Innovation in velocity (East component) | 速度新息（东分量） |
| IVD | Innovation in velocity (Down component) | 速度新息（下分量） |
| IPN | Innovation in position (North component) | 位置新息（北分量） |
| IPE | Innovation in position (East component) | 位置新息（东分量） |
| IPD | Innovation in position (Down component) | 位置新息（下分量） |
| IMX | Innovation in magnetic field strength (X-axis component) | 磁场强度新息（X轴分量） |
| IMY | Innovation in magnetic field strength (Y-axis component) | 磁场强度新息（Y轴分量） |
| IMZ | Innovation in magnetic field strength (Z-axis component) | 磁场强度新息（Z轴分量） |
| IYAW | Innovation in vehicle yaw | 偏航角新息 |
| IVT | Innovation in true-airspeed | 真空速新息 |
| RErr | Accumulated relative error of this core with respect to active primary core | 该核心相对于活动主核心的累积相对误差 |
| ErSc | A consolidated error score where higher numbers are less healthy | 综合错误评分，数值越高健康度越低 |

---

### XKF4

- **Description:** EKF3 variances.  SV, SP, SH and SM are probably best described as 'Squared Innovation Test Ratios' where values <1 tells us the measurement was accepted and >1 tells us it was rejected. They represent the square of the (innovation / maximum allowed innovation) where the innovation is the difference between predicted and measured value and the maximum allowed innovation is determined from the uncertainty of the measurement, uncertainty of the prediction and scaled using the number of standard deviations set by the innovation gate parameter for that measurement, eg EK3_MAG_I_GATE, EK3_HGT_I_GATE, etc
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间（微秒） |
| C | EKF3 core this data is for | EKF3核心编号 |
| SV | Square root of the velocity variance | 速度方差平方根 |
| SP | Square root of the position variance | 位置方差平方根 |
| SH | Square root of the height variance | 高度方差平方根 |
| SM | Magnetic field variance | 磁场方差 |
| SVT | Square root of the total airspeed variance | 总空速方差平方根 |
| errRP | Filtered error in roll/pitch estimate | 横滚/俯仰估计误差 |
| OFN | Most recent position reset (North component) | 最近位置重置（北分量） |
| OFE | Most recent position reset (East component) | 最近位置重置（东分量） |
| FS | Filter fault status | 滤波器故障状态 |
| TS | Filter timeout status bitmask (0:position measurement, 1:velocity measurement, 2:height measurement, 3:magnetometer measurement, 4:airspeed measurement, 5:drag measurement) | 滤波器超时状态位掩码（0:位置测量，1:速度测量，2:高度测量，3:磁力计测量，4:空速测量，5:阻力测量） |
| SS | Filter solution status [Bitmask: NavFilterStatusBit] | 滤波器解算状态 [位掩码: NavFilterStatusBit] |
| GPS | Filter GPS status | 滤波器GPS状态 |
| PI | Primary core index | 主核心索引 |

---

### XKF5

- **Description:** EKF3 Sensor innovations (primary core) and general dumping ground
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间（微秒） |
| C | EKF3 core this data is for | EKF3核心编号 |
| NI | Normalised flow variance | 归一化光流方差 |
| FIX | Optical flow LOS rate vector innovations from the main nav filter (X-axis) | 光流LOS角速率新息（X轴，来自主导航滤波器） |
| FIY | Optical flow LOS rate vector innovations from the main nav filter (Y-axis) | 光流LOS角速率新息（Y轴，来自主导航滤波器） |
| AFI | Optical flow LOS rate innovation from terrain offset estimator | 地形偏移估计器的光流LOS角速率新息 |
| HAGL | Height above ground level | 离地高度 |
| offset | Estimated vertical position of the terrain relative to the nav filter zero datum | 地形相对于导航滤波器零点的估计垂直位置 |
| RI | Range finder innovations | 测距仪新息 |
| rng | Measured range | 测量距离 |
| Herr | Filter ground offset state error | 滤波器地面偏移状态误差 |
| eAng | Magnitude of angular error | 角度误差幅度 |
| eVel | Magnitude of velocity error | 速度误差幅度 |
| ePos | Magnitude of position error | 位置误差幅度 |

---

### XKFD

- **Description:** EKF3 Body Frame Odometry errors
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间（微秒） |
| C | EKF3 core this data is for | EKF3核心编号 |
| IX | Innovation in velocity (X-axis) | 速度新息（X轴） |
| IY | Innovation in velocity (Y-axis) | 速度新息（Y轴） |
| IZ | Innovation in velocity (Z-axis) | 速度新息（Z轴） |
| IVX | Variance in velocity (X-axis) | 速度方差（X轴） |
| IVY | Variance in velocity (Y-axis) | 速度方差（Y轴） |
| IVZ | Variance in velocity (Z-axis) | 速度方差（Z轴） |

---

### XKFM

- **Description:** EKF3 diagnostic data for on-ground-and-not-moving check
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF core this message instance applies to | 此消息实例适用的EKF核心 |
| OGNM | True of on ground and not moving | 在地上且不移动时为真 |
| GLR | Gyroscope length ratio | 陀螺仪长度比 |
| ALR | Accelerometer length ratio | 加速度计长度比 |
| GDR | Gyroscope rate of change ratio | 陀螺仪变化率比 |
| ADR | Accelerometer rate of change ratio | 加速度计变化率比 |

---

### XKFS

- **Description:** EKF3 sensor selection
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF3 core this data is for | EKF3核心编号 |
| MI | compass selection index | 罗盘选择索引 |
| BI | barometer selection index | 气压计选择索引 |
| GI | GPS selection index | GPS选择索引 |
| AI | airspeed selection index | 空速选择索引 |
| SS | Source Set (primary=0/secondary=1/tertiary=2) | 源集合（主=0/从=1/第三=2） |
| GPS_GTA | GPS good to align | GPS适合对齐 |
| GPS_CHK_WAIT | Waiting for GPS checks to pass | 等待GPS检查通过 |
| MAG_FUSION | Magnetometer fusion (0=not fusing/1=fuse yaw/2=fuse mag) | 磁力计融合（0=未融合/1=融合偏航/2=融合磁） |

---

### XKQ

- **Description:** EKF3 quaternion defining the rotation from NED to XYZ (autopilot) axes
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF3 core this data is for | EKF3核心编号 |
| Q1 | Quaternion a term | 四元数a项 |
| Q2 | Quaternion b term | 四元数b项 |
| Q3 | Quaternion c term | 四元数c项 |
| Q4 | Quaternion d term | 四元数d项 |

---

### XKT

- **Description:** EKF3 timing information
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF core this message instance applies to | 此消息实例适用的EKF核心 |
| Cnt | count of samples used to create this message | 用于创建此消息的样本计数 |
| IMUMin | smallest IMU sample interval | 最小IMU采样间隔 |
| IMUMax | largest IMU sample interval | 最大IMU采样间隔 |
| EKFMin | low-passed achieved average time step rate for the EKF (minimum) | EKF低通平均时间步长率（最小值） |
| EKFMax | low-passed achieved average time step rate for the EKF (maximum) | EKF低通平均时间步长率（最大值） |
| AngMin | accumulated measurement time interval for the delta angle (minimum) | 角度增量累积测量时间间隔（最小值） |
| AngMax | accumulated measurement time interval for the delta angle (maximum) | 角度增量累积测量时间间隔（最大值） |
| VMin | accumulated measurement time interval for the delta velocity (minimum) | 速度增量累积测量时间间隔（最小值） |
| VMax | accumulated measurement time interval for the delta velocity (maximum) | 速度增量累积测量时间间隔（最大值） |

---

### XKTV

- **Description:** EKF3 Yaw Estimator States
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF3 core this data is for | EKF3核心编号 |
| TVS | Tilt Error Variance from symbolic equations (rad^2) | 符号方程的倾斜误差方差 |
| TVD | Tilt Error Variance from difference method (rad^2) | 差分法的倾斜误差方差 |

---

### XKV1

- **Description:** EKF3 State variances (primary core)
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF3 core this data is for | EKF3核心编号 |
| V00 | Variance for state 0 (attitude quaternion) | 状态0的方差（姿态四元数） |
| V01 | Variance for state 1 (attitude quaternion) | 状态1的方差（姿态四元数） |
| V02 | Variance for state 2 (attitude quaternion) | 状态2的方差（姿态四元数） |
| V03 | Variance for state 3 (attitude quaternion) | 状态3的方差（姿态四元数） |
| V04 | Variance for state 4 (velocity-north) | 状态4的方差（北向速度） |
| V05 | Variance for state 5 (velocity-east) | 状态5的方差（东向速度） |
| V06 | Variance for state 6 (velocity-down) | 状态6的方差（下向速度） |
| V07 | Variance for state 7 (position-north) | 状态7的方差（北向位置） |
| V08 | Variance for state 8 (position-east) | 状态8的方差（东向位置） |
| V09 | Variance for state 9 (position-down) | 状态9的方差（下向位置） |
| V10 | Variance for state 10 (delta-angle-bias-x) | 状态10的方差（角度增量偏置X） |
| V11 | Variance for state 11 (delta-angle-bias-y) | 状态11的方差（角度增量偏置Y） |

---

### XKV2

- **Description:** more EKF3 State Variances (primary core)
- **Source:** `\libraries\AP_NavEKF3\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF3 core this data is for | EKF3核心编号 |
| V12 | Variance for state 12 (delta-angle-bias-z) | 状态12的方差（角度增量偏置Z） |
| V13 | Variance for state 13 (delta-velocity-bias-x) | 状态13的方差（速度增量偏置X） |
| V14 | Variance for state 14 (delta-velocity-bias-y) | 状态14的方差（速度增量偏置Y） |
| V15 | Variance for state 15 (delta-velocity-bias-z) | 状态15的方差（速度增量偏置Z） |
| V16 | Variance for state 16 (Earth-frame mag-field-bias-x) | 状态16的方差（地坐标系磁场偏置X） |
| V17 | Variance for state 17 (Earth-frame mag-field-bias-y) | 状态17的方差（地坐标系磁场偏置Y） |
| V18 | Variance for state 18 (Earth-frame mag-field-bias-z) | 状态18的方差（地坐标系磁场偏置Z） |
| V19 | Variance for state 19 (body-frame mag-field-bias-x) | 状态19的方差（机体坐标系磁场偏置X） |
| V20 | Variance for state 20 (body-frame mag-field-bias-y) | 状态20的方差（机体坐标系磁场偏置Y） |
| V21 | Variance for state 21 (body-frame mag-field-bias-z) | 状态21的方差（机体坐标系磁场偏置Z） |
| V22 | Variance for state 22 (wind-north) | 状态22的方差（北向风） |
| V23 | Variance for state 23 (wind-east) | 状态23的方差（东向风） |

---

### XKY0

- **Description:** EKF Yaw Estimator States
- **Source:** `\libraries\AP_NavEKF\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF core this data is for | EKF核心编号 |
| YC | GSF yaw estimate (deg) | GSF偏航估计（度） |
| YCS | GSF yaw estimate 1-Sigma uncertainty (deg) | GSF偏航估计1σ不确定度（度） |
| Y0 | Yaw estimate from individual EKF filter 0 (deg) | 来自单个EKF滤波器0的偏航估计（度） |
| Y1 | Yaw estimate from individual EKF filter 1 (deg) | 来自单个EKF滤波器1的偏航估计（度） |
| Y2 | Yaw estimate from individual EKF filter 2 (deg) | 来自单个EKF滤波器2的偏航估计（度） |
| Y3 | Yaw estimate from individual EKF filter 3 (deg) | 来自单个EKF滤波器3的偏航估计（度） |
| Y4 | Yaw estimate from individual EKF filter 4 (deg) | 来自单个EKF滤波器4的偏航估计（度） |
| W0 | Weighting applied to yaw estimate from individual EKF filter 0 | 应用于单个EKF滤波器0偏航估计的权重 |
| W1 | Weighting applied to yaw estimate from individual EKF filter 1 | 应用于单个EKF滤波器1偏航估计的权重 |
| W2 | Weighting applied to yaw estimate from individual EKF filter 2 | 应用于单个EKF滤波器2偏航估计的权重 |
| W3 | Weighting applied to yaw estimate from individual EKF filter 3 | 应用于单个EKF滤波器3偏航估计的权重 |
| W4 | Weighting applied to yaw estimate from individual EKF filter 4 | 应用于单个EKF滤波器4偏航估计的权重 |

---

### XKY1

- **Description:** EKF Yaw Estimator Innovations
- **Source:** `\libraries\AP_NavEKF\LogStructure.h`

| Field | Description | 描述 |
|---|---|---|
| TimeUS | Time since system startup | 系统启动后的时间 |
| C | EKF core this data is for | EKF核心编号 |
| IVN0 | North velocity innovation from individual EKF filter 0 (m/s) | 来自单个EKF滤波器0的北向速度新息（m/s） |
| IVN1 | North velocity innovation from individual EKF filter 1 (m/s) | 来自单个EKF滤波器1的北向速度新息（m/s） |
| IVN2 | North velocity innovation from individual EKF filter 2 (m/s) | 来自单个EKF滤波器2的北向速度新息（m/s） |
| IVN3 | North velocity innovation from individual EKF filter 3 (m/s) | 来自单个EKF滤波器3的北向速度新息（m/s） |
| IVN4 | North velocity innovation from individual EKF filter 4 (m/s) | 来自单个EKF滤波器4的北向速度新息（m/s） |
| IVE0 | East velocity innovation from individual EKF filter 0 (m/s) | 来自单个EKF滤波器0的东向速度新息（m/s） |
| IVE1 | East velocity innovation from individual EKF filter 1 (m/s) | 来自单个EKF滤波器1的东向速度新息（m/s） |
| IVE2 | East velocity innovation from individual EKF filter 2 (m/s) | 来自单个EKF滤波器2的东向速度新息（m/s） |
| IVE3 | East velocity innovation from individual EKF filter 3 (m/s) | 来自单个EKF滤波器3的东向速度新息（m/s） |
| IVE4 | East velocity innovation from individual EKF filter 4 (m/s) | 来自单个EKF滤波器4的东向速度新息（m/s） |

---
