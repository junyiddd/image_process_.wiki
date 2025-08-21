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
[图片]

优化1：实际计算不会每个像元依次计算积分值，可以：

L(x,y) = L(x-1,y) + L(x,y-1) - L(x-1,y-1) + I(x,y)
[图片]

注意考虑边界问题：
对于第一行：

        I(0,0) = pixel(0,0)，x=0，y=0

        I(x,0) = I(x-1,0) + pixel(x,0)，x>0，y=0

对于第一列：

        I(0,y) = I(0,y-1) + pixel(0,y)，x=0，y>0

优化2：只需要计算I(x,y-1)和点(x,y)所在行的前缀和即可
[图片]
[图片]

优化3：CUDA并行计算

1. 计算行前缀和

2. 计算列前缀和，得到积分图
[图片]

并行计算：
1. 开启m个线程，每个线程分别对应原图像的一行，负责计算该行的前缀和，所有线程并行计算。该步骤计算结束之后，得到了m*n的行前缀和图像。

2. 开启n个线程，每个线程分别对应行前缀和图像的一列，负责计算该列的前缀和，所有线程并行计算。该步骤计算结束之后，则得到m*n的积分图像。

优化4：进一步分块并行计算

在分行、分列的基础上，进一步分块并行运算：

1. 每行数据每4个像元为一组，开启m*(n/4)个线程，每个线程计算每块数据中四个像元的前缀和：
[图片]

2. 开启m（行）个线程，依次取出每行数据中每块数据的最后一个数据，组成数组，计算前缀和：
[图片]

3. 开启m*（n/4 -1）个线程，每行从第二块数据块开始，将每个数据加上前一个数据（最后一个数据除外）
[图片]
[图片]

4. 列同理：
[图片]
[图片]
[图片]
[降噪模块算法笔记.pdf](https://github.com/user-attachments/files/21911677/default.pdf)
