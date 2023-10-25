前置可选步骤：首先pycharm打开assets目录并配置好本地python环境。（建议参考此方法配置：https://blog.csdn.net/qq_36064018/article/details/114739793）

安装第三方python依赖包举例：
假设我们要在base目录的Halls.py文件中引入redis。
![image](https://github.com/kbengine/kbengine/assets/12003972/b73a6d3e-5c48-4476-b018-6444e2ffc4ca)

1、打开cmd命令行窗口
![image](https://github.com/kbengine/kbengine/assets/12003972/7ecdf392-7622-4346-9765-18cda244fdfe)
2、切换到我们的base项目的本地python运行环境根目录
执行
d:
cd 你设置的base项目的python解析器根目录
![image](https://github.com/kbengine/kbengine/assets/12003972/a60a1a95-51ed-465f-bcce-bc4d7e215bba)
![image](https://github.com/kbengine/kbengine/assets/12003972/40b02ccf-e505-4e81-b28a-ee9982535926)
3、先在本地python安装redis，由于我已经安装过了，图片显示已安装
执行
Scripts\python.exe -m pip install redis
![image](https://github.com/kbengine/kbengine/assets/12003972/faeb317b-edb3-414a-ac4a-bd2fc1c81492)
4、安装完成后打开base项目解析器的根目录下的site-packages目录
例如我的是：D:\Projects\kbengine\venvs\base\Lib\site-packages
把这些新增的包全部选中复制，非首次安装第三方包可以在安装前先打开这个目录，确定哪些才是新增的包
![image](https://github.com/kbengine/kbengine/assets/12003972/fdfc7914-260e-422f-acb0-e9246a70340b)
5、把上述新增的第三方包复制到你项目用的kbengine的kbengine\kbe\res\scripts\common\Lib\site-packages目录，例如：
D:\Projects\kbengine\kbe\res\scripts\common\Lib\site-packages
![image](https://github.com/kbengine/kbengine/assets/12003972/e03e8efc-0443-414e-9b63-376df8d3ca5a)
6、至此完成第三方python包的引入。如有疑问，欢迎在Discussions或者kbe群艾特我讨论。


