电机及收放线机构
电动物绞盘要带有**自动排线机构**，自动排线让线排布均匀。自动排线可通过纯机械齿轮实现，可参考水滴轮上的结构设计，也可以单独增加一个电机来驱动减少机械部分。网枪发射的一瞬间速度极快，电机来不及放线，所以需要预留一部分线。
电机的负载大小通过电流值来判断，所以需要设置一定电流的阈值来判断是否过流。在电机额定的扭矩下，设阈值为h,最初电机正转开始收线，若电流值>h则说明拖拽吃力了，此时电机反转放线，放线持续x秒后，又正转尝试收线。
![](https://github.com/ShellAlbert/DroneCatcher/blob/main/Images/8.png)
![](https://github.com/ShellAlbert/DroneCatcher/blob/main/Images/hbridge.png)

