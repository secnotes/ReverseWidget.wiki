PyQT5 的下载就不用多说了，直接 pip 就可以安装。

```
pip install pyqt5 pyqt5-tools keystone-engine capstone -i https://pypi.tuna.tsinghua.edu.cn/simple/
```
## 配置 PyQT Designer
单击 Pycharm -> Settings -> Tools -> External Tools，新建两个工具

- QT Designer ，用于在 Pycharm 桌面中打开 `.ui` 文件（图形文件）

![1](https://github.com/liyansong2018/ReverseWidget/blob/master/images/pyqt-wiki1.png)

- PyUIC ，用于将 `.ui` 的 QT 界面转换为 python 文件，参数 `$FileName$ -o $FileNameWithoutExtension$.py`

![2](https://github.com/liyansong2018/ReverseWidget/blob/master/images/pyqt-wiki2.png)

## PyQT5 多国语言设置

### 配置 PylUpdate
PylUpdate 用于将需要翻译的内容转换为翻译源文件.ts，PyCharm 配置步骤如下：

单击 Pycharm -> Settings -> Tools -> External Tools，新建

- Name 填 `PylUpdate`
- Program `D:\Program Files\Python39\Scripts\pylupdate5.exe` 绝对路径
- Arguments 填 `$FileName$ -ts $FileNameWithoutExtension$.ts`
- Working directory 填 `$FileDir$`

![3](https://github.com/liyansong2018/ReverseWidget/blob/master/images/pyqt-wiki3.png)

### 配置 Qt语言家
Qt语言家用于进行具体翻译，PyCharm 配置步骤如下：

单击 Pycharm -> Settings -> Tools -> External Tools，新建

- Name 填 QtLinguist
- Program 选 `D:\Program Files\Python39\Lib\site-packages\qt5_applications\Qt\bin\linguist.exe`
- Working directory 填 `$ProjectFileDir$`

![4](https://github.com/liyansong2018/ReverseWidget/blob/master/images/pyqt-wiki4.png)