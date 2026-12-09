# メカナムローバーの3Dモデルのパッケージ

![](images/mecanum3_description.png)

## 準備

ROS 2 Jazzy（Ubuntu 24.04）の環境を読み込んだ端末で、ワークスペースの `src` フォルダーに移動してください。

`mecanumrover_description` のJazzy版がサブモジュールなどで取得済みの場合は、そのパッケージを使用してください。モデル単体で使用し、本パッケージが未取得の場合は、次のコマンドでクローンしてください。

```bash
git clone -b "$ROS_DISTRO" https://github.com/vstoneofficial/mecanumrover_description.git
```

`vs_rover_options_description` が未取得の場合は、同じ `src` フォルダーにクローンしてください。詳細は [vs_rover_options_description](https://github.com/vstoneofficial/vs_rover_options_description) を参照してください。

```bash
git clone -b "$ROS_DISTRO" https://github.com/vstoneofficial/vs_rover_options_description.git
```

ワークスペースのルートでビルドし、環境を読み込んでください。別の端末から起動する場合も、起動前にワークスペースの `install/setup.bash` を読み込んでください。

```bash
rosdep install --from-paths src --ignore-src --rosdistro "$ROS_DISTRO" -y
colcon build --symlink-install --packages-select vs_rover_options_description mecanumrover_description
source install/setup.bash
```

1. 対応するオプション
   - LRF TG30
   - バンパー（mecanum3、g120a）

2. 使用する機種のXacro内で、オプションのコメントを解除してください。変更後は再ビルドしてください。

## 構成

- `urdf/`
  - 各ロボットの Xacro、Gazebo 用定義、ros2_control 用定義
- `meshes/`
  - 3D モデル
- `launch/`
  - RViz 表示用 launch
- `rviz/`
  - RViz 設定ファイル
- `params/`
  - ros2_control のコントローラ設定
- `scripts/`
  - 補助ノードや設定ファイル


## RViz上の可視化

ロボットモデルを表示します。`rover:=` で機種を切り替えます。

```bash
ros2 launch mecanumrover_description display.launch.py rover:=mecanum3
```

`rover:=` で指定できる値:
- `mecanum3`
- `g120a`
- `g40a_lb`

### 既定のモデルを確認

`mecanum3` を表示する場合:

```bash
ros2 launch mecanumrover_description display.launch.py rover:=mecanum3
```

`g120a` を表示する場合:

```bash
ros2 launch mecanumrover_description display.launch.py rover:=g120a
```

`g40a_lb` を表示する場合:

```bash
ros2 launch mecanumrover_description display.launch.py rover:=g40a_lb
```


## Gazebo Harmonicでのシミュレーション

`rover:=`で、RVizと同じ機種を指定します。

```bash
ros2 launch mecanumrover_description gazebo.launch.py rover:=mecanum3
```

別の端末でワークスペースを読み込み、`rover_twist`に速度指令を送ります。

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 topic pub --once /rover_twist geometry_msgs/msg/Twist '{linear: {x: 0.2}}'
```

停止するときは速度を0にします。終了はGazeboを起動した端末でCtrl+Cを押してください。

```bash
ros2 topic pub --once /rover_twist geometry_msgs/msg/Twist '{}'
```
