# ✊ 石头剪刀布手势识别 - 项目 README

## 项目简介
本项目使用 TensorFlow/Keras 构建卷积神经网络（CNN），对石头剪刀布手势图像进行分类识别，数据集包含不同种族、年龄和性别的手势图片。

## 项目步骤

### 第一步：下载数据集
首先运行数据集下载代码，程序会自动从 Google 云存储下载训练集 `rps.zip` 和测试集 `rps-test-set.zip` 到 `D:/mldownload` 目录。下载完成后会显示文件大小和保存路径。

<img width="1117" height="773" alt="image" src="https://github.com/user-attachments/assets/1f8c16cb-f620-4510-ac0d-241ac5bfd6ae" />
<img width="762" height="412" alt="image" src="https://github.com/user-attachments/assets/ffa55015-c65d-4842-8f5a-2b037dd1cb1c" />


### 第二步：解压数据集
运行解压代码，将下载的 zip 文件解压到同一目录。解压成功后会显示 `Extracted` 信息。

<img width="1152" height="396" alt="image" src="https://github.com/user-attachments/assets/ebe0d018-9280-4c12-976c-ded9f7794bd0" />


### 第三步：查看数据集信息
运行数据集检测代码，程序会统计训练集中石头、布、剪刀三个类别的图片数量，每个类别应有 840 张图片，总计 2520 张，并打印各文件名的前 10 个示例。

<img width="1137" height="565" alt="image" src="https://github.com/user-attachments/assets/cec18909-1e15-4fc9-a6dd-75f16b869d8e" />

### 第四步：预览数据集图片
运行图片预览代码，程序会显示 6 张示例图片，其中包括 2 张石头手势、2 张布手势和 2 张剪刀手势。

<img width="1111" height="672" alt="image" src="https://github.com/user-attachments/assets/02679e07-cddd-4ec5-9df1-61688ed808e9" />


### 第五步：调用TensorFlow的keras进行数据模型 的训练和评估。Keras是开源人工神经网络库，TensorFlow集成了keras的调用接口，可以方便的使用。
运行训练代码，设置训练 25 个轮次，每个轮次 20 步，验证集 3 步。训练过程中会显示每个轮次的损失值和准确率。

<img width="1090" height="536" alt="image" src="https://github.com/user-attachments/assets/fb168b67-3500-42ca-88f6-c82ffd72c9c5" />

<img width="1111" height="820" alt="image" src="https://github.com/user-attachments/assets/ddab8031-079a-447f-a211-a02ce66c7f3c" />




### 第六步：绘制训练曲线
运行可视化代码，绘制训练集和验证集的准确率曲线（红色为训练准确率，蓝色为验证准确率）以及损失曲线（红色为训练损失，蓝色为验证损失）。

<img width="1128" height="752" alt="image" src="https://github.com/user-attachments/assets/f28736e7-610f-4cd9-80c9-be2299a038b6" />
