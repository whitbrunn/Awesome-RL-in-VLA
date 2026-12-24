# URA: Universal Real-World Adaptation for Humanoid Motion Tracking in Minutes

# 1 How it Works: the MoT network

## 1.1 Three roles in MoT

Three roles,
- context
- world model
- action

Their network structure according to Appendix A,

<p align="center">
  <img src="images/three_roles_network.png" alt="recap in sop" width="700"/>
</p>


And their relationships between tokens is,
<p align="center">
  <img src="images/three_roles.png" alt="recap in sop" width="700"/>
</p>


## 1.2 How the three roles interact

重新排列Figure 2(a)的Attention Mask如下，
<p align="center">
  <img src="images/attention_mask_reorganized.png" alt="recap in sop" width="700"/>
</p>

可以看到，

- Context Role

    - 只在内部进行 Attention

    - 它无法读取 Action Role 和 World-Model Role 的信息，因此其前向特征可以独立计算

- World-Model Role


    - 可以读取完整的 Context 信息以及自身允许访问的 Token

    - 它可以利用历史信息辨识当前动力学特性，进而预测状态转移

- Action Role

    - 在 Context Role 中读取近期历史

    - 它无法直接读取 World Model 的内部特征

这样在实际部署 Actor 时，可以移除 World-Model Role 和不需要的历史 Token。原文也明确将脱离 World Model 独立运行作为这一设计的目标


