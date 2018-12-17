# Wheel文件
Wheel是Python的一种打包格式(.whl)，目的是支持不需要编译的安装过程并且能够起到保护Python源码的作用。它实际上也是一种压缩文件，将.whl的后缀改为.zip即可可看到压缩包里面的内容。Wheel现在被认为是Python的二进制包的标准格式。
# 打包过程
## 依赖：
1. distutils 
2. setuptools
3. Cython
以上是在打包过程中需要用到的工具，可通过pip快速安装
## 目录结构

——root(module name)

  ——pkg1

    ——1.py

    ——2.py

    ——__init__.py

  ——pkg2

    ——1.py

    ——2.py

    ——__init__.py

    ——pkg2-1

      ——

   