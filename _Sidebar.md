

# Core Components

## Events & Triggers
- [event_identifier](event_identifier) - Registers which input event was last asserted as an index integer 
- [event_switch](event_switch) - Asserts different events based index integer
- [event_text_switch](event_text_switch) - Asserts events conditioned on string LUT matches.
- [EventCounter_versatile1](EventCounter_versatile1) - Counts events (up and down, with overflow detection)
- [trigger_counter](trigger_counter) - Simple EventCounter
- [trigger_eventor2](trigger_eventor2) - Combines all event paths and passes all events through unconditionally
- [trigger_eventand2](trigger_eventand2) - Waits for all events to be asserted
- [trigger_eventManRstAnd1](trigger_eventManRstAnd1) - Waits for all events to be asserted and requires a reset event to before retriggering again. 
- [trigger_eventrstand2](trigger_eventrstand2) - Waits for all events to be asserted and requires a reset event to before retriggering again. 
- [trigger_eventboolctrl](trigger_eventboolctrl) - passes events through conditional on a Boolean value.
- [trigger_eventsetrstbool](trigger_eventsetrstbool) - Sets and unsets a Boolean depending on event inputs
- [trigger_eventtoggbool](trigger_eventtoggbool) - Toggles a Boolean value on each inout event.
- [trigger_negedgedetect](trigger_negedgedetect) - Asserts events on negative edge of a Boolean value change
- [trigger_posedgedetect](trigger_posedgedetect) - Asserts events on positive edge of a Boolean value change
- [trigger_eventedgedetect](trigger_eventedgedetect) - Asserts events when a Boolean value changes

## State Management
- [STATE](STATE) - Represents a State in Lucid
- [state_condition](state_condition) - Event driven state condition --> transition and actions
- [state_debug](state_debug) - To debug state machines this function block is required.
- [state_manager](state_manager) - Each state machine is defined by a State Manager

## Array & Data Structures
- [ArrayBool1](ArrayBool1) - Array of Boolean Values
- [ArrayInt1](ArrayInt1) - Array Integer Values
- [ArrayReal1](ArrayReal1) - Array of Real Values
- [ArrayString1](ArrayString1) - Array of String Values

## Buffers & Queues
- [buffer_fifobbq](buffer_fifobbq_docs) - FIFO Boolean
- [buffer_fifoiiq](buffer_fifoiiq_docs) - FIFO Integer
- [buffer_fiforrq](buffer_fiforrq) - FIFO Real
- [buffer_fifossq](buffer_fifossq) - FIFO String
- [buffer_lifobbq](buffer_lifobbq) - LIFO Boolean
- [buffer_lifoiiq](buffer_lifoiiq) - LIFO Integer
- [buffer_liforrq](buffer_liforrq) - LIFO Real
- [buffer_lifossq](buffer_lifossq) - LIFO String

## Primitive Data Constants
- [const_b1](const_b1) - Boolean Constant
- [const_i1](const_i1) - Integer Constant
- [const_r1](const_r1) - Real Constant
- [const_s1](const_s1) - String Constant

## Data Converters
- [convertor_tranbix](convertor_tranbix) - Converts Bool to Int
- [convertor_tranbrx](convertor_tranbrx) -  Converts Bool to Real
- [convertor_tranbsx](convertor_tranbsx) -  Converts Int to Bool
- [convertor_tranibx](convertor_tranibx) -  Converts Int to Bool
- [convertor_tranirx](convertor_tranirx) -  Converts Int to Real
- [convertor_tranisx](convertor_tranisx) -  Converts Int to String
- [convertor_tranrbx](convertor_tranrbx) -  Converts Real to Bool
- [convertor_tranrix](convertor_tranrix) -  Converts Real to Int
- [convertor_tranrsx](convertor_tranrsx) -  Converts Real to String
- [convertor_transbx](convertor_transbx) -  Converts String to Bool
- [convertor_transix](convertor_transix) -  Converts String to Int
- [convertor_transrx](convertor_transrx) -  Converts String to Real

## Boolean Logic
- [logic_and2bbx](logic_and2bbx) - Two Input And
- [logic_and3bbx](logic_and3bbx) - Three Input And
- [logic_and4bbx](logic_and4bbx) - Four Input And
- [logic_nand2bbx](logic_nand2bbx) - Two Input Nand
- [logic_nand3bbx](logic_nand3bbx) - Three Input Nand
- [logic_nand4bbx](logic_nand4bbx) - Four Input Nand
- [logic_nor2bbx](logic_nor2bbx) - Two Input Nor
- [logic_nor3bbx](logic_nor3bbx) - Three Input Nor
- [logic_nor4bbx](logic_nor4bbx) - Four Input Nor
- [logic_notbbx](logic_notbbx) - Not
- [logic_or2bbx](logic_or2bbx) - Two Input Or
- [logic_or3bbx](logic_or3bbx) - Three Input Or
- [logic_or4bbx](logic_or4bbx) - Four Input Or
- [logic_xorbbx](logic_xorbbx) - Two Input Xor
---
---
# Mathematics
## Alebraic Evaluation
- [calc2_i1](calc2_i1) - Single variable expression 
- [calc2_i2](calc2_i2) - 2 variable expression
- [calc2_i4](calc2_i4) - 4 variable expression
- [calc2_i6](calc2_i6) - 6 variable expression
- [calc2_i8](calc2_i8) - 8 variable expression

## Mathematical Operators
- [operator_absix](operator_absix) - AbsoluteInt
- [operator_add2ix](operator_add2ix) - AdditionTwo Input Int
- [operator_add2rx](operator_add2rx) - AdditionTwo Input Real
- [operator_addacci](operator_addacci) - AddAccumulateInt
- [operator_addaccr](operator_addaccr) - AddAccumulateReal
- [operator_divix](operator_divix) - DivisionInt
- [operator_divrx](operator_divrx) - DivisionReal
- [operator_max](operator_max) - Max_Int
- [operator_min](operator_min) - Min_Int
- [operator_modix](operator_modix) - ModulusInt
- [operator_modrx](operator_modrx) - ModulusReal
- [operator_mul2ix](operator_mul2ix) - MultiplyTwo Input Int
- [operator_mul2rx](operator_mul2rx) - MultiplyTwo Input Real
- [operator_mul3ix](operator_mul3ix) - MultiplyThree Input Int
- [operator_mul3rx](operator_mul3rx) - MultiplyThree Input Real
- [operator_mul4ix](operator_mul4ix) - MultiplyFour Input Int
- [operator_mul4rx](operator_mul4rx) - MultiplyFour Input Real
- [operator_powix](operator_powix) - PowerInt
- [operator_powrx](operator_powrx) - PowerReal
- [integrator](integrator) - Integrator_Int
- [integrator_r](integrator_r) - Integrator_Real

### Inequalities
- [operator_cmeibx](operator_cmeibx) - operator_cmeibx
- [operator_cmeibx1](operator_cmeibx1) - ComparatorGreaterEqualInt1
- [operator_cmerbx](operator_cmerbx) - operator_cmerbx
- [operator_cmerbx1](operator_cmerbx1) - ComparatorGreaterEqualReal1
- [operator_cmpibx](operator_cmpibx) - operator_cmpibx
- [operator_cmpibx1](operator_cmpibx1) - ComparatorGreaterInt1
- [operator_cmprbx](operator_cmprbx) - operator_cmprbx
- [operator_cmprbx1](operator_cmprbx1) - ComparatorGreaterReal1
- [operator_equibx](operator_equibx) - operator_equibx
- [operator_equibx1](operator_equibx1) - ComparatorEqualInt1
- [operator_equrbx](operator_equrbx) - operator_equrbx
- [operator_equrbx1](operator_equrbx1) - ComparatorEqualReal1


### Trigonometry
- [operator_asinhrx](operator_asinhrx) - ArcHyperbolicSineReal
- [operator_asinrx](operator_asinrx) - ArcSineReal
- [operator_atanhrx](operator_atanhrx) - ArcHyperbolicTanReal
- [operator_atanrx](operator_atanrx) - ArcTanReal
- [operator_coshrx](operator_coshrx) - operator_coshrx
- [operator_cosrx](operator_cosrx) - CosineReal
- [operator_acoshrx](operator_acoshrx) - ArcHyperbolicCosineReal
- [operator_acosrx](operator_acosrx) - ArcCosineReal


### Other Functions
- [operator_exprx](operator_exprx) - ExponentialReal
- [operator_log10rx](operator_log10rx) - LogBaseTenReal
- [operator_logrx](operator_logrx) - LogReal
- [operator_sqrix](operator_sqrix) - SquareInt
- [operator_sqrrx](operator_sqrrx) - SquareReal
- [operator_sqrtrx](operator_sqrtrx) - SquareRootReal
- [operator_subacci](operator_subacci) - SubAccumulateInt
- [operator_subaccr](operator_subaccr) - SubAccumulateReal
- [operator_subix](operator_subix) - SubtractionInt
- [operator_subrx](operator_subrx) - SubtractionReal
- [operator_tanhrx](operator_tanhrx) - HyperbolicTanReal
- [operator_tanrx](operator_tanrx) - TanReal

## Data Selection
- [indexed_mux_int](indexed_mux_int) - Indexed Mux Int
- [indexed_mux_str](indexed_mux_str) - Indexed Mux String
- [map_int](map_int) - Map Int
- [mux_1b](mux_1b) - mux_1b
- [mux_1i](mux_1i) - mux_1i
- [mux_1r](mux_1r) - mux_1r
- [mux_1s](mux_1s) - mux_1s
- [mux_2b](mux_2b) - MultiplexTwo Input Bool
- [mux_2i](mux_2i) - MultiplexTwo Input Int
- [mux_2r](mux_2r) - MultiplexTwo Input Real
- [mux_2s](mux_2s) - MultiplexTwo Input String
- [mux_3b](mux_3b) - MultiplexThree Input Bool
- [mux_3i](mux_3i) - MultiplexThree Input Int
- [mux_3r](mux_3r) - MultiplexThree Input Real
- [mux_3s](mux_3s) - MultiplexThree Input String
- [mux_4b](mux_4b) - MultiplexFour Input Bool
- [mux_4i](mux_4i) - MultiplexFour Input Int
- [mux_4r](mux_4r) - MultiplexFour Input Real
- [mux_4s](mux_4s) - MultiplexFour Input String
- [mux_8b](mux_8b) - 8-Input Indexed Boolean Multiplexer Function Block
- [mux_8i](mux_8i) - 8-Input Indexed Integer Multiplexer Function Block
- [mux_8r](mux_8r) - 8-Input Real Number Multiplexer Function Block
- [mux_8s](mux_8s) - Number Multiplexer Function Block
- [num_mux](num_mux) - Numeric Multiplexer Function Block

## Data Processing & Parsers
- [binary2decimal8](binary2decimal8) - binary2decimal8
- [cgi2json](cgi2json) - cgi2json Function Block
- [hex2string](hex2string) - Hex String to String Conversion Function Block
- [int2HexString](int2HexString) - Int2HexString Function Block
- [json_stream](json_stream) - JSON Stream Parser Function Block
- [JSONObjectFunctionBlock](JSONObjectFunctionBlock) - JSON Object
- [key_value](key_value) - Key Value Pair
- [sample2string](sample2string) - Samples to String
- [xml_stream](xml_stream) - XML Stream

## Database & Storage
- [database](database) - database
- [inx-permanent_storage_bool](inx-permanent_storage_bool) - inx-permanent_storage_bool
- [inx-permanent_storage_int](inx-permanent_storage_int) - inx-permanent_storage_int
- [inx-permanent_storage_real](inx-permanent_storage_real) - inx-permanent_storage_real
- [inx-permanent_storage_string](inx-permanent_storage_string) - inx-permanent_storage_string

## Demultiplexers
- [demux_2b](demux_2b) - DemultiplexTwoOutputBool
- [demux_2i](demux_2i) - DemultiplexTwoOutputInt
- [demux_2r](demux_2r) - DemultiplexTwoOutputReal
- [demux_2s](demux_2s) - DemultiplexTwoOutputString
- [demux_3b](demux_3b) - DemultiplexThreeOutputBool
- [demux_3i](demux_3i) - DemultiplexThreeOutputInt
- [demux_3r](demux_3r) - DemultiplexThreeOutputReal
- [demux_3s](demux_3s) - DemultiplexThreeOutputString
- [demux_4b](demux_4b) - DemultiplexFourOutputBool
- [demux_4i](demux_4i) - DemultiplexFourOutputInt
- [demux_4r](demux_4r) - DemultiplexFourOutputReal
- [demux_4s](demux_4s) - DemultiplexFourOutputString
- [demux_8b](demux_8b) - 8-Output Boolean Demultiplexer Function Block
- [demux_8i](demux_8i) - 8-Output Indexed Integer Demultiplexer Function Block
- [demux_8r](demux_8r) - 8-Output Real Number Demultiplexer Function Block
- [demux_8s](demux_8s) - 8-Output String Demultiplexer Function Block
- [demux_8indexedb](demux_8indexedb) - IndexedDemultiplexer_Bool
- [demux_8indexedi](demux_8indexedi) - IndexedDemultiplexer_Int
- [demux_8indexedr](demux_8indexedr) - IndexedDemultiplexer_Real
- [demux_8indexeds](demux_8indexeds) - IndexedDemultiplexer_String
- [indexed_demux_int](indexed_demux_int) - Indexed Demux Int
- [num_demux](num_demux) - Numeric Demultiplexer Function Block

## String Functions
- [string_divider](string_divider) - String Divider
- [string_subs](string_subs) - SubString
- [stringfn_cats](stringfn_cats) - CatString
- [stringfn_charats](stringfn_charats) - CharAtString
- [stringfn_cmps](stringfn_cmps) - CmpString
- [stringfn_finds](stringfn_finds) - FindString
- [stringfn_formats](stringfn_formats) - string_format_2
- [stringfn_formats8](stringfn_formats8) - string_format_8
- [stringfn_inserts](stringfn_inserts) - InsertString
- [stringfn_lens](stringfn_lens) - LenString
- [stringfn_lwrs](stringfn_lwrs) -  to LowerString
- [stringfn_scanf8](stringfn_scanf8) - string_scanf
- [stringfn_strats](stringfn_strats) - StrAtString
- [stringfn_uprs](stringfn_uprs) -  to UpperString


## File Operations
- [file_rob](file_rob) - FILE_ReadOnly_Bool
- [file_roi](file_roi) - FILE_ReadOnly_Int
- [file_ror](file_ror) - FILE_ReadOnly_Real
- [file_ros](file_ros) - FILE_ReadOnly_String
- [file_wob](file_wob) - FILE_WriteOnly_Bool
- [file_woi](file_woi) - FILE_WriteOnly_Int
- [file_wor](file_wor) - FILE_WriteOnly_Real
- [file_wos](file_wos) - FILE_WriteOnly_String
- [fs_dir_create_remove](fs_dir_create_remove) - FileSystemDirCreateRemove
- [fs_dir_list](fs_dir_list) - FileSystemDirList1


---
---
# Basic IO Components

## GPIO & Hardware I/O
- [adc_read](adc_read) - adc_read
- [dac](dac) - Digital-to-Analog Converter
- [display_backlight](display_backlight) - Display Backlight Function Block
- [gpio_in](gpio_in) - GPIO In
- [gpio_out](gpio_out) - Gpio Output
- [numeric_display_char](numeric_display_char) - Digit Display
- [pwm](pwm) - Pulse Width Modulation


---
---
# Graphics and UI Components
## GUI & User Interface
- [gui_image_file](gui_image_file) - GUI Image File
- [gui_leds](gui_leds) - gui_leds
- [gui_patch](gui_patch) - Gui Patch
- [gui_text_bool](gui_text_bool) - gui_text_bool
- [gui_text_bool1](gui_text_bool1) - gui_text_bool1
- [gui_text_bool2](gui_text_bool2) - Gui Text Bool
- [gui_text_int](gui_text_int) - gui_text_int
- [gui_text_int1](gui_text_int1) - gui_text_int1
- [gui_text_int2](gui_text_int2) - Gui Text Int
- [gui_text_real](gui_text_real) - gui_text_real
- [gui_text_real1](gui_text_real1) - gui_text_real1
- [gui_text_real2](gui_text_real2) - Gui Text Real
- [gui_text_string](gui_text_string) - gui_text_string
- [gui_text_string1](gui_text_string1) - gui_text_string1
- [gui_text_string2](gui_text_string2) - Gui Text String
- [gui_viewport](gui_viewport) - Gui Viewport
- [guiimage](guiimage) - guiimage
- [guiimage1](guiimage1) - guiimage1
- [guitextbox_b](guitextbox_b) - guitextbox_b
- [guitextbox_i](guitextbox_i) - guitextbox_i
- [guitextbox_r](guitextbox_r) - guitextbox_r
- [guitextbox_s](guitextbox_s) - guitextbox_s
- [ui_chart](ui_chart) - Gui Chart
- [ui_list](ui_list) - Gui List
- [ui_spinner](ui_spinner) - Gui Spinner

## User Input
- [keypress](keypress) - Reads key presses & control keys

## Unity & Web Integration
- [inx-unity](inx-unity) - Provides media and animation widget interface
- [unity2](unity2) - Unity 3D
- [webkit](webkit) - JavaScript/WebKit Interface (Obsolete) 

## Language & Localization
- [AvailableLanguages](AvailableLanguages) - AvailableLanguages
- [SelectLang](SelectLang) - SelectLang
---
---

# Media Components

## Audio & Media
- [audio_input_level](audio_input_level) - Calibrate Function Block
- [devman_player](devman_player) - devman_player
- [playlist_manager](playlist_manager) - Play Manager

## Digital TV & Media Control
- [dtv_diag_s](dtv_diag_s) - Dtvdiagnosticstring
- [dtv_pvr_list](dtv_pvr_list) - dtv_pvr_list
- [dtv_pvr_play](dtv_pvr_play) - dtv_pvr_play
- [dtv_pvr_play2](dtv_pvr_play2) - Dtvpvrplay2
- [dtv_remote](dtv_remote) - dtv_remote
- [dtv_remote1](dtv_remote1) - dtv_remote1
- [dtv_remote2](dtv_remote2) - Dtvremotekey2

---
---
# Communications Components
## TCPIP Network & Communication
- [inx-netsocket](inx-netsocket) - Provides a raw TCPIP Socket Client
- [netsocketrsrvr](netsocketrsrvr) - Provides a raw TCPIP Socket Server
- [url_get](url_get) - Implements HTTP requests with file or in-memory result processing.
- [mqtt_client](mqtt_client) - MQTT Client
- [mqtt_publish](mqtt_publish) - MQTT Publish
- [mqtt_subscribe](mqtt_subscribe) - MQTT Subscribe
- [network_config](network_config) - TCPIP Network Config
- [devman_interface](devman_interface) - Devman Device Management control and data source.

## Wireless & LPWAN Networks
- [wifi_station](wifi_station) - Wifi station configurator
- [lorawan](lorawan) - LoRaWAN configuration and data processing

## Fieldbus Comms
- [uart](uart) - Bi directional UART data IO.
- [uart_config](uart_config) - UART Config (e.g. USB, TTL, RS232, RS485)
- [modbus_config](modbus_config) - Modbus Configuration
- [modbus_slave_register](modbus_slave_register) - Modbus Slave mode register read/write.
- [modbus_read](modbus_read) - MODBUS Master Mode data register read
- [modbus_write](modbus_write) - MODBUS Master Mode register Write

---
---
# Digital Signal Processing
- [ADC](adc_polled) Polled Analogue to Digital converter.
- [ADC_continuous](adc_continuous) Advanced ADC supporting clocked ISR modes and advanced signal averaging.
- [FFT8](fft_8) Fast Fourier Transform of 8 bit binary input data
- [FIR8](fir_8) Finite Impulse Response filter for 8 bit binary data.
- [IIR8](iir_8) Infinite Impulse Response filter for 8 bit binary data.
- [calibrate](ADC calibrate) - Calibrates the ADCs

---
---
# Control Systems Components
## PID Controllers
- [pid_controller](pid_controller) - PID Controller with hardware accelertion options
- [pid_relay_config](pid_relay_config) - PID GPIO/PWM Configuration Function Block

---
---
# Machine Learning & Machine Vision
- [mv_camera](MV_Camera) - Provides access to camera input data image streams
- [mv_idsplay](Camera) - Renders camera image streams.
- [mv_resize](MV_Resize) - Resizes an image using given interpolation method
- [mv_crop](MC_Crop) - Crops and image width and height at a give offset
- [mv_apriltag_reader](MV_AprilTag) Plain Old Prgramming AprilTag Reader
- [ml_tflite_inference](ML_TFL) Machine learning model inference.
- [ml_osvm](ML_OSVM) Online iterative machine learning (training& inference).

---
---
# Platform Components
## System Utilities
- [reboot](reboot) - Reboot the device
- [rtc](rtc) - RealTimeClock - provdes date/time from RTC device or OS.
- [rtinfo](rtinfo) - RuntimeInfo (e.g. MAC/IP address, memory,... )
- [scheduler](scheduler) - Weekly Scheduler
- [system_exec](system_exec) - Executes linux shell commands
- [rng](rng) - Random Number Generator (may use hardware RNG)

## Time Components
- [time_clock](time_clock) - time internal clock generator
- [wall_clock](wall_clock) - wall clock (date/time) provider.

## Application Management
- [appget](appget) - Application Server
- [appinfo](appinfo) - App Info
- [application_info_getter](application_info_getter) - application_info_getter
- [application_run](application_run) - ApplicationRun
- [ehs_controller](ehs_controller) - Runtime Control

## Over the Air Update (OTA)
- [ota](ota) - OTA Function Block for updating firmware
- [ota_data_parser](ota_data_parser) - Assembles OTA data files from Devman. 

---
---
# Non-functional Components
>Some function blocks that can be used Lucid app are for visual/organisation purposes only and do not translate into any executable ert-components.

## Sub System Input/Output Ports
- [xinputb](xinputb) - XinputBoolean
- [xinputi](xinputi) - XinputInteger
- [xinputr](xinputr) - XinputReal
- [xinputs](xinputs) - XinputString
- [xoutputb](xoutputb) - XoutputBoolean
- [xoutputi](xoutputi) - XoutputInteger
- [xoutputr](xoutputr) - XoutputReal
- [xoutputs](xoutputs) - XoutputString

>-Note this file is autogenerated from ert-config help files and may not currently be complete or properly categorised!