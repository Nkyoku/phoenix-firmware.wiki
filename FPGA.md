# はじめに
ここではFPGAのHDLおよびNios IIのファームウェアについて解説する。
補足資料として本基板のFPGAにどのようなICや部品が接続されているかについて[Phoenix FPGAインターフェース編 - BlankaLilio](https://blankalilio.blogspot.com/2020/12/phoenix-fpga-connectivity.html)で解説されている。  

IntelのFPGAの情報は代理店であるマクニカの技術情報サイトで多く見つかるので参考にすると良いだろう。
- [技術コンテンツ - Nios II](https://macnicago.zendesk.com/hc/ja/sections/360002865472-Nios-II)
- [Nios®II はじめてガイド Nios®II 簡易チュートリアル](https://www.macnica.co.jp/business/semiconductor/articles/pdf/ELS1440_Q1700_10__1.pdf) (PDF)
- [Nios® II - Vectored Interrupt Controller の実装手法](https://www.macnica.co.jp/business/semiconductor/articles/intel/133528/)
- [\[Nios II\] オンチップ・メモリからの起動 ～時短編～](https://www.macnica.co.jp/business/semiconductor/articles/intel/133374/) コンパイル済みのデザイン中のNios IIのバイナリだけ更新する

# HDL
## Files
- FPGA/App
  - hdl
    - [top.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/top.sv)  
    トップレベルデザイン (このHDLのポートがFPGAのI/Oピンになる)
    - pll.ppf, pll.qip, pll.v  
    PLL (IP Catalogで生成)
    - [avalon_st_clock_bridge.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/avalon_st_clock_bridge.sv), [avalon_st_clock_bridge_hw.tcl](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/avalon_st_clock_bridge_hw.tcl)  
    Avalon-STの信号をクロックを跨いで伝送する (フリップフロップをケチっている)
    - [cdb_module.vhd](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/cdb_module.vhd)  
    信号をクロックを跨いで伝送する [osafune/misc_hdl_module](https://github.com/osafune/misc_hdl_module)より
    - [reset_synchronizer.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/reset_synchronizer.sv)  
    非同期リセット信号のデアサートをクロック同期させる
    - [deglitch.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/deglitch.sv)  
    デグリッチフィルタ
    - [control_pulse_gen.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/control_pulse_gen.sv)  
    IMUへ32kHzのパルスを出力し、IMUから出力された割り込み信号からFPGA内部のタイミング信号を生成する
    - [ltc2320.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/ltc2320.sv)  
    LTC2320に制御信号を出力し変換値を受け取る
    - [serial_to_parallel.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/serial_to_parallel.sv)  
    パラレルシリアル変換ICを制御する
    - [current_cic_filter.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/current_cic_filter.sv)  
    電流センスアンプの出力を前段でフィルタリングするCICフィルタ
    - [current_fir_filter.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/current_fir_filter.sv)  
    電流センスアンプの出力を後段でフィルタリングするFIRフィルタ
    - [motor_controller.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/motor_controller.sv), [motor_controller_hw.tcl](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/motor_controller_hw.tcl)  
    ドリブルモーターをAvalon-MMで制御する
    - [pwm_driver.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/pwm_driver.sv)  
    シングルスロープPWM
    - [ds_pwm_driver.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/ds_pwm_driver.sv)  
    デュアルスロープPWM
    - [clarke_transform.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/clarke_transform.sv)  
    クラーク変換 (vector_controller.svで使用)
    - [park_transform.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/park_transform.sv)  
    パーク変換および逆パーク変換 (vector_controller.svで使用)
    - [pi_controller.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/pi_controller.sv)  
    PIコントローラ (vector_controller.svで使用)
    - [position_estimator.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/position_estimator.sv)  
    ホールセンサとエンコーダから回転角度を推定する (vector_controller.svで使用)
    - [quadrature_decoder.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/quadrature_decoder.sv)  
    直交エンコーダのデコーダ (vector_controller.svで使用)
    - [space_vector_modulator.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/space_vector_modulator.sv)  
    空間ベクトル変調 (vector_controller.svで使用)
    - [vector_controller.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/vector_controller.sv)  
    ベクトル制御モーターコントローラ
    - [vector_controller_master.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/vector_controller_master.sv), [vector_controller_master_hw.tcl](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/hdl/vector_controller_master_hw.tcl)  
    4つのvector_controllerをAvalon-MMから制御する
  - ip
    - avalon_st_uart_tx/[avalon_st_uart_tx.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/ip/avalon_st_uart_tx/avalon_st_uart_tx.sv)  
    8bit幅のAvalon-STをUARTで送信するIP
    - float32to16/[float32to16.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/ip/float32to16/float32to16.sv)  
    IEEE754準拠の32bit浮動小数点数を16bit浮動小数点数に変換するカスタム命令IP
    - i2c_master/[i2c_master.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/ip/i2c_master/i2c_master.sv)  
    レジスタベースのアクセスが可能なI2CマスターIP
    - imu_spim/[imu_spim.sv](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/ip/imu_spim/imu_spim.sv)  
    IMUの測定値を自動でフェッチするSPIマスターIP
  - controller.qsys  
  モーター制御を行うNios IIを含むPlatform Designerのシステムファイル  
  - controller  
  controller.qsysから生成されるHDLを含むディレクトリ
  - controller.sopcinfo  
  controller.qsysから生成されるシステムの情報 (Nios IIのBSPの生成に用いる)

ファイル名が"_hw.tcl"で終わるファイルは作ったHDLをPlatform DesignerでIPとして扱えるようにIP情報を記述するファイルである。

## Block Diagram
以下にトップレベルのブロック図を示す。クロックドメインブリッジやシンクロナイザ等の細かいモジュールは省略している。
![FPGA Block Diagram](images/fpga_hdl_block_diagram.svg)

以下にベクトル制御モーターコントローラの内部構造のブロック図を示す。
dq電流のPI制御をする部分までベクトル制御のアルゴリズムをハードウェア化している。
![Vector Controller Block Diagram](images/fpga_vc_block_diagram.svg)
muxed_park_tranformモジュールは一つのpark_transformモジュールを順変換と逆変換で使いまわすためのものである。

# Nios II
## Files
- FPGA/App/software
  - controller
    - include  
    このディレクトリのファイルはJetson/ros2/src/phoenix/include/phoenixと同一である
      - [shared_memory.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/include/shared_memory.hpp)  
      共有メモリのデータ構造を定義する構造体の定義
      - [status_flags.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/include/status_flags.hpp)  
      ステータスフラグの定義
      - [stream_data.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/include/stream_data.hpp)  
      UARTで送られるデータ構造を定義する構造体の定義とストリームIDの定義
    - source
      - [main.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/main.cpp)  
      各種ペリフェラルの初期化を行う  
      以降のモーター制御などはすべて割り込みで処理されるためmain関数でやることはない
      - [board.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/board.hpp)  
      基板や車体に関する定数などを定義する
      - [centralized_monitor.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/centralized_monitor.hpp), [centralized_monitor.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/centralized_monitor.cpp)  
      モーター制御ループの実行を制御する。フォルト状態を検知してモーター制御を止める
      - [data_holder.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/data_holder.hpp), [data_holder.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/data_holder.cpp)  
      センサーや制御に関するデータを格納する
      - [shared_memory_manager.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/shared_memory_manager.hpp), [shared_memory_manager.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/shared_memory_manager.cpp)  
      共有メモリの管理を行う
      - [stream_transmitter.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/stream_transmitter.hpp), [stream_transmitter.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/stream_transmitter.cpp)  
      UARTでJetsonに定期的にデータを送る
      - [dribble_controller.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/dribble_controller.hpp), [dribble_controller.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/dribble_controller.cpp)  
      ドリブルモーターを制御する
      - [wheel_controller.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/wheel_controller.hpp), [wheel_controller.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/wheel_controller.cpp)  
      車輪モーターを制御する
      - [filter.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/filter.hpp)  
      ソフトウェアIIRフィルタ
      - driver
        - [adc2.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/driver/adc2.hpp), [adc2.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/driver/adc2.cpp)  
        ADS1015を制御するドライバ
        - [imu.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/driver/imu.hpp), [imu.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/driver/imu.cpp)  
        ICM-42688-Pを制御するドライバ
        - [pin_name.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/driver/pin_name.hpp)  
        PIOに繋がっている信号名とビットの対応を定義する
        - [led.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/driver/led.hpp)  
        LEDを制御するドライバ
        - [load_switch.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/driver/load_switch.hpp)  
        エンコーダとホールセンサーのロードスイッチを制御するドライバ
        - [critical_section.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/driver/critical_section.hpp)  
        クリティカルセクションを作るクラス
      - peripheral
        - [msgdma.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/peripheral/msgdma.hpp), [msgdma.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/peripheral/msgdma.cpp)  
        mSGDMAドライバの再実装 (純正ドライバがビジーループやalt_printfの呼び出しを含むため排除したかった)
        - [i2c_master.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/peripheral/i2c_master.hpp)  
        i2c_master.svのドライバ
        - [imu_spim.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/peripheral/imu_spim.hpp)  
        imu_spim.svのドライバ
        - [motor_controller.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/peripheral/motor_controller.hpp)  
        motor_controller.svのドライバ
        - [vector_controller.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/FPGA/App/software/controller/source/peripheral/vector_controller.hpp)  
        vector_controller_master.svのドライバ

  - controller_bsp  
  controllerのBSP (HAL、API、リンカースクリプトなどをまとめた自動生成されるパッケージ)





