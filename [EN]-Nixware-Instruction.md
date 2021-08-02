This is the instruction of Nixware[beta] in English.  
Current applicable version：**v2021.8.1**

# Content
* [Body usage](#1)

    * [legitbot](#1.1)
    * [ragebot](#1.2)
    * [antihit](#1.3)
    * [visuals](#1.4)
    * [skins](#1.5)
    * [lua](#1.6)
    * [misc](#1.7)

* [Lua usage](#2)

    * [libs](#2.1)
    * [rage](#2.2)
    * [visuals](#2.3)
    * [misc](#2.4)

* [Advanced usage](#3)

<h1 id="1">Body usage</h1>

Official introduction：https://nixware.cc/threads/6026/  
Something you should know：You can right click the keybind options to change their mode. There are four modes now: **Always on**、**Hold**、**Toggle**、**Force disabled**. Slide options can be inserted specific value by pressing **TAB**.

***

<h3 id="1.1">legitbot</h3>

![legitbot](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/screenshots/legitbot.png)
* **Globals**

  Enable：Enable the legitbot.  
  Attack team：When it works, you will shoot enemies anyway, even though your teammates stand in front of you.  
  Smoke check：Check if there is smoke.  
  Flash check：Check if there is flash.  
  Scope check：Check if scoping.  
  Jump check：Check if jumping.  
  Backtracking：Allow you to shoot the history trace of your enemies and kill them, the maximum is 400ms.  
  Current config：Choose different weapons and set them respectively.  

* **Accuracy**

  Smooth：The fluency of the angle of view to the enemy，which **ranges from 0.000 to 50.000**，it influence the firerate. Some weapons will have Smooth 2, at this time the value of Smooth will affect the first shot, the value of Smooth 2 will affect the second and the rest shots.  
  RCS：Abbreviation for Recoil Control System, it will help you control the recoil.  
  RCS Pitch：The vertical angle of recoil control，which also means rotating along the X axis, **ranging from 0.000 to 50.000**, the larger the value is, the less obvious the effect of recoil is.  
  RCS Yaw：The horizontal angle of recoil control, that which also means rotating along the Y axis, **ranging from 0.000 to 50.000**, the larger the value is , the less obvious the effect of recoil is.  

* **Target**

  FOV：Abbreviation for Field Of View,  it **ranges from 0.000 to 50.000**, legitbot will only work when it is within the set range. Some weapons will have FOV 2, at this time the value of FOV will affect the first shot, the value of FOV 2 will affect the second and the rest shots.  
  Shot delay：Shoot after the time you set to imitate the reaction time after seeing the enemy, **ranging from 0ms to 1000ms**.  
  Kill delay：After killing the enemy, continue shooting within the time you set, which is used to imitate the reaction time of confirming the killing of the enemy, **ranging from 0ms to 1000ms**.  
  Hitboxes：There are 5 options: **Head**、**Neck**、**Pelvis**、**Stomach**、**Chest**. Different parts cause different damages.  

* **Misc**

  Hitchance：It affects the chance of hitting the enemies.  
  Auto pistol：Only pistol has this option, it can make pistols automatically shoot like rifles.    
  Recoil based FOV：Adjust recoil according to the angle of view.  
  Silent aim：It will allow you to freely move your character without having to look to the enemy and not snapping your corsshair onto the enmeny's head instantly.  
  Auto fire：It can be bound to the key you set and is always on by default. When it works, it will automatically fire the enemies.  
  Aim at backtrack：Auto shoot the backtrack , there are 3 modes: **Disabled**、**Nearest**、**Last**.  

***

<h3 id="1.2">ragebot</h3>

![ragebot](https://github.com/EPCN-fla/Nixware-Instruction/blob/main/screenshots/ragebot.png)

* **Globals**
