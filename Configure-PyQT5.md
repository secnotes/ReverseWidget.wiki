PyQT5 的下载就不用多说了，直接 pip 就可以安装。

```
pip install pyqt5 pyqt5-tools keystone-engine capstone -i https://pypi.tuna.tsinghua.edu.cn/simple/
```

单击 Pycharm -> Settings -> Tools -> External Tools，新建两个工具

- QT Designer ，用于在 Pycharm 桌面中打开 `.ui` 文件（图形文件）

![pyqt1](pyqt1.png)

- PyUIC ，用于将 `.ui` 的 QT 界面转换为 python 文件，参数 `$FileName$ -o $FileNameWithoutExtension$.py`

![pyqt2](pyqt2.png)