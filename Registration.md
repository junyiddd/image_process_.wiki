# 【Optical Flow】Fast Optical Flow Using Dense Inverse Search

【论文链接】[link.springer.com](https://link.springer.com/chapter/10.1007/978-3-319-46493-0_29)

【abstract】提出了一种时间复杂度低、准确性高的稠密光流计算方法，包含三个部分：（1）邻域块的逆搜索匹配（2）稠密错位场（3）可变微调

## Methods

### 邻域匹配逆搜索

【key points】

- 利用梯度下降法寻找待匹配图上的最佳子窗口，通过最小化参考图与待匹配图的平方差决定U(u,v)

<img width="631" height="65" alt="image" src="https://github.com/user-attachments/assets/0bba7c57-0c35-465e-aff2-a0abd574b0e4" />

- 利用逆LK法求解上面这个最优化问题，通过两步进行迭代求解（直至收敛或达到迭代次数）：

  - 第一步：通过最小化（2）式决定一个Δu
  - 第二步：更新 u <— u+Δu

<img width="664" height="50" alt="image" src="https://github.com/user-attachments/assets/fa62d85a-b992-43f0-9826-b887671fb6db" />

  - 逆LK法最小化目标函数：

<img width="326" height="36" alt="image" src="https://github.com/user-attachments/assets/3b608b27-4205-4b21-a4a7-a3c92c44f50c" />

- 为了让算法对照明变化更鲁棒，作者对每一个邻域块做了平均归一化（mean-normalize）

- 通常“由粗到细”的多尺度方法被用来避免陷入局部最优解、求解更大的偏移、确保更快收敛

### 基于多尺度的快速光流原因

【key points】

- 通过计算中间dense flow并每一层初始化邻域块替代逐块匹配

- 由粗到细，每一层包含五步，每次迭代s得到一个dense flow Us

<img width="816" height="259" alt="image" src="https://github.com/user-attachments/assets/e46a619f-6be6-4ba7-828f-e83c887d6fd1" />

  1. 创建均一网格（邻域块）。Ns由一个θ参数决定，θ∈[0,1)。θ=0意味着邻域块之间没有重叠；θ接近1意味着稠密网格，每个像素为中心都会有一个邻域块

  2. 初始化偏移值。第一层（顶层、最粗层）初始化所有邻域块为0，其他层由上一层初始化

<img width="278" height="35" alt="image" src="https://github.com/user-attachments/assets/2c6d8822-dcac-47df-82f1-6481ca77584c" />

  3. 计算每一邻域块的偏移量

  4. 对于偏移量超过邻域块size的邻域块，重置为初始化值。计算稠密光流场Us。

<img width="387" height="34" alt="image" src="https://github.com/user-attachments/assets/b8203220-f152-4d6b-8e08-e950102f4c02" />

<img width="627" height="95" alt="image" src="https://github.com/user-attachments/assets/981aa71e-8611-417d-ad67-cdd4c6a2bd57" />

<img width="810" height="116" alt="image" src="https://github.com/user-attachments/assets/5cc18279-6ed9-4937-8689-7e9983929a94" />

  5. Us后处理。详见后。

### Fast variational refinement

<img width="493" height="69" alt="image" src="https://github.com/user-attachments/assets/afe0ac93-19b4-4c7a-8f1f-42ee5c902212" />

----------------
# 【Optical Flow】Lucas-Kanade 20 Years On: A Unifying Framework

【论文链接】[Lucas-Kanade 20 Years On: A Unifying Framework - International Journal of Computer Vision](https://link.springer.com/article/10.1023/B:VISI.0000011205.11775.fd)

## Lucas-Kanade

对齐模板图像T和输入影像I，通常T和I为子窗口，warp可以表示如下：

<img width="268" height="76" alt="image" src="https://github.com/user-attachments/assets/b800d66e-14de-449c-a858-d05dcceb6485" />

P（p1, p2）对应的就是光流，简单来说就是偏移量dx、dy

1. 目标：最小化模板与输入图像warp之后差值的平方

I(W(x;p))的取值需要内插，因为偏移量p可能并不是整数

<img width="280" height="61" alt="image" src="https://github.com/user-attachments/assets/baf6939c-4d58-42f1-8a52-5b1538210581" />

LK法最小化上式的思路: 先假定一个p，通过迭代Δp，直到p收敛或小于某个设定阈值

<img width="892" height="148" alt="image" src="https://github.com/user-attachments/assets/daf96368-4b89-4a48-a332-fd39885511bd" />

<img width="611" height="377" alt="image" src="https://github.com/user-attachments/assets/8bb494cc-a8b3-44c6-99e4-e924cf29cd8e" />

## Inverse Compositional Image Alignment

逆向光流