# はじめに
ここではJetson Nanoで実行される回路の制御用のプログラムについて解説する。
Jetson側の制御プログラムはROS2を利用して書かれている。
Jetson Nanoは現時点でUbuntu 18.04なので利用できるROS2のバージョンはEloquentである。

補足資料として本基板のJetson Nano回りの配線がどのようになっているかについて[Phoenix Jetsonインターフェース編 - BlankaLilio](https://blankalilio.blogspot.com/2020/11/phoenix-jetson-connectivity.html)で解説されているので参考にされたし。 

# ファイル
- Jetson/ros2/src
  - phoenix
    - include/phoenix  
    このディレクトリのファイルはFPGA/App/software/controller/includeと同一である
      - [shared_memory.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/include/phoenix/shared_memory.hpp)  
      共有メモリのデータ構造を定義する構造体の定義
      - [status_flags.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/include/phoenix/status_flags.hpp)  
      ステータスフラグの定義
      - [stream_data.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/include/phoenix/stream_data.hpp)  
      UARTで送られるデータ構造を定義する構造体の定義とストリームIDの定義
    - launch/[all.py](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/launch/all.py)  
    phoenixパッケージのノードをすべて起動する起動スクリプト  
    本スクリプトでノードを起動するとコンピュータのホスト名がノードの名前空間に設定されるので名前の競合を避けることができる。
    - src
      - [gpio.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/gpio.cpp), [gpio.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/gpio.hpp)  
      GPIOの制御クラス
      - [uart.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/uart.cpp), [uart.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/uart.hpp)  
      UARTの制御クラス
      - [spi.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/spi.cpp), [spi.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/spi.hpp)  
      SPIの制御クラス
      - [i2c.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/i2c.cpp), [i2c.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/i2c.hpp)  
      I2Cの制御クラス
      - [ads1015.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/ads1015.cpp), [ads1015.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/ads1015.hpp)  
      ADS1015の制御クラス
      - [eqcp.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/epcq.cpp), [eqcp.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/epcq.hpp)  
      フラッシュメモリの制御クラス
      - [avalon_mm.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/avalon_mm.cpp), [avalon_mm.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/avalon_mm.hpp)  
      SPI経由でAvalon-MMバスにアクセスするクラス
      - [avalon_st.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/avalon_st.cpp), [avalon_st.hpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/avalon_st.hpp)  
      Avalon-ST Packets to Bytes Converter形式のエンコードとデコードを行うクラス
      - [adc3_main.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/adc3_main.cpp)  
      ADC3の測定値を配信するadc3ノード
      - [command_main.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/command_main.cpp)  
      主としてSPIでFPGAにパラメータを書き込むcommandノード
      - [stream_main.cpp](https://github.com/Nkyoku/phoenix-firmware/blob/master/Jetson/ros2/src/phoenix/src/stream_main.cpp)  
      FPGAがUARTで送信してきたストリームデータを配信するstreamノード
  - phoenix_gui  
  GUIノード
  - phoenix_msgs
    - msg  
    adc3ノードとstreamノードの配信するトピックのメッセージ定義
    - srv  
    commandノードが受け付けるサービスの定義

# インストール
## Jetson Nano側
Jetson Nanoにはハードウェアを制御するphoenixパッケージをインストールする。

1. 公式ドキュメントを参考にROS2をインストールする。  
[Installation - ROS 2 Documentation: Eloquent](https://docs.ros.org/en/eloquent/Installation.html)

2. 適当なディレクトリにリポジトリをクローンする。
```
git clone https://github.com/Nkyoku/phoenix-firmware.git
```

3. ROS2のコマンドを環境に読み込む。
この操作はシェルを起動するごとに毎回必要である。
```
source /opt/ros/eloquent/setup.bash
```

4. phoenix_msgsパッケージをビルドする。
installディレクトリの下にビルド成果物が生成される。
```
cd phoenix-firmware/Jetson/ros2
colcon build --packages-select phoenix_msgs
```

5. phoenixパッケージのビルドにphoenix_msgsが必要なので環境に読み込む。
```
. install/setup.bash
```

6. phoenixパッケージをビルドする。
```
colcon build --packages-select phoenix
```

7. phoenixパッケージを環境に読み込む。
この操作はシェルを起動するごとに毎回必要である。
```
. install/setup.bash
```

8. [NVIDIA/jetson-gpio](https://github.com/NVIDIA/jetson-gpio)の「Setting User Permissions」を参考にGPIOを操作するための権限を得る。

9. 以下のコマンドでphoenixパッケージのすべてのノードが起動できる。
終了する際はCtrl+Cを入力する。
```
ros2 launch phoenix all.py
```

## Windows側
phoenix_guiパッケージを手元のコンピュータにインストールするとphoenixパッケージのノードが配信するデータを受信して表示したりXboxコントローラでロボットを操縦できる。

1. 公式ドキュメントを参考にROS2をインストールする。  
[Installation - ROS 2 Documentation: Eloquent](https://docs.ros.org/en/eloquent/Installation.html)

2. Pythonスクリプトを修正する。  
ROS2のインストールディレクトリの`Scripts`の下にある`ros2-script.py`をエディタで開く。
一行目のpython.exeのパスが環境と異なっていれば修正する。
なぜこれが決め打ちなのか訳が分からない。

3. [Qt5](https://www.qt.io/download-open-source)をインストールする。
MSVC2019 x64版をインストールする。

4. Visual Studio 2019に付属する「Developer Command Prompt for VS 2019」を起動し以下のコマンドを入力する。
この操作はコマンドプロンプトを起動するごとに毎回必要である。  
ここでros2は`C:\dev\ros2_eloquent`、Qt5は`C:\dev\Qt\5.15.2\msvc2019_64`にインストールしているものとするが各自のインストールディレクトリに置き換えること。  
ConnextやOpenSpliceに関するワーニングは無視する。
```
call "C:\dev\ros2_eloquent\local_setup.bat"
set PATH=C:\dev\Qt\5.15.2\msvc2019_64\bin;%PATH%
```

5. 適当なディレクトリにリポジトリをクローンする。
```
git clone https://github.com/Nkyoku/phoenix-firmware.git
```

6. phoenix_msgsパッケージをビルドする。
installディレクトリの下にビルド成果物が生成される。
```
cd phoenix-firmware/Jetson/ros2
colcon build --packages-select phoenix_msgs
```

7. phoenix_guiパッケージのビルドにphoenix_msgsが必要なので環境に読み込む。  
ConnextやOpenSpliceに関するワーニングは無視する。
```
call "./install/setup.bat"
```

8. phoenix_guiパッケージをビルドする。
```
colcon build --packages-select phoenix_gui
```

9. phoenix_guiパッケージを環境に読み込む。
この操作はコマンドプロンプトを起動するごとに毎回必要である。  
ConnextやOpenSpliceに関するワーニングは無視する。  
```
call "./install/setup.bat"
```

10. 以下のコマンドでphoenix_guiが起動できる。
```
ros2 run phoenix_gui gui
```
---
毎回「Developer Command Prompt for VS 2019」を起動して一連のcallやsetを入力するのは煩雑なので以下のようなバッチファイルを例えばstartup.batという名前で作成し
```
@call "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\Common7\Tools\VsDevCmd.bat"
@call "C:\dev\ros2_eloquent\local_setup.bat"
@call "./install/setup.bat"
@set PATH=C:\dev\Qt\5.15.2\msvc2019_64\bin;%PATH%
```
次のような内容のショートカットファイルを作るとよい。  
リンク先 : `%windir%\system32\cmd.exe /k "<startup.batのパス>"`  
作業ディレクトリ : `<クローンした親ディレクトリ>\phoenix-firmware\Jetson\ros2`
