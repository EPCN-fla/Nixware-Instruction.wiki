这是Nixware[beta]的中文使用手册，请根据下方目录自行选择内容查看。  
当前适用版本：**v2021.8.1**

# 目录
* [本体使用](#1)

    * [legitbot](#1.1)
    * [ragebot](#1.2)
    * [antihit](#1.3)
    * [visuals](#1.4)
    * [skins](#1.5)
    * [lua](#1.6)
    * [misc](#1.7)

* [拓展（Lua）使用](#2)

    * [libs](#2.1)
    * [rage](#2.2)
    * [visuals](#2.3)
    * [misc](#2.4)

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
  Smoke check：烟雾检查  
  Flash check：闪光检查  
  Scope check：开镜检查  
  Jump check：跳跃检查  
  Backtracking：回溯，最大时间是400ms，开启后能够射击敌人的回溯，一般绿演开启  
  Current config：当前武器配置，下拉可选择不同武器，独立配置每个武器的参数  

* **Accuracy**

  Smooth：平滑度，范围为 **0.000~50.000**，影响瞄准敌人的速度。部分武器会出现Smooth 2选项，此时Smooth的数值影响武器第一枪的效果，Smooth 2的数值影响第二枪及之后的效果  
  RCS：后坐力控制系统（Recoil Control System）的简称，开启后能够更改后坐力，也即软件协助压枪  
  RCS Pitch：后坐力控制的垂直角度，也即绕X轴，范围为 **0%~50%**，数值越大后坐力效果越不明显  
  RCS Yaw：后坐力控制的水平角度，也即绕Y轴，范围为 **0%~50%**，数值越大后坐力效果越不明显  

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
  Pitch：假身垂直角度，也即绕X轴，一共有三个选项：**Down（向下）**、**Zero（水平）**、**Up（向上）**  
  Base yaw：假身水平角度，也即绕Y轴，一共有三个选项：**Backwards（背对）**、**Left（朝左）**、**Right（朝右）**，能够进行藏头（将头的位置设置在墙体的后面来防止爆头）  
  At targets：对准目标，开启后假身会对准敌人所在的方向，防止视野外敌人轻松攻击头部  
  Desync length：假身距离，影响假身分离距离，不同距离效果不同  
  Switch desync side：切换假身方向，可绑定按键，默认切换开启  

* **Extra**

  Jittermove：抖动移动，开启后在移动时身体会抖动，防止被爆头  
  Fakeduck：假蹲，可绑定键位，默认按住开启。开启后会开启fakelag并快速蹲下站起，使得自己以蹲下的姿态实现站立的射击范围，多用于高低差防止爆头。**注意开启假蹲后无法使用DT/HS**    
  Autopeek：自动peek，可绑定键位，默认按住开启。开启后开枪会快速回到初始的位置，多用于SSG 08和AWP，并配合DT使用  
  Slowwalk：慢走，俗称假走，开启后能够缓慢行走，配合假身jitter更好地防止被爆头  
  Slowwalk speed：慢走速度，范围为 **0%~100%**，调节慢走时的速度  
  Leg movement：腿部动作，有两个选项：**Never Slide（从不滑步）**、**Always Slide（始终滑步）**。多配合static leg（固定腿）拓展使用，防止在peek时敌人先打脚  

***

<h3 id="1.4">visuals</h3>

![visuals](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/screenshots/visuals.png)
* **ESP**

  Enable：开启透视  
  Box：显示框框  
  Name：显示名字  
  Weapon name：显示武器名字  
  Weapon icon：显示武器图标  
  Ammo：显示弹药  
  Health：显示生命值  
  Skeleton：显示骨骼  
  Hit skeleton：显示击中骨骼  
  History skeleton：显示回溯骨骼  
  Multipoints：显示边缘  
  Armor：显示护甲值  
  Sound：显示声音  
  Glow：模型发光  
  Flags：敌人状态  
  Arrows：显示箭头  
  Size：显示大小  
  Distance：显示距离  
  Time in dormant：透视休眠时间  
  Use server sounds：使用服务器声音  

* **Colored models**

  Enable：开启模型上色  
  Behind wall：墙后模型颜色  
  Material：上色类型  
  Ragdoll chams：布偶上色，此处布偶是指布偶模型，与身体部位有关  
  Disable model occlusion：关闭模型阻挡，开启后不显示墙体后的模型  

* **Misc**

  Watermark：开启水印  
  OBS bypass：绕过OBS  
  Spectators：开启观众  
  Force crosshair：强制准星  
  Draw aimbot FOV：绘制准星范围  
  Penetration crosshair：穿墙准星  
  Grenade prediction：手雷轨迹预测  
  Thirdperson：第三人称视角  
  Force thirdperson：强制第三人称视角  
  Nightmode：夜晚视觉  
  Hitmarker：击中标记  
  Hit sound：击中音效  
  Kill sound：击杀音效  
  No scope：消除开镜黑边，有两个选项：**Stalic（静态）**、**Dynamic（动态）**  
  Removals：屏蔽内容  

***

<h3 id="1.5">skins</h3>

![skins](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/screenshots/skins.png)
* **Skinchanger**

  Knife/Gloves/Weapons：刀/手套/武器皮肤修改  
  Model：对应模型  
  Wear：磨损，范围为 **0.001~1.000**  
  Seed：模板，范围为 **0~1000**  
  StatTrak：击杀计数器，范围为 **-1~999999**  
  点击Apply应用

* **Knife/Gloves/Weapons paintkit**

  由于数目过大，皮肤中英文对应请自行百度，寻找想要的模板请善用搜索功能

* **Extra**

  Agent CT：警方干员模型  
  Agent T：匪方干员模型  
  Override view FOV：第一人称视野，范围为 **0.000~150.000**  
  Aspect ratio：屏幕拉伸，范围为 **0.000~5.000**  
  Viewmodel editor：手臂模型修改  
  Viewmodel X：手臂X轴，范围为 **-20.000~20.000**  
  Viewmodel Y：手臂Y轴，范围为 **-20.000~20.000**  
  Viewmodel Z：手臂Z轴，范围为 **-20.000~20.000**  
  Viewmodel roll：手臂旋转，范围为 **-180.000~180.000**  
  Viewmodel FOV：手臂视野，范围为 **0.000~180.000**  

***

<h3 id="1.6">lua</h3>

![lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/screenshots/lua.png)

* **Scripts/Scripts items**

  详见[拓展（Lua）使用](#2)

* **Action**

  Load script：加载脚本  
  Reload all：重新加载所有脚本  
  Unload all：卸载所有脚本  
  Refresh：刷新脚本列表  

***

<h3 id="1.7">misc</h3>

![misc](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/screenshots/misc.png)
* **Movement**

  Bunnyhop：自动连跳，俗称bhop  
  Autostrafer：自动加速，开启后在空中自动加速  
  Fast stop：快速急停  
  Fast duck：快速下蹲，利用漏洞消除蹲伏耐力  
  Jump bug：跳跃漏洞，可绑定键位，默认始终开启  
  Edge jump：边缘跳跃，可绑定键位，默认始终开启  

* **Miscellaneous**

  Clantag：组名  
  Unlock hidden convars：解锁隐藏convars  
  Unlock hidden convars：解锁作弊convars  
  Unlock inventory access：解锁库存切换  
  Show MM ranks：显示官匹段位  
  Show enemy money：显示敌人金钱  
  Auto accept：自动接受比赛  
  Overwatch revealer：监管显示双方信息  
  Remove severside ads：移除服务器广告  
  Antidll bypass：反DLL绕过VAC  
  Ping spike：假延迟

* **Settings**

  Load/Save/Refresh：加载/保存/刷新cfg  
  New config name：新cfg名称  
  Create and save：创建并保存  
  Unload cheat：卸载作弊

<h1 id="2">拓展（Lua）使用</h1>

***

## 依赖库

**Libraries（依赖库）存放目录：~\Counter-Strike Global Offensive\lua**

<h3 id="2.1">libs</h3>

* [AdvancedAPI.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/AdvancedAPI.lua)  
  论坛地址：已下架  
  简要说明：增强API lua，部分lua需搭配此lua使用。

* [database.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/database.lua)  
  论坛地址：https://nixware.cc/threads/13964/  
  简要说明：和json.lua一同工作，将两者放于~\Counter-Strike Global Offensive\lua文件夹下，并在C:\nixware\目录下新建database文件夹。

* [ffi_helper.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/ffi_helper.lua)  
  论坛地址：https://nixware.cc/threads/11455/  
  简要说明：很强大的helper lua，很多lua需要搭配此lua使用。

* [json.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/json.lua)  
  论坛地址：https://nixware.cc/threads/13964/  
  简要说明：和database.lua一同工作，将两者放于~\Counter-Strike Global Offensive\lua文件夹下，并在C:\nixware\目录下新建database文件夹。

* [nixfications](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/nixfications.lua)  
  论坛地址：https://nixware.cc/threads/15589/  
  简要说明：advanced_logs.lua需搭配此lua使用。

* [panorama.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/panorama.lua)  
  论坛地址：https://nixware.cc/threads/11456/  
  简要说明：需要ffi_helper.lua，大部分界面修改lua需要搭配此lua使用。

* [timers.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/timers.lua)  
  论坛地址：https://nixware.cc/threads/7591/  
  简要说明：没太大用，少部分lua会搭配此lua使用。

* [init.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/http/init.lua)  
  论坛地址：https://nixware.cc/threads/15334/  
  简要说明：https依赖lua的一个，需搭配luajit-curl.lua一同使用，涉及到https的lua需要搭配这两个lua使用。

* [luajit-curl.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/http/luajit-curl.lua)  
  论坛地址：https://nixware.cc/threads/15334/  
  简要说明：https依赖lua的另一个，需搭配init.lua一同使用，涉及到https的lua需要搭配这两个lua使用。  
  **安装方法：将init.lua和luajit-curl.lua放置于~\Counter-Strike Global Offensive\lua\http文件夹中，没有则新建一个。之后下载[Curl for windows](https://curl.se/windows/)的32位版本，解压后将bin文件夹下的libcurl.dll复制到C:\Windows\SysWOW64下，至此安装结束。**

***

## 脚本

**Scripts（脚本）存放目录：~\Counter-Strike Global Offensive\nix\scripts**  
**字体安装方法：右键选择 *为所有用户安装***

<h3 id="2.2">lua for rage</h3>

* [AA v1.2.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/AA%20v1.2.lua)  
  论坛地址：https://nixware.cc/threads/14517/  
  脚本状态：最后更新于2021.4.5，公开源码  
  简要介绍：一个比较简易的AA lua，提供了fakelag，lowdelta功能，相较本体功能稍多一些，但由于其他AA lua的存在，使用这个不一定是最明智的选择。

* [AntiAim Script.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/AntiAim%20Script.lua)  
  论坛地址：https://nixware.cc/threads/15307/  
  脚本状态：最后更新于2021.2.27，非公开源码  
  简要介绍：一个比较强大的AA lua，提供多种desync类型，以及假身指示器。但是作者被ban了，源码也未公布，无法更新，部分地图会导致游戏崩溃，目前在等待修复前不建议使用。
  
* [Antihit.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/Antihit.lua)  
  论坛地址：https://nixware.cc/threads/16435/  
  脚本状态：论坛版本最后更新于2021.7.8；仓库版本最后更新于2021.7.28，公开源码  
  简要介绍：另一个比较强大的AA lua，同样提供多种desync类型，以及假身指示器，并且更新快，公开源码方便修改或者增加功能。本仓库的Antihit.lua增加了Zero pitch onpeek功能，只要将按键绑定成autopeek相同的按键，当peek时会直立身体，实现更快的开枪和防止peek时被击中背部，**强烈推荐**。

* [DT Helper.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/DT%20Helper.lua)  
  论坛地址：https://nixware.cc/threads/15098/  
  脚本状态：最后更新于2021.2.21，公开源码  
  简要介绍：一个DT功能拓展的lua，能够修改在DT/HS/FD状态下枪械的命中率，命中部位，安全点，边缘数值，不错的拓展lua。

* [DelCordPub3.0fix.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/DelCordPub3.0fix.lua)  
  论坛地址：https://nixware.cc/threads/13986/  
  脚本状态：作者最近准备更新，日期未知，非公开源码  
  简要介绍：基本上说得上是nixware[beta]功能最多的**免费lua**了。最大的缺点是加载时很慢，除此之外几乎无缺点，很多方面都有拓展，相当于几个lua整合在一起。当然主要的功能还是AA，但是很可惜这个lua的AA方面缺少一点功能，并且没有公开源码无法进行增加/修改，只能等待更新，不影响**强烈推荐**。

* [Leg washer.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/Leg%20washer.lua)  
  论坛地址：无  
  脚本状态：最后更新于2021.7.30，公开源码  
  简要介绍：自己无聊写的lua，从[Semi-Rage Helper.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/Semi-Rage%20Helper.lua)中复制的Baim代码进行修改，附带指示器，国内hvh干拉服洗脚专用。

* [LegitAA 1.6.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/LegitAA%201.6.lua)  
  论坛地址：https://nixware.cc/threads/14866/  
  脚本状态：最后更新于2021.8.10，公开源码（在论坛上）  
  简要介绍：目前论坛上唯一还在更新的合法aa，更新勤快，功能较全，附带指示器，红演的不二之选，**强烈推荐**。

* [NFr.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/NFr.lua)  
  论坛地址：https://nixware.cc/threads/14487/  
  脚本状态：最后更新于2021.2.3，非公开源码  
  简要介绍：非常强大的helper，有多种功能和指示器，但是作者和AntiAim Script.lua作者是同一位，被ban了，源码也未公布，无法更新或者修改。截止手册更新日期还能够使用。

* [RageEssentials.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/RageEssentials.lua)  
  论坛地址：https://nixware.cc/threads/16812/  
  脚本状态：最后更新于2021.7.19，公开源码  
  简要介绍：也是一个非常强大的helper，有望替代NFr.lua，目前缺少指示器以及NFr.lua的部分功能。对于这些功能本人已增加修改，详见Rage_helper.lua，**强烈推荐**。

* [Rage_helper.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/Rage_helper.lua)  
  论坛地址：自写  
  脚本状态：最后更新于2021.8.15，公开源码  
  简要介绍：RageEssentials.lua 的修改版本，含有各种功能及指示器，可替代NFr.lua。当前功能：rage常用功能、独立最低伤害覆盖，DT/HS/FL/FD状态下武器参数独立设置、指示器、击中列表，水印。  
  **注意事项：需搭配[AdvancedAPI.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/AdvancedAPI.lua)使用！**

* [Semi-Rage Helper.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/Semi-Rage%20Helper.lua)  
  论坛地址：https://nixware.cc/threads/12530/  
  脚本状态：最后更新于2021.1.31，由民间大神修复，公开源码  
  简要介绍：很不错的semirage helper，但是作者和AntiAim Script.lua作者是同一位，被ban了。只不过这次源码公开了，可以修复和增添功能（~也可以paste~），值得在semirage使用。

* [Simple LowDelta.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/Simple%20LowDelta.lua)  
  论坛地址：https://nixware.cc/threads/17562/  
  脚本状态：论坛版本最后更新于2021.7.18；仓库版本最后更新于2021.8.2，公开源码  
  简要介绍：很简单的AA辅助lua，适合与本体AA一同工作，只不过锁定了平时desync length为60不太合适，本仓库的Simple LowDelta.lua将允许用户自己设置desync length。

* [aimbot.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/aimbot.lua)  
  论坛地址：https://nixware.cc/threads/13767/  
  脚本状态：最后更新于2021.2.18，非公开源码  
  简要介绍：比较不错的helper，亮眼功能是跳狙功能，设置的选项更多，面对复杂的情况更能得心应手，~但是没公开源码不能paste了~。

* [allweaponmindmg.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/allweaponmindmg.lua)  
  论坛地址：https://nixware.cc/threads/16086/  
  脚本状态：最后更新于2021.4.20，非公开源码  
  简要介绍：所有种类的武器最低伤害修改lua，非常有用，**强烈推荐**。

* [better_exploits.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/better_exploits.lua)  
  论坛地址：https://nixware.cc/threads/15581/  
  脚本状态：最后更新于2021.5.15，公开源码  
  简要介绍：增强DT/HS功能的lua，分离了DT和HS的绑定按键，方便快速启用DT/HS模式，**强烈推荐**。

* [knife_bot.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/knife_bot.lua)  
  论坛地址：https://nixware.cc/threads/15707/post-106770  
  脚本状态：最后更新于UNKONWN，公开源码  
  简要介绍：简单的自动刀lua，朴实无华但好用。

* [silent_backtrack.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/silent_backtrack.lua)  
  论坛地址：https://nixware.cc/threads/5901/  
  脚本状态：最后更新于2020.6.5，公开源码  
  简要介绍：简单的全省回溯上色（本体只有回溯骨骼上色），但是目前**失效**。

* [zero pitch onpeek.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/rage/zero%20pitch%20onpeek.lua)  
  论坛地址：无  
  脚本状态：最后更新于2021.7.31，公开源码  
  简要介绍：自己闲着无聊写的，配合本体aa使用，和Antihit.lua一样将按键绑定成autopeek相同的按键，当peek时会直立身体，实现更快的开枪和防止peek时被击中背部。
 
***

<h3 id="2.3">lua for visuals</h3>

* [Custom skybox.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/visuals/Custom%20skybox.lua)  
  论坛地址：https://nixware.cc/threads/14495/  
  脚本状态：最后更新于2021.1.7，公开源码  
  简要介绍：简单的自定义天空lua，辅助nighmode使用。

* [Heartmarker.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/visuals/Heartmarker.lua)  
  论坛地址：https://nixware.cc/threads/13909/  
  脚本状态：最后更新于2020.12.22，公开源码  
  简要介绍：击中显示爱心伤害lua，可与其他hitmarker搭配。

* [advanced_nightmode_alpha.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/visuals/advanced_nightmode_alpha.lua)  
  论坛地址：https://nixware.cc/threads/14790/  
  脚本状态：最后更新于2021.1.22，公开源码  
  简要介绍：增强夜晚视觉lua，能够调整多个亮度并配有fog（迷雾），**但目前fog功能失效，请等待修复。**

* [asus_props.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/visuals/asus_props.lua)  
  论坛地址：https://nixware.cc/threads/14171/  
  脚本状态：最后更新于2020.12.23，公开源码  
  简要介绍：利用华硕驱动的漏洞显示透明墙体，目前貌似失效。

* [disable_blur.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/visuals/disable_blur.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，公开源码  
  简要介绍：非常简单的取消主界面模糊lua，开启后变成全透明。

* [hitmarkers.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/visuals/hitmarkers.lua)  
  论坛地址：https://nixware.cc/threads/14225/  
  脚本状态：最后更新于2020.12.25，公开源码  
  简要介绍：功能比world_hitmarker.lua更全，基本使用此lua，**强烈推荐**。

* [matrixshot.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/visuals/matrixshot.lua)  
  论坛地址：https://nixware.cc/threads/15998/  
  脚本状态：最后更新于2021.4.14，公开源码  
  简要介绍：击中保留敌人布偶模型lua，**强烈推荐**。

* [tesla.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/visuals/tesla.lua)  
  论坛地址：https://nixware.cc/threads/10601/  
  脚本状态：最后更新于2021.5.12，由民间大神修复，公开源码  
  简要介绍：击杀后闪电特效lua，辅助视觉调整。

* [weather.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/visuals/weather.lua)  
  论坛地址：https://nixware.cc/threads/14166/  
  脚本状态：最后更新于2020.12.24，公开源码  
  简要介绍：简单的天气lua，可以选择rain（下雨）或者snow（下雪），~适合高配电脑使用~。

* [world_hitmarker.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/visuals/world_hitmarker.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，公开源码  
  简要介绍：击中显示lua，很早的lua了，目前可被hitmarkers.lua完全替代。

***

<h3 id="2.4">lua for misc</h3>

* [360knf2.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/360knf2.lua)  
  论坛地址：https://nixware.cc/threads/17220/  
  脚本状态：最后更新于2021.7.1，公开源码  
  简要介绍：360度重刀（右键刀），可以在backwards（背身）时不抬头重刀敌人，比较有用。

* [AA Indicator.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/AA%20Indicator.lua)  
  论坛地址：https://nixware.cc/threads/17508/post-122427  
  脚本状态：最后更新于2021.7.19，非公开源码  
  简要介绍：能够显示fakelag（假卡）、height（身体高度）、velocity（速度）和keybinds（绑定键位）的lua，**强烈推荐**。  
  **注意事项：需要安装字体[smallest_pixel-7.ttf](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/font/smallest_pixel-7.ttf)**

* [Anime ball.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Anime%20ball.lua)  
  论坛地址：https://nixware.cc/threads/15717/  
  脚本状态：论坛版本最后更新于2021.5.23，仓库版本最后更新于2021.7.30，公开源码  
  简要介绍：头像球lua，请自行修改第一行代码，将图片路径改为你本地的图片路径，如果不明白请联系我。本仓库此lua添加了内圈RGB和用户名获取，格式位置，RGB变换速度请自行修改。  
  **注意事项：需要安装字体[Verdana.ttf](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/font/Verdana.ttf)**  

* [BetterClantags_1.4.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/BetterClantags_1.4.lua)  
  论坛地址：https://nixware.cc/threads/14410/  
  脚本状态：论坛版本最后更新于2021.1.14，公开源码（在论坛上）  
  简要介绍：第一次启动脚本后，会在C盘上创建一个BetterClantags文件夹。在该文件夹下创建你想要的组名并保存为txt文件，之后在脚本中启用即可。  

* [Blockbot.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Blockbot.lua)  
  论坛地址：https://nixware.cc/threads/11923/  
  脚本状态：最后更新于2020.12.29，公开源码  
  简要介绍：阻挡队友的恶搞lua，酌情使用。

* [Bomb indicator.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Bomb%20indicator.lua)  
  论坛地址：https://nixware.cc/threads/16246/  
  脚本状态：最后更新于2021.5.20，非公开源码  
  简要介绍：炸弹指示器，**提供bomb esp，下包时间，爆炸时间，拆包时间**，综合性很强的lua，**强烈推荐**。  
  **注意事项：需要安装字体[csgo_icons.ttf](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/font/csgo_icons.ttf)**

* [Buy List.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Buy%20List.lua)  
  论坛地址：https://nixware.cc/threads/16104/  
  脚本状态：论坛版本最后更新于2021.7.29，由民间大神修复；仓库版本最后更新于2021.8.6，由Fla1337修复，公开源码  
  简要介绍：购买列表lua，有动画显示。本仓库修复了与Bomb indicator.lua冲突的问题，**强烈推荐**。  
  **注意事项：需要安装字体[csgo_icons.ttf](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/font/csgo_icons.ttf)**

* [Damage indicators](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Damage%20indicators.lua)  
  论坛地址：https://nixware.cc/threads/14230/  
  脚本状态：最后更新于2021.2.27，非公开源码  
  简要介绍：功能强大的指示器lua，涵盖**伤害列表，键位绑定，观察列表，水印**。但非常可惜**目前无法使用**，请等待修复。

* [DesyncArrow.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/DesyncArrow.lua)  
  论坛地址：https://nixware.cc/threads/977/  
  脚本状态：最后更新于2021.1.7，公开源码  
  简要介绍：简单的显示AA方法lua，推荐和本体使用。

* [FPSBoost.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/FPSBoost.lua)  
  论坛地址：https://nixware.cc/threads/4647/  
  脚本状态：最后更新于2020.6.7，公开源码  
  简要介绍：增强FPS的lua，开启后减少不必要画质，**强烈推荐**。 

* [Fake Angle Indicator.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Fake%20Angle%20Indicator.lua)  
  论坛地址：https://nixware.cc/threads/17432/#post-121703  
  脚本状态：最后更新于2021.7.13，公开源码  
  简要介绍：显示当前假身角度的lua，本仓库此lua修改了显示位置，增加了显示边框，位置以及边框颜色请自行修改。

* [Indicators.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Indicators.lua)  
  论坛地址：https://nixware.cc/threads/15552/  
  脚本状态：最后更新于2021.5.18，非公开源码  
  简要介绍：仿Neverlose指示器的lua，并含有**damage override（伤害覆盖）** 和 **Force Baim（只打身体）**功能，**强烈推荐**。  
  **注意事项：需要安装字体[csgo_icons.ttf](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/font/csgo_icons.ttf)、[font.ttf](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/font/font.ttf)、[MuseoSansCyrl-900.ttf](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/font/MuseoSansCyrl-900.ttf)**

* [Line.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Line.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，公开源码  
  简要介绍：仿otc v2的屏幕上方RGB线条lua。

* [ModelChanger.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/ModelChanger.lua)  
  论坛地址：https://nixware.cc/threads/14502/  
  脚本状态：最后更新于2021.1.7，公开源码  
  简要介绍：模型替换lua，可自定义模型名称和路径，**强烈推荐**。

* [MolotovRadius.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/MolotovRadius.lua)  
  论坛地址：https://nixware.cc/threads/15617/  
  脚本状态：最后更新于2021.5.17，公开源码  
  简要介绍：燃烧弹范围显示lua，简单好用，**强烈推荐**。

* [Movement indicator.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Movement%20indicator.lua)  
  论坛地址：https://nixware.cc/threads/2326/  
  脚本状态：最后更新于2020.7.26，公开源码  
  简要介绍：速度波动图lua，~适合喜欢满屏幕全是指示器的玩家~。本仓库此lua修改了位置，请自行修改位置。

* [PanoramaModelChanger.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/PanoramaModelChanger.lua)  
  论坛地址：https://nixware.cc/threads/14639/  
  脚本状态：最后更新于2021.1.15，公开源码  
  简要介绍：更改首页模型动作，恶搞lua，图一乐。  
  **注意事项：需要依赖库[panorama.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/panorama.lua)和其他文件，请去论坛下载**

* [Skeet Indicators.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Skeet%20Indicators.lua)  
  论坛地址：https://nixware.cc/threads/17596/  
  脚本状态：最后更新于2021.7.21，公开源码  
  简要介绍：非常好看的仿sk按键绑定和水印lua，带动画特效，**强烈推荐**。  

* [Thirdperson.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Thirdperson.lua)  
  论坛地址：https://nixware.cc/threads/15966/  
  脚本状态：最后更新于2021.4.12，公开源码  
  简要介绍：顺滑第三人称lua，简单好用。

* [Viewmodel_on_scope.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/Viewmodel_on_scope.lua)  
  论坛地址：https://nixware.cc/threads/15479/  
  脚本状态：最后更新于2021.5.21，公开源码  
  简要介绍：仿SK的开镜lua，简单好用。

* [advanced_logs.lua](https://nixware.cc/threads/15589/)  
  论坛地址：https://nixware.cc/threads/15589/  
  脚本状态：最后更新于2021.5.17，公开源码  
  简要介绍：显示命中，受伤，购买信息，**强烈推荐**。  
  **注意事项：需要安装字体[csgo_icons.ttf](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/font/csgo_icons.ttf)**

* [airstop.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/airstop.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，公开源码  
  简要介绍：空中急停lua，可绑定按键，可修改急停流畅度。

* [anticrasher.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/anticrasher.lua)  
  论坛地址：https://nixware.cc/threads/16685/  
  脚本状态：最后更新于2021.5.31，公开源码  
  简要介绍：防炸房lua，原理是修改自动disconnect的时间，从25s增加到60mins，比较好用但不实用。  
  **注意事项：需要依赖库[ffi_helper.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/ffi_helper.lua)**

* [bomb damage indicator.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/bomb%20damage%20indicator.lua)  
  论坛地址：自写  
  脚本状态：最后更新于2021.8.10，公开源码  
  简要介绍：C4爆炸伤害显示lua，有效防止被C4炸死，**强烈推荐**。

* [bomb_timer.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/bomb_timer.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，非公开源码  
  简要介绍：炸弹时间显示lua，在屏幕上方显示进度条，不与Buylist.lua冲突，**强烈推荐**。

* [buybot.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/buybot.lua)  
  论坛地址：https://nixware.cc/threads/14172/  
  脚本状态：最后更新于2020.10.23，公开源码  
  简要介绍：自动购买武器lua，简单好用，**强烈推荐**。

* [chat_revealer.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/chat_revealer.lua)  
  论坛地址：https://nixware.cc/threads/16210/  
  脚本状态：最后更新于2021.4.30，公开源码  
  简要介绍：显示聊天框具体信息，**强烈推荐**。

* [clantag.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/clantag.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，公开源码  
  简要介绍：组名lua

* [clantag_stealer.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/clantag_stealer.lua)  
  论坛地址：https://nixware.cc/threads/15111/  
  脚本状态：最后更新于2021.2.14，公开源码  
  简要介绍：偷组名lua，**强烈推荐**。

* [cloud load config.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/cloud%20load%20config.lua)  
  论坛地址：https://nixware.cc/threads/17744/  
  脚本状态：最后更新于2021.8.5，非公开源码  
  简要介绍：云载cfg的lua，非常牛，作者自己部署服务器用爱发电，可以便捷地分享参数和保存，**强烈推荐**。  
  **注意事项：需安装[init.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/http/init.lua)、[luajit-curl.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/http/luajit-curl.lua)和[json.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lib/json.lua)，安装方法见上文lib部分。**

* [crosshair_gitler.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/crosshair_gitler.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，非公开源码  
  简要介绍：准星lua

* [enemy ping notifier.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/enemy%20ping%20notifier.lua)  
  论坛地址：https://nixware.cc/threads/15906/  
  脚本状态：最后更新于2021.4.6，非公开源码  
  简要介绍：显示敌人的ping值，**目前无法使用**，请等待修复。

* [fast_flip.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/fast_flip.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，公开源码  
  简要介绍：快速假身方向切换，只适用于本体AA，**强烈推荐**。

* [gif_loader.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/gif_loader.lua)  
  论坛地址：无  
  脚本状态：最后更新于2021.8.8，公开源码  
  简要介绍：加载GIF动图的lua，可以通过修改源码新增自己想要的gif动图（需转化成png每帧图），二次元必备  
  **注意事项：请自行研究如何添加或者联系我，png套图的位置在~\Counter-Strike Global Offensive\nix\images下，仓库images中有压缩包，解压文件夹到指定位置即可。举例：~\Counter-Strike Global Offensive\nix\images\paimon_gif**  

* [gprediction on click.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/gprediction%20on%20click.lua)  
  论坛地址：https://nixware.cc/threads/15312/  
  脚本状态：最后更新于2021.2.26，公开源码  
  简要介绍：投掷手雷时显示手雷轨迹，简单好用，**强烈推荐**。

* [grenade_esp.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/grenade_esp.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，公开源码  
  简要介绍：显示手雷ESP的lua，可被nade esp.lua和nadeproxwarn.lua完全替代。

* [jumpscout.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/jumpscout.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，公开源码  
  简要介绍：跳跃鸟狙lua，**目前失效，请使用aimbot.lua**

* [killsay_custom.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/killsay_custom.lua)  
  论坛地址：https://nixware.cc/threads/14908/  
  脚本状态：最后更新于2021.1.30，公开源码  
  简要介绍：自定义击杀说话lua，可以嘲讽被击杀的敌人。

* [landingPitch.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/landingPitch.lua)  
  论坛地址：https://nixware.cc/threads/17519/  
  脚本状态：最后更新于2021.7.14，公开源码  
  简要介绍：落地改变假身pitch的lua，只适用于本体AA，用处不大。

* [messages_recode.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/messages_recode.lua)  
  论坛地址：https://nixware.cc/threads/14419/  
  脚本状态：最后更新于2021.1.9，公开源码  
  简要介绍：显示命中，受伤，购买信息，加载时会卡顿，不是最佳选择。

* [nade esp.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/nade%20esp.lua)  
  论坛地址：https://nixware.cc/threads/13771/  
  脚本状态：最后更新于2020.12.23，非公开源码  
  简要介绍：手雷ESP lua，和nadeproxwarn.lua搭配使用更佳，**强烈推荐**。  
  **注意事项：需要安装字体[visitor.ttf](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/font/visitor.ttf)**

* [nade helper.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/nade%20helper.lua)  
  论坛地址：https://nixware.cc/threads/15282/  
  脚本状态：最后更新于2021.7.12，非公开源码  
  简要介绍：**nixware唯一的公开手雷投掷助手，目前失效，请等待修复，强烈推荐**。  
  **注意事项：需要安装字体[undefeated1.ttf](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/font/undefeated1.ttf)和nades.dat文件，请自行去论坛原贴下载使用（别人录制的点位：https://nixware.cc/threads/15901/）**

* [nadeproxwarn.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/nadeproxwarn.lua)  
  论坛地址：https://nixware.cc/threads/17478/  
  脚本状态：最后更新于2021.7.10，非公开源码  
  简要介绍：手雷ESP以及**范围预测**，**强烈推荐**。  
  **注意事项：需要安装字体[csgo_icons.ttf](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/font/csgo_icons.ttf)**

* [preserve killfeed.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/preserve%20killfeed.lua)  
  论坛地址：https://nixware.cc/threads/15912/  
  脚本状态：最后更新于2021.4.7，非公开源码  
  简要介绍：~求求你们别再说nixware没有击杀保存了~，击杀保存lua，**强烈推荐**。  

* [quick_plant.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/quick_plant.lua)  
  论坛地址：https://nixware.cc/threads/2771/  
  脚本状态：最后更新于2020.5.25，公开源码  
  简要介绍：快速下包lua，原理是判断自身距离包点最近位置，到达该位置后自动下包，**HVH中强烈推荐**。

* [radar.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/radar.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，公开源码  
  简要介绍：显示雷达ESP敌人，简单好用。

* [simple_hitlist.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/simple_hitlist.lua)  
  论坛地址：https://nixware.cc/threads/14831/  
  脚本状态：最后更新于2021.1.28，公开源码  
  简要介绍：击杀列表，包括玩家id，伤害，命中/未命中信息，在Damage indictor.lua修复前是唯一的公开hitlist，**强烈推荐**。

* [static_legs.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/static_legs.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，公开源码  
  简要介绍：固定腿lua，**强烈推荐**。

* [static_legs_inair.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/static_legs_inair.lua)  
  论坛地址：无  
  脚本状态：最后更新于UNKNOWN，公开源码  
  简要介绍：空中固定腿lua，**强烈推荐**。

* [trails.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/trails.lua)  
  论坛地址：https://nixware.cc/threads/15350/  
  脚本状态：最后更新于2021.2.28，公开源码  
  简要介绍：移动轨迹lua，**强烈推荐**。

* [valorantKillAnnouncer.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/valorantKillAnnouncer.lua)  
  论坛地址：https://nixware.cc/threads/17121/  
  脚本状态：最后更新于2021.6.25，公开源码  
  简要介绍：击杀显示动画，加载时会卡顿，只建议高配电脑使用。  
  **注意事项：需要下载指定文件并解压到指定目录，详见论坛原贴。**

* [watermark.lua](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/lua/misc/watermark.lua)  
  论坛地址：https://nixware.cc/threads/14858/  
  脚本状态：最后更新于2021.8.9，公开源码  
  简要介绍：很酷炫的水印lua，面板自定义较少，但是公开源码可以更好地修改。

***

<h1 id="3">进阶用法</h1>

请学习lua并访问[Nixware API](https://api.nixware.cc/)调用nixware的功能，相信以你的智慧一定可以写出你想要的高级scripts！