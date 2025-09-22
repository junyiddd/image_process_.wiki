# 【Guided Filter】Guided Image Filtering

【论文链接】[Guided Image Filtering](https://ieeexplore.ieee.org/document/6319316)

【abstract】提出了一种保边平滑滤波器。具备以下特点：1. 在guidance image的指引下对图像进行滤波，guidance image可以是输入图像本身，也可以是其他图像 2.类似双边滤波器，但对边缘保持效果更好，也不存在梯度反转的问题 3.计算复杂性不会随着kernel size增加而变化

## Methods

### Guided Filter

- 基本的线性变换滤波：

<img width="201" height="72" alt="image" src="https://github.com/user-attachments/assets/27d4c961-d64e-4416-844a-514fcce18d89" />

  1. I：guidance image; p: input image; q: output image; I和p可以相同

  2. Wij是I的函数，与p无关。比如，双边滤波器中权重wij：

<img width="497" height="79" alt="image" src="https://github.com/user-attachments/assets/c8fdc72c-b009-46bc-af11-6bc3a9be95ac" />

### Definition

【key points】

- 基本模型：局部线性模型，输出q是I的线性变换。在以像素k为中心的wk窗口内，模型可表示为：

<img width="278" height="45" alt="image" src="https://github.com/user-attachments/assets/5937d3cd-12fd-44b3-94ba-b264d855a077" />

  - 这个模型可以确保只有I中有边缘，输出才会有边缘：

<img width="108" height="28" alt="image" src="https://github.com/user-attachments/assets/69f3430f-f1ef-41ed-8e11-a43b3ab819d8" />

- 通过最小化代价函数（基本原理是最小化输入p和输出q之间的差异），确定模型系数ak、bk（基于local window的常量系数）：

<img width="422" height="76" alt="image" src="https://github.com/user-attachments/assets/2a9f5bbf-2b02-4d0a-8cd2-ef3cf65bb846" />

<img width="310" height="115" alt="image" src="https://github.com/user-attachments/assets/3b8687a3-fcd7-4c61-b461-b93d27c4dc58" />

<img width="810" height="65" alt="image" src="https://github.com/user-attachments/assets/39c71af6-e7b6-47ef-9bbb-b4ed38f9601e" />

- qi在不同窗口内的计算结果可能不同，一个比较简单的策略是使用平均值：

<img width="628" height="162" alt="image" src="https://github.com/user-attachments/assets/45c7f535-a0a0-4042-abdc-ef0d4b969a89" />

- 最终Wij可以表示为：

<img width="482" height="92" alt="image" src="https://github.com/user-attachments/assets/782aa41f-541e-4867-bb0e-c6af30e1427d" />

--------
[画质算法组-实习答辩-段竣译.pdf](https://github.com/user-attachments/files/22457119/-.-.pdf)

