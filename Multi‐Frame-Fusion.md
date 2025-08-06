# 【Multi-Frame Fusion】Multi-frame image denoising and stabilization

【论文链接】[Multi-frame image denoising and stabilization](https://ieeexplore.ieee.org/document/7080290)

【相关文章】[zhuanlan.zhihu.com](https://zhuanlan.zhihu.com/p/495897164)

【abstract】提出了融合多帧相似块的方法进行图像增强/复原。通过多帧短曝光影像间的对齐、融合实现防抖/降噪。

## Methods

【key points】

- 基本模型：
<img width="222" height="49" alt="image" src="https://github.com/user-attachments/assets/a7cabc67-acaa-4595-9fa7-444c5b0c06aa" />

X代表[x,y]像素坐标，gk表示拍摄的第K帧影像，nk代表零均值加性噪声，fk代表场景的真实影像
<img width="602" height="604" alt="image" src="https://github.com/user-attachments/assets/e1ce81ea-8142-435e-992f-60b633b461de" />

- gr代表参考帧，将参考帧gr进行非重叠块的划分（块大小：B*B），每块通过加权平均所有其他帧对应块进行复原/增强
<img width="469" height="46" alt="image" src="https://github.com/user-attachments/assets/3c6790c2-8ae7-40d7-8647-a720a845f2fb" />

- $$X_x^B$$代表以像素x为中心的B*B子块像素子集；$$g(X_x^B)$$为$$B^2*1$$大小的列向量，代表图像g中位于块$$X_x^B$$中的所有像元值
- 逐块对图像进行计算，复原图像：
<img width="472" height="74" alt="image" src="https://github.com/user-attachments/assets/81e2e315-2a20-462e-bdf1-2159305eda90" />
<img width="569" height="190" alt="image" src="https://github.com/user-attachments/assets/b06ffb17-29aa-4216-8eaf-7f55934bf467" />

- 在其他帧（gk）上以像元x为中心的S邻域内，遍历像元y，将以像元y为中心的B*B子块内的像元通过加权平均赋值给参考帧以像元x为中心的B*B子块，权重计算如下：
<img width="466" height="91" alt="image" src="https://github.com/user-attachments/assets/d34c8b9d-ca87-4cee-a0b2-7fa8ddae3c3b" />

<img width="565" height="110" alt="image" src="https://github.com/user-attachments/assets/87cd8e8c-2443-49ad-9f09-88b42a54f32f" />

<img width="561" height="105" alt="image" src="https://github.com/user-attachments/assets/cc6b3775-d31c-4599-bde5-62457e596c3c" />

<img width="245" height="63" alt="image" src="https://github.com/user-attachments/assets/985df355-42e0-41ca-b863-475e158d30d5" />

- 其中函数$$\rho(u)$$：当|u|>$$\sigma_r,_k$$ 时，取值u**2，否则取值为0
- 这里计算dist时，用的块大小是Q * Q，其中Q>=B，为包含B * B块在内的outer-block

## 思考
1. 感觉有点类似Non-local mean算法，只不过NLM是在同一帧影像上进行操作，这个算法是以参考帧某一位置的B * B块为基准，在其它帧上相同位置像元的一定邻域内（searching range）进行遍历B * B子块，对比相似度，确定其它帧对应块的融合权重

2. 这里并没有显式地对帧与帧之间进行对齐，对齐操作隐含在遍历其它帧同位置像元邻域内其他块时，通过相似度来确定该块是否对应为参考帧上的块，越相似融合权重越大，从而避免帧与帧之间的错位引起融合鬼影

3. 没有精确地对帧与帧之间进行全局配准，因此只能忍受一定程度的错位