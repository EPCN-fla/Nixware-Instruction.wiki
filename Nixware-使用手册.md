这是Nixware[beta]的中文使用手册，请根据下方目录自行选择内容查看。

# 目录
* [本体使用](#1)

    * [legitbot](#1.1)
    * [ragebot](#1.2)
    * [antihit](#1.3)
    * [visuals](#1.4)
    * [skins](#1.5)
    * [lua](#1.6)
    * [legitbot](#1.7)

* [拓展（Lua）使用](#2)

    * [rage](#2.1)
    * [visuals](#2.2)
    * [misc](#2.3)

* [进阶用法](#3)

# <div id="1">本体使用</div>
官方功能介绍：https://nixware.cc/threads/6026/  
基本知识：绑定键位右键可更改操作模式，有四种模式：**Always on（始终开启）**、**Hold（长按开启）**、**Toggle（切换开启）**、**Force disabled（始终关闭）**；滑条选项可以**按TAB键**输入数值

***

### <div id="1.1">legitbot</div>
![legitbot](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/screenshots/legitbot.png)
* **Globals**

  Enable：开启合法bot，一般绿演使用  
  Attack team：开启友伤，开启后当敌人和队友在同一枪线上时依旧开火  
  Somke check：烟雾检查  
  Flash check：闪光检查  
  Scope check：开镜检查  
  Jump check：跳跃检查  
  Backtracking：回溯，最大时间是400ms，开启后能够射击敌人的回溯，一般绿演开启  
  Current config：当前武器配置，下拉可选择不同武器，独立配置每个武器的参数  

* **Accuracy**

  Smooth：平滑度，范围为 **0.000~50.000**，影响瞄准敌人的速度。部分武器会出现Smooth 2选项，此时Smooth的数值影响武器第一枪的效果，Smooth 2的数值影响第二枪及之后的效果  
  RCS：后坐力控制系统（Recoil Control System）的简称，开启后能够更改后坐力，也即软件协助压枪  
  RCS Pitch：后坐力控制的水平角度，也即X轴，范围为 **0%~50%**，数值越大后坐力效果越不明显  
  RCS Yaw：后坐力控制的垂直角度，也即Y轴，范围为 **0%~50%**，数值越大后坐力效果越不明显  

* **Target**

  FOV：视野角度，范围为 ****0.000~50.000**，只有当处于所设定的范围内legitbot才会工作。部分武器会出现FOV 2选项，此时FOV的数值影响武器第一枪的效果，FOV 2的数值影响第二枪及之后的效果  
  Shot delay：延迟射击，范围为 **0ms~1000ms**，在所设定的时间后进行射击，用于模仿看见敌人后的反应时间  
  Kill delay：延迟击杀，范围为 **0ms~1000ms**，击杀完敌人后在所设定的时间内继续进行射击，用于模仿确认击杀敌人的反应时间  
  Hitboxes：射击部位，一共有五个选项：**Head（头部）**、**Neck（脖子）**、**Pelvis（骨盆）**、**Stomach（腹部）**、**Chest（胸部）**，各个部位的伤害具体可见 **[csgo中的具体伤害计算](https://www.bilibili.com/read/cv3164601/)**

* **Misc**

  Hitchance：命中率，影响射击敌人时的命中概率  
  Auto pistol：自动手枪，只有手枪才有此选项，开启后能够像步枪一样全自动射击  
  Recoil based FOV：根据视野角度调整后坐力，即智能压枪  
  Silent aim：静默自瞄，开启后射击时本地视角不会瞄准敌人  
  Auto fire：自动开火，可绑定键位，默认始终开启，开启后看见敌人自动射击  
  Aim at backtrack：回溯瞄准，有三个选项：**Disabled（关闭）**、**Nearest（距离准星最近的回溯）**、**Last（最后的回溯）**  

***

### <div id="1.2">ragebot</div>
![ragebot](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/screenshots/ragebot.png)
* **Globals**