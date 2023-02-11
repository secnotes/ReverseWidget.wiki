本文档用于解释，Windows环境下，如何将python编写的工具打包为`.exe`可执行程序。

# 0x10 下载依赖

```shell
pip install pyqt5==5.15.7 keystone-engine==0.9.2 capstone==5.0.0 -i https://pypi.tuna.tsinghua.edu.cn/simple/
pip install PyCryptodome==3.17 lxml==4.9.2 -i https://pypi.tuna.tsinghua.edu.cn/simple/
```

如果提示  error: Microsoft Visual C++ 14.0 is required. Get it with "Build Tools for Visual Studio"，则需要微软的 Visual C++ 库（仅仅下载该文件并不能解决问题）点击[链接](https://visualstudio.microsoft.com/visual-cpp-build-tools/)，下载好的工具包中，选择 `C++ build tools`，大概一两个G，安装好后重启即可。

# 0x20 修改配置

## 0x21 修改 Crypt

PyCryptodome 是 Python 密码学库 PyCrypto 延申版本，使用时，需要将其名称改为 Crypto，否在会找不到相应的模块。找到模块的安装路径 `\Lib\site-packages`，修改相应名称即可。

### 0x22 微调资源文件路径

修改 PyQT5 自动生成的 pyhon 脚本，以适配软件的可视化界面，**如果没有使用 PyQT5 修改 .ui 文件，可以忽略本章节**

设置本应用的默认窗口大小

```python
MainWindow.resize(1139, 600)
```

配置资源文件的路径，例如

```python
icon.addPixmap(QtGui.QPixmap("ui/resources/pictures/encrypt.png")
```

## 0x30 打包Windows可执行程序

1.生成 release 可以直接运行的 exe

```shell
pyinstaller -D -i win.ico main.py
```

2.删除控制台窗口

main.spec 是在打包后自动生成的，后缀是 .spec，打开这个文件，把 console=True改为console=False，然后输入命令

```shell
pyinstaller main.spec
```

就会重新生成文件，把缺少的文件再重新放入EXE所在的目录，就可以去掉控制台窗口了

3.关于闪退，这是由于keystone和capstone引擎造成的，需要手动将 `D:\Program Files\Python3\Lib\site-packages` 下的相关模块复制到相应目录

- 将整个模块复制到 `.\dist\main` 文件夹（非必须）
- 将 capstone.dll 和 keystone.dll 单独复制到 `.\dist\main` 根目录

4.没有图标，需要手动拷贝资源文件到 `.\dist\main` 目录下

5.如果想整合为一个绿色包，可以使用 `Enigma Virtual Box` 等工具

# 0x40 中英文翻译

## 1.多语言翻译三部曲

- 选择需要翻译的字符串，使用 `self.tr()` 将其包裹
- 鼠标右击，选择工具 `External Tools -> PylUpdate`，或者直接输入命令，生成 `.ts` 语言文件

```shell
D:\Program Files\Python3\Scripts\pylupdate5.exe" main.py -ts main.ts
```

- 鼠标右击，选中 `External Tools -> QtLinguist`，打开 Qt 语言家，在软件界面中，打开刚刚生成的 `.ts` 文件。填写相应的字符串对应的翻译语言即可。直接选择 `发布`

## 2.代码配置

在 `main.py` 的 `init_ui` 函数中，定义一个 `.qm` 文件的专属 `QTranslator` 对象，分别对应不同的翻译文件

```python
self.trans_main = QTranslator()
self.trans_dialog = QTranslator()
```

在翻译函数 `translate_chinese/english` 中加载不同的 `.qm` 文件

```python
# 可以将 .qm 文件移到其他目录，方便统一管理
self.trans_main.load("ui/resources/language/main_window.qm")
self.trans_dialog.load("ui/resources/dialog_window.qm")
```

安装翻译文件

```python
# _app 是当前应用的实例
_app.installTranslator(self.trans_main)
_app.installTranslator(self.trans_dialog)
```
