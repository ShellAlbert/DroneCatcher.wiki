电机及收放线机构
电动物绞盘要带有**自动排线机构**，自动排线让线排布均匀。自动排线可通过纯机械齿轮实现，可参考水滴轮上的结构设计，也可以单独增加一个电机来驱动减少机械部分。网枪发射的一瞬间速度极快，电机来不及放线，所以需要预留一部分线。
电机的负载大小通过电流值来判断，所以需要设置一定电流的阈值来判断是否过流。在电机额定的扭矩下，设阈值为h,最初电机正转开始收线，若电流值>h则说明拖拽吃力了，此时电机反转放线，放线持续x秒后，又正转尝试收线。
![](https://github.com/ShellAlbert/DroneCatcher/blob/main/Images/8.png)
![](https://github.com/ShellAlbert/DroneCatcher/blob/main/Images/hbridge.png)

电机控制方法   
PWM1/PWM2始终输出，控制功率驱动电路的SD(ShutDown)信号来开启或切断。   

控制指令
Sync1 Sync2 Command DataLen    Data      CRC32  
5a     a5     01       04    xxxxxxxx  xxxxxxxx  

Command List  
0.00:Stop motor immediately.    
立刻无条件停止电机。    
//5a a5 00 04 00 00 00 00 00 00 00 00    
1.01:Manual motor rotate control.TIM17 timeout to stop.  
手动控制模式下，转动量由TIM17溢出中断时长控制，可调大可调小。   
//5a a5 01 04 00 00 00 01 00 00 00 00:manual move clockwise.   
//5a a5 01 04 00 00 00 02 00 00 00 00:manual move anti-clockwise.   
2.02:Auto motor rotate control.No Stop!   
自动控制模式下，电机始终正转或反转，直到收机停止指令或超过电流阈值。   
电机正转收线，当电流值超过预设阈值时，电机反转放线N秒后，再次正转收线，如此往复。   
//5a a5 02 04 00 00 00 01 00 00 00 00:auto move clockwise.   
//5a a5 02 04 00 00 00 02 00 00 00 00:auto move anti-clockwise.   


