# 安装cuda和cudnn：
版本要求：cuda-10.2，cudnn8
## 1.安装cuda-10.2：
（1）下载地址：
https://developer.nvidia.com/cuda-10.2-download-archive?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=runfilelocal

（2）安装指令：
```
sudo sh cuda_<version>.run  //在安装界面中取消驱动下载
```
（3）环境配置：
```
sudo vim ~/.bashrc
末尾添加
export PATH=/usr/local/cuda-10.1/bin:/usr/local/cuda-10.2/NsightCompute-2019.5.0${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda-10.2/lib64\
                         ${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
保存，执行如下命令使得配置生效
source ~/.bashrc
```
## 2.安装cudnn8：
 (1)下载地址：
https://developer.nvidia.com/rdp/cudnn-download

 (2) 配置cudnn：
```
sudo cp cuda/include/* /usr/local/cuda-10.2/include
sudo cp cuda/lib64/libcudnn* /usr/local/cuda-10.2/lib64
sudo chmod a+r /usr/local/cuda-10.2/include/cudnn.h 
sudo chmod a+r /usr/local/cuda-10.2/lib64/libcudnn*
```
# 安装opencv4.2
(1) 下载地址：
https://github.com/opencv/opencv/releases/tag/4.2.0

(2) 安装：
```
依赖包：
sudo apt-get install cmake libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
sudo apt-get install libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff5-dev libdc1394-22-dev  # 处理图像所需的包
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev liblapacke-dev
sudo apt-get install libxvidcore-dev libx264-dev      # 处理视频所需的包
sudo apt-get install ffmpeg
```
```
进入opencv源码目录，创建build 目录,cd build 运行
cmake -D CMAKE_BUILD_TYPE=Release -D OPENCV_GENERATE_PKGCONFIG=YES -D CMAKE_INSTALL_PREFIX=/usr/local  -D WITH_GTK=ON 

make -j4

sudo make install
```

# 安装openvino2021.2.185：
## 下载地址
https://software.intel.com/content/www/us/en/develop/tools/openvino-toolkit/download.html#operatingsystem=Linux&#distributions=Web%20&%20Local%20(recommended)&#options=Local

##　安装
```
解压openvino
tar -xvzf l_openvino_toolkit_p_<version>.tgz
cd l_openvino_toolkit_p_<version>.tgz

运行安装脚本
sudo sed -i 's/decline/accept/g' silent.cfg
sudo ./install.sh -s silent.cfg

cd到openvino安装外部软件目录并安装（默认地址/opt/intel）
cd /opt/intel/openvino_2021/install_dependencies
sudo -E ./install_openvino_dependencies.sh

设置环境变量
source /opt/intel/openvino_2021/bin/setupvars.sh

模型优化器配置
cd /opt/intel/openvino_2021/deployment_tools/model_optimizer/install_prerequisites
sudo ./install_prerequisites.sh

（可选项）配置ＧＰＵ（intel）
cd /opt/intel/openvino_2021/install__dependencies
sudo -E su
./install_NEO_OCL_driver.sh

```
# 安装TensorRT：
## 安装TensorRT SDK 7.1
（1）下载路径：
https://developer.nvidia.com/nvidia-tensorrt-7x-download

（2）安装
```
tar -xvzf TensorRT-7.1.3.4.Ubuntu-18.04.x86_64-gnu.cuda-10.2.cudnn8.0.tar.gz
```