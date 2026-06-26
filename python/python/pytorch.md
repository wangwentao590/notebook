
import torch
import torch.nn as nn


##### nn. Sequential
`nn.Sequential` 是 PyTorch 中的一个**顺序容器（Sequential Container）**，专门用来快速搭建结构简单的神经网络
```
import torch.nn as nn

model = nn.Sequential(
    nn.Linear(10, 20),
    nn.ReLU(),
    nn.Linear(20, 2)
    nn.ReLU(),
)
```
`nn.Sequential` 的核心本质就是：严格按照你排好的顺序，把这些网络层一个接一个地串联起来。

