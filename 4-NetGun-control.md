# direction control
使用2个电机，分别实现Left-Right和Up-Down两个自由度的调整，拟采用两个RS485接口的RMD-S-2408。
光毓机电（上海）有限公司 http://en.gyems.cn/ 

![](https://github.com/ShellAlbert/DroneCatcher/blob/main/Images/5.png)

Reference document: 
《RMD-S 伺服电机用户手册 Rev 1.0.pdf》
《RMD电机RS485协议说明 V1.7.pdf》
RS485协议中有几条命令可以实现单圈/多圈角度控制。
* 0xA5 单圈位置闭环
  单圈角度，顺时针/逆时针，数值0 ~ 35999，分辨率为0.01degree/LSB， 故实际角度为 (0 ~ 35999)*0.01degree/LSB=0°~359.99°
* 0xA6 单圈位置闭环(带限速)
  增加了速度限制字段，uin32_t类型，分辨率为0.01dps/LSB,即36000*0.01dps/LSB=360dps. 
* 0xA7 增量位置闭环
  Int32_t，分辨率0.01degree/LSB，即36000=36000*0.01degree/LSB=360°
 -18000=-18000*0.01degree/LSB=-180°电机转动方向由符号决定
* 0xA8 增量位置闭环(带限速)
  增加限速字段，uint32_t，分辨率0.01dps/LSB, 即36000*0.01dps/LSB=360dps.



# trigger control
使用传统手动扳机网枪作为搭载，更换方便。
方法一：系统拟采用电动推杆来触发扳机，向外发射捕捉网，只需要集成一只电动推杆，另一侧配支撑机构，通过编码器来限定推杆伸出长度。

https://detail.tmall.com/item.htm?spm=a230r.1.14.8.19df73ebNfSQte&id=44647863739&ns=1&abbucket=18&skuId=99184952211
![](https://github.com/ShellAlbert/DroneCatcher/blob/main/Images/6.png)

方法二：采用舵机来实现触发。
https://item.taobao.com/item.htm?spm=a230r.1.14.175.5d9d7ffcZnqDLR&id=583942389297&ns=1&abbucket=18#detail 

![](https://github.com/ShellAlbert/DroneCatcher/blob/main/Images/7.png)