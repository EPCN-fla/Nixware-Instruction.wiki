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

<h1 id="1">本体使用</h1>
官方功能介绍：https://nixware.cc/threads/6026/  
基本知识：绑定键位右键可更改操作模式，有四种模式：**Always on（始终开启）**、**Hold（长按开启）**、**Toggle（切换开启）**、**Force disabled（始终关闭）**；滑条选项可以**按TAB键**输入数值

***

<h3 id="1.1">legitbot</h3>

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
  RCS Pitch：后坐力控制的垂直角度，也即X轴，范围为 **0%~50%**，数值越大后坐力效果越不明显  
  RCS Yaw：后坐力控制的水平角度，也即Y轴，范围为 **0%~50%**，数值越大后坐力效果越不明显  

* **Target**

  FOV：视野角度，范围为 **0.000~50.000**，只有当处于所设定的范围内legitbot才会工作。部分武器会出现FOV 2选项，此时FOV的数值影响武器第一枪的效果，FOV 2的数值影响第二枪及之后的效果  
  Shot delay：延迟射击，范围为 **0ms~1000ms**，在所设定的时间后进行射击，用于模仿看见敌人后的反应时间  
  Kill delay：延迟击杀，范围为 **0ms~1000ms**，击杀完敌人后在所设定的时间内继续进行射击，用于模仿确认击杀敌人的反应时间  
  Hitboxes：射击部位，一共有五个选项：**Head（头部）**、**Neck（脖子）**、**Pelvis（骨盆）**、**Stomach（腹部）**、**Chest（胸部）**，各个部位的伤害具体可见 **[csgo中的具体伤害计算](https://www.bilibili.com/read/cv3164601/)**

* **Misc**

  Hitchance：命中率，影响射击敌人时的命中概率  
  Auto pistol：自动手枪，只有手枪才有此选项，开启后能够像步枪一样全自动射击  
  Recoil based FOV：根据视野角度调整后坐力，即智能压枪  
  Silent aim：静默瞄准，开启后射击时本地视角不会瞄准敌人  
  Auto fire：自动开火，可绑定键位，默认始终开启，开启后看见敌人自动射击  
  Aim at backtrack：回溯瞄准，有三个选项：**Disabled（关闭）**、**Nearest（距离准星最近的回溯）**、**Last（最后的回溯）**  

***

<h3 id="1.2">ragebot</h3>

![ragebot](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/screenshots/ragebot.png)

基本原理：http://www.kanliuxing.com/thread-18228-1-1.html
* **Globals**

  Enable：开启暴力bot，可以绑定键位，默认始终开启。开启后全自动开枪，无后坐力，怎么暴力怎么来，一般在semirage和hvh中使用  
  Penetrate walls：穿墙，开启后会穿透墙体射击敌人，一般semirage关闭，hvh开启  
  Silent aim：静默瞄准，开启后射击时本地视角不会瞄准敌人，一般hvh开启  
  Desync correction：假身修正，也即俗称的解析器，会计算敌人的假身情况对真身进行射击。一般来说解析器是衡量一个cheat好坏的标准，**但是请记住IQ > ALL，解析器不能代表一个cheat的所有**  
  FOV：视野角度，范围为 **0.000~180.000**，只有当处于所设定的范围内ragebot才会工作。一般semirage数值较低，hvh直接拉到最大
  Active exploit：开启漏洞，开启后会利用tickrate系统的bug来实现一些非常规操作。目前有且仅有两种模式：**Double tap（DT 双发）** 和 **Hide shots（HS 不抬头）**。当开启DT时，能够在1 tick时间内射出两发子弹，变相加快开枪速度。但是由于扩散的存在，会对准确率有一定的影响。对于单发武器如SSG 08和AWP，DT效果会变成射出一发子弹后teleport（闪现），因此配合autopeek功能可以快速击杀敌人，并有可能不掉血（取决于对手的开枪速度）。还有很重要的一点就是DT需要**recharge（充能）**，并且会**禁用fakelag**（使得fakelag在0 ~ 2范围内波动）。DT可以在官方服务器中使用，但是更多的是用于hvh服务器中。当开启HS时，能够取消on shot（抬头）状态，从而使得当你开枪时不会被敌人抓抬头，大大减少被爆头的几率，但是开启后开枪速度会稍稍减慢，并且同样的会**禁用fakelag**（使得fakelag在0 ~ 2范围内波动）。**DT和HS不能同时开启。**  
  Current config：当前武器配置，下拉可选择不同武器，独立配置每个武器的参数  

* **Accuracy**

  Hitchance：命中率，范围为 **0%~100%**，影响射击敌人时的命中概率  
  Auto stop：自动急停，用于减小扩散，增加命中率  
  Auto scope：自动开镜，只有拥有瞄准镜的武器有此选项，用于减小扩散，增加命中率  

* **Target**

  Hitscan：射击部位，一共有六个选项：**Head（头部）**、**Pelvis（骨盆）**、**Stomach（腹部）**、**Chest（胸部）**、**Legs（腿部）**、**Foot（脚部）**，各个部位的伤害具体可见 **[csgo中的具体伤害计算](https://www.bilibili.com/read/cv3164601/)**
  Min damage：最低伤害，影响射击时造成的伤害和开枪速度  
  Safe points：安全部位，一共有三个选项：**Default（默认）**、**Prefer（偏向于）**、**Force（强制）**，优先级从小到大  
  Max misses：最大空枪数，影响开枪速度  
  Head point scale：头部多点边缘，影响开枪优先射击的部位  
  Body point scale：身体多点边缘，影响开枪优先射击的部位  

***

<h3 id="1.3">antihit</h3>

![antihit](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/screenshots/antihit.png)
* **Fakelag**

  Enable：开启假卡，开启时敌人会看见你几帧几帧移动，用于防止敌人攻击  
  Disable while：选择什么时候关闭假卡，有且只有一个选项：**Standing（站立时）**  
  Limit：假卡最大tick，范围为 **0~14**，在官方服务器中大于6 tick时会回弹  
  Triggers：其它触发情况，有两个选项：**On peek（在peek时）**、**In air（在空中）**  
  Trigger limit：在其它触发情况下假卡的最大tick，范围为 **0~14**  

* **Fake angles**

  Enable：开启假身，开启后能够利用漏洞使得敌人只能看到你的假身模型，防止真身被击中  
  Pitch：假身垂直角度，也即X轴，一共有三个选项：**Down（向下）**、**Zero（水平）**、**Up（向上）**  
  Base yaw：假身水平角度，也即Y轴，一共有三个选项：**Backwards（背对）**、**Left（朝左）**、**Right（朝右）**，能够进行藏头（将头的位置设置在墙体的后面来防止爆头）  
  At targets：对准目标，开启后假身会对准敌人所在的方向，防止视野外敌人轻松攻击头部  
  Desync length：假身距离，影响假身分离距离，不同距离效果不同  
  Switch desync side：切换假身方向，可绑定按键，默认切换开启  

* **Extra**

  Jittermove：抖动移动，开启后在移动时身体会抖动，防止被爆头  
  Fakeduck：假蹲，可绑定键位，默认按住开启。开启后会开启fakelag并快速蹲下站起，使得自己以蹲下的姿态实现站立的射击范围，多用于高低差防止爆头  
  Autopeek：自动peek，可绑定键位，默认按住开启。开启后开枪会快速回到初始的位置，多用于SSG 08和AWP，并配合DT使用  
  Slowwalk：慢走，俗称假走，开启后能够缓慢行走，配合假身jitter更好地防止被爆头  
  Slowwalk speed：慢走速度，范围为 **0%~100%**，调节慢走时的速度  
  Leg movement：腿部动作，有两个选项：**Never Slide（从不滑步）**、**Always Slide（始终滑步）**。多配合static leg（固定腿）拓展使用，防止在peek时敌人先打脚  

