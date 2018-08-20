Welcome to the caffe_documents.github.io wiki!
# 解决Miscosoft caffe-master（https://github.com/Microsoft/caffe或者https://github.com/tricoffee/caffe）不支持py3的问题
Microsoft caffe-master仅支持py2.7，但是我们已经安装了Anconda 4.5.9(python 3.6.5)。所以我们可以在Anaconda中创建py27环境，并在该环境下运行pycaffe接口。

conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/ 
conda config --set show_channel_urls yes 
conda config --remove channels defaults 
#从清华镜像加载，不然总是从官网下载超时。
然后添加python2.7;
conda create -n py27 python=2.7 

D:\ProgramData\Anaconda3\envs\py27 

<PropertyGroup Condition="'$(PythonSupport)'=='true'">
        <PythonDir>D:\ProgramData\Anaconda3\envs\py27</PythonDir>
        <LibraryPath>$(PythonDir)\libs;$(LibraryPath)</LibraryPath>
        <IncludePath>$(PythonDir)\include;$(IncludePath)</IncludePath>
</PropertyGroup>
编译成功后，在caffe-windows\Build\x64\Release目录下会生成pycaffe目录
将这个文件夹直接拷贝进Anaconda3\envs\py27\Lib\site-packages
在编译过程中，可能是没有py27环境对应的numy
在 Anaconda Prompt中
activate py27
pip install numpy
deactivate py27 （回到默认的py36环境）
（可以暂时忽略该错误）caffe.managed安装失败（其它15项 “生成”成功，基本不影响使用）
错误	8671	error LNK1181: 无法打开输入文件“caffe.lib”	F:\caffe-master\windows\caffe.managed\LINK	caffe.managed
在 Anaconda Prompt中
activate py27
安装skimage，scipy
pip install scipy
pip install scikit-image
conda install protobuf
python
#进入python命令行
import caffe
#成功导入caffe包
deactivate py27 （回到默认的py36环境）
