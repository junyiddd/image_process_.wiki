# 【NLM】FAST NON-LOCAL ALGORITHM FOR IMAGE DENOISING

【论文链接】[FAST NON-LOCAL ALGORITHM FOR IMAGE DENOISING](https://ieeexplore.ieee.org/document/5414044)

【abstract】提出了一种基于多尺度的nlm优化算法，借助积分图计算窗口内灰度均值，基于均值过滤掉窗口内一些像素，减少了参与运算的像素

## Methods

### SI 积分图
<img width="486" height="307" alt="image" src="https://github.com/user-attachments/assets/c00eecd6-7120-4cac-8a77-3c5c1aa64806" />

- 借助积分图的概念，可以较快的算出特定region的累积值：

<img width="402" height="98" alt="image" src="https://github.com/user-attachments/assets/fd0e3be3-c6b2-475e-8191-c7a519d3cb08" />

### 基于多尺度方式的邻域对比

<img width="556" height="693" alt="image" src="https://github.com/user-attachments/assets/ad79f575-0af4-4c66-8cd2-bc3054842ea4" />

【key points】
- 原始nlm算法在给邻域内像素赋权重时，是逐像素对比该像素邻域窗口和中心像素邻域窗口的相似性

- 本文的方法是将逐像素邻域窗口相似性对比，替换成该像素和中心像素在多尺度图层上对应位置的灰度值对比

- 在每一个小尺度图上，某像素的值对应的是原始尺寸图上特定大小窗口的均值，如fig2

- 计算公式：

<img width="309" height="60" alt="image" src="https://github.com/user-attachments/assets/a8c3dfda-193d-440b-9828-dbc45bdbe6b3" />

  - w(i,j)是基于两个像素之间的相似性得到的权重：

<img width="470" height="99" alt="image" src="https://github.com/user-attachments/assets/aecd5afe-b801-4228-99b8-90a8008bab2f" />

  - Ilvl (xi , yi )是在lvl层上xi、yi的取值，其代表的是原始图上特定size窗口的均值，基于积分图计算：

<img width="495" height="124" alt="image" src="https://github.com/user-attachments/assets/64bc3a3b-1b43-455b-b9f0-89e36a7246dd" />

<img width="878" height="878" alt="image" src="https://github.com/user-attachments/assets/c3d462bc-15fd-400c-b91d-2942edfcf49a" />

  - glvl是一个高斯权重函数

  - αlvl是一个放缩系数

### 过滤掉邻域内的不相似像素

【key points】
- 通过计算像素间9*9窗口均值的比值来过滤不相似的像素

<img width="565" height="241" alt="image" src="https://github.com/user-attachments/assets/a405ba98-63d9-4876-8459-117c2e802ebf" />

- 通过方差V（lvl-3）、均值I（lvl-3）的比值，判断是否相似

----

# Non-local mean非局部均值滤波

参考：[mp.weixin.qq.com](https://mp.weixin.qq.com/s?__biz=Mzk0NjE2NDcxMw%3D%3D&chksm=c30b0280f47c8b961f28d76ce6901c53acb9c67bd05c2f7fc9acd74a6b8fb80f3dc363d4f7f3&idx=1&mid=2247484422&scene=21&sn=b987722a0de662a51cda519009996021#wechat_redirect)

## 原理

- 非局部均值滤波则使用当前滤波点的邻域块与矩形窗口内其它点的邻域块的相似度来计算权重，相似度越大则权重越大。
<img width="874" height="560" alt="image" src="https://github.com/user-attachments/assets/127a3ec9-8f00-4edf-9f58-cf7813d587e4" />

- 相似度衡量指标：MSE，均方误差
<img width="539" height="87" alt="image" src="https://github.com/user-attachments/assets/7a940f42-02d3-4689-87da-deea1a185a2a"/>

- 其中，邻域窗口相似度可以近似为：
    
- 关键参数：ksize（kernel），ssize（square），一般传入参数为size的一半
<img width="1068" height="775" alt="image" src="https://github.com/user-attachments/assets/ed62bc16-07ea-46b2-879e-95ce26f739f4" />

像素A的滤波值：
<img width="426" height="53" alt="image" src="https://github.com/user-attachments/assets/0f691dd4-153b-4d82-bbca-feecaf1733e8" />

其中w(A,B)为像素B的权重，由A，B邻域相似性决定：
<img width="317" height="165" alt="image" src="https://github.com/user-attachments/assets/b016ab98-3003-4c7a-9bd6-18b792589dcf" />

其中，h为可变参数，越大降噪越好但越模糊，越小越保真。
padding：halfKernelSize + halfSearchSize

<img width="1059" height="966" alt="image" src="https://github.com/user-attachments/assets/360fa818-19c5-4c2b-9e7d-3958df708d68" />

## 优化

### 积分图计算
参考：[mp.weixin.qq.com](https://mp.weixin.qq.com/s?__biz=Mzk0NjE2NDcxMw%3D%3D&chksm=c30b078ef47c8e988f3de1ae36fb7e1334090a8c9d9901372d8003434ea7187bd16f7f27ac71&idx=1&mid=2247483656&scene=21&sn=4f195f185773670dbae9899ebd6d28bd#wechat_redirect)

每个像素点的积分值，就是以图像左上角像素点为左上角顶点，以该像素点为右下角顶点的矩形中包含的所有元素之和。如下图所示，点(x,y)处的积分值为矩形区域中所有像素之和（包括该点）。
<img width="763" height="612" alt="image" src="https://github.com/user-attachments/assets/f18fe257-f748-4133-8a97-2fe4efb80272" />

优化1：实际计算不会每个像元依次计算积分值，可以：

L(x,y) = L(x-1,y) + L(x,y-1) - L(x-1,y-1) + I(x,y)
<img width="763" height="612" alt="image" src="https://github.com/user-attachments/assets/02f3dd39-6c5d-4ded-9bb6-89b46885cd70" />

注意考虑边界问题：
对于第一行：

        I(0,0) = pixel(0,0)，x=0，y=0

        I(x,0) = I(x-1,0) + pixel(x,0)，x>0，y=0

对于第一列：

        I(0,y) = I(0,y-1) + pixel(0,y)，x=0，y>0

优化2：只需要计算I(x,y-1)和点(x,y)所在行的前缀和即可
<img width="1080" height="483" alt="image" src="https://github.com/user-attachments/assets/e60e8f4f-cb66-4f24-9c26-e26b3e52400c" />
<img width="349" height="70" alt="image" src="https://github.com/user-attachments/assets/96028c06-a1aa-4f36-9f34-63f32eb3c7eb" />

优化3：CUDA并行计算

1. 计算行前缀和

2. 计算列前缀和，得到积分图
<img width="841" height="1078" alt="image" src="https://github.com/user-attachments/assets/30be0fe7-4d8a-4389-8b14-206772ed3b95" />

并行计算：
1. 开启m个线程，每个线程分别对应原图像的一行，负责计算该行的前缀和，所有线程并行计算。该步骤计算结束之后，得到了m*n的行前缀和图像。

2. 开启n个线程，每个线程分别对应行前缀和图像的一列，负责计算该列的前缀和，所有线程并行计算。该步骤计算结束之后，则得到m*n的积分图像。

优化4：进一步分块并行计算

在分行、分列的基础上，进一步分块并行运算：

1. 每行数据每4个像元为一组，开启m*(n/4)个线程，每个线程计算每块数据中四个像元的前缀和：
<img width="1040" height="768" alt="image" src="https://github.com/user-attachments/assets/62b3f769-94a2-4d95-978c-443e88074f7b" />

2. 开启m（行）个线程，依次取出每行数据中每块数据的最后一个数据，组成数组，计算前缀和：
<img width="1080" height="763" alt="image" src="https://github.com/user-attachments/assets/2caa0fde-3dc4-4b65-b81c-6f10fea47dde" />

3. 开启m*（n/4 -1）个线程，每行从第二块数据块开始，将每个数据加上前一个数据（最后一个数据除外）
<img width="1022" height="775" alt="image" src="https://github.com/user-attachments/assets/668bfd5b-ffc4-402b-9684-906c6f69d6ea" />

<img width="1022" height="775" alt="image" src="https://github.com/user-attachments/assets/2ae580eb-f5a3-46fe-9766-82c872bca144" />

4. 列同理：
<img width="1080" height="586" alt="image" src="https://github.com/user-attachments/assets/c1d8bbdb-4f9f-4b91-bb3d-e4c4361fd998" />

<img width="1080" height="537" alt="image" src="https://github.com/user-attachments/assets/0af98bfb-616a-4409-944c-7bb8dad15578" />

<img width="1080" height="614" alt="image" src="https://github.com/user-attachments/assets/afc0e026-ac6a-44f1-b827-bba037122eb6" />

## 积分图优化的NLM

### 多尺度NLM
通过对输入图像进行拉普拉斯金字塔拆分（比如三层，分别对应低、中、高频）。逐层地进行nlm滤波处理

  1. 对低频层L进行NLM滤波，滤波后和中频层残差进行重建，得到M
  2. 对中频层M进行NLM滤波，滤波后和高频层残差进行重建，得到H
  3. 最后对H进行NLM滤波得到结果，输出

### 多尺度权重逼近