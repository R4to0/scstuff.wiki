# Huge Sven Co-op entity resources list

This is aimed to mappers which needs to know which resources are used by a specific entity and build its own custom global replacement file.

Remember to drop **sound/** in sound replacement files, and **sprites are 2D models**.

Some of the resources are only used at certain events, such as classic mode or friendly class.

Disclaimer: This was obtained through reverse engineering server.so lib from version 5.20. They're extracted from its Precache() function.

## Monsters


### monster_alien_babyvoltigore
```
models/baby_voltigore.mdl
sound/debris/beamstart2.wav
sound/voltigore/voltigore_alert1.wav
sound/voltigore/voltigore_alert2.wav
sound/voltigore/voltigore_alert3.wav
sound/voltigore/voltigore_attack_melee1.wav
sound/voltigore/voltigore_attack_melee2.wav
sound/voltigore/voltigore_attack_shock.wav
sound/voltigore/voltigore_communicate3.wav
sound/voltigore/voltigore_die1.wav
sound/voltigore/voltigore_die2.wav
sound/voltigore/voltigore_die3.wav
sound/voltigore/voltigore_eat.wav
sound/voltigore/voltigore_footstep1.wav
sound/voltigore/voltigore_footstep2.wav
sound/voltigore/voltigore_footstep3.wav
sound/voltigore/voltigore_pain1.wav
sound/voltigore/voltigore_pain2.wav
sound/voltigore/voltigore_pain3.wav
sound/voltigore/voltigore_pain4.wav
sound/voltigore/voltigore_run_grunt1.wav
sound/voltigore/voltigore_run_grunt2.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike3.wav
sprites/blueflare2.spr
```


### monster_alien_commander
Alias to Tor?


### monster_alien_controller
**controller_energy_ball** and **controller_head_ball** entities, plus:
```
models/controller.mdl
sound/controller/con_alert1.wav
sound/controller/con_alert2.wav
sound/controller/con_alert3.wav
sound/controller/con_attack1.wav
sound/controller/con_attack2.wav
sound/controller/con_attack3.wav
sound/controller/con_die1.wav
sound/controller/con_die2.wav
sound/controller/con_idle1.wav
sound/controller/con_idle2.wav
sound/controller/con_idle3.wav
sound/controller/con_idle4.wav
sound/controller/con_idle5.wav
sound/controller/con_pain1.wav
sound/controller/con_pain2.wav
sound/controller/con_pain3.wav
sprites/xspark4.spr
```


### monster_alien_grunt
**hornet** and **monster_sqknest** entities, plus:
```
models/agrunt.mdl
models/agruntf.mdl
models/hlclassic/agrunt.mdl
sound/agrunt/ag_alert1.wav
sound/agrunt/ag_alert3.wav
sound/agrunt/ag_alert4.wav
sound/agrunt/ag_alert5.wav
sound/agrunt/ag_attack1.wav
sound/agrunt/ag_attack2.wav
sound/agrunt/ag_attack3.wav
sound/agrunt/ag_die1.wav
sound/agrunt/ag_die4.wav
sound/agrunt/ag_die5.wav
sound/agrunt/ag_idle1.wav
sound/agrunt/ag_idle2.wav
sound/agrunt/ag_idle3.wav
sound/agrunt/ag_idle4.wav
sound/agrunt/ag_pain1.wav
sound/agrunt/ag_pain2.wav
sound/agrunt/ag_pain3.wav
sound/agrunt/ag_pain4.wav
sound/agrunt/ag_pain5.wav
sound/sprites/muz4.spr
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
```


### monster_alien_slave
```
models/hlclassic/islave.mdl
models/islave.mdl
models/islavef.mdl
sound/aslave/slv_die1.wav
sound/aslave/slv_die2.wav
sound/aslave/slv_pain1.wav
sound/aslave/slv_pain2.wav
sound/aslave/slv_word3.wav
sound/aslave/slv_word4.wav
sound/aslave/slv_word5.wav
sound/aslave/slv_word7.wav
sound/debris/zap1.wav
sound/debris/zap4.wav
sound/hassault/hw_shoot1.wav
sound/headcrab/hc_headbite.wav
sound/weapons/cbar_miss1.wav
sound/weapons/electro4.wav
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sound/zombie/zo_pain2.wav
sprites/lgtning.spr
```


### monster_alien_tor
**monster_alien_grunt** and **nihilanth_energy_ball** entities, plus:
```
models/tor.mdl
models/torf.mdl
sound/debris/beamstart7.wav
sound/debris/beamstart8.wav
sound/houndeye/he_blast1.wav
sound/houndeye/he_blast2.wav
sound/houndeye/he_blast3.wav
sound/tor/tor-alerted.wav
sound/tor/tor-attack1.wav
sound/tor/tor-attack2.wav
sound/tor/tor-die.wav
sound/tor/tor-die2.wav
sound/tor/tor-foot.wav
sound/tor/tor-idle.wav
sound/tor/tor-idle2.wav
sound/tor/tor-idle3.wav
sound/tor/tor-pain.wav
sound/tor/tor-staff-discharge.wav
sound/tor/tor-summon.wav
sound/tor/tor-test1.wav
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sprites/exit1.spr
sprites/lgtning.spr
sprites/muz4.spr
sprites/shockwave.spr
sprites/xenobeam.spr
```


### monster_alien_voltigore
```
models/vgibs.mdl
models/voltigore.mdl
sound/debris/beamstart1.wav
sound/debris/zap4.wav
sound/debris/zap6.wav
sound/debris/zap7.wav
sound/voltigore/voltigore_alert1.wav
sound/voltigore/voltigore_alert2.wav
sound/voltigore/voltigore_alert3.wav
sound/voltigore/voltigore_attack_melee1.wav
sound/voltigore/voltigore_attack_melee2.wav
sound/voltigore/voltigore_attack_shock.wav
sound/voltigore/voltigore_communicate3.wav
sound/voltigore/voltigore_die1.wav
sound/voltigore/voltigore_die2.wav
sound/voltigore/voltigore_die3.wav
sound/voltigore/voltigore_eat.wav
sound/voltigore/voltigore_footstep1.wav
sound/voltigore/voltigore_footstep2.wav
sound/voltigore/voltigore_footstep3.wav
sound/voltigore/voltigore_idle1.wav
sound/voltigore/voltigore_idle2.wav
sound/voltigore/voltigore_idle3.wav
sound/voltigore/voltigore_pain1.wav
sound/voltigore/voltigore_pain2.wav
sound/voltigore/voltigore_pain3.wav
sound/voltigore/voltigore_pain4.wav
sound/voltigore/voltigore_run_grunt1.wav
sound/voltigore/voltigore_run_grunt2.wav
sound/weapons/splauncher_impact.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike3.wav
sprites/blueflare2.spr
sprites/lgtning.spr
sprites/pitdronespit.spr
sprites/spore_exp_01.spr
sprites/spore_exp_c_01.spr
```



## Projectiles


### controller_energy_ball
```
sprites/xspark4.spr
```


### controller_head_ball
```
sound/debris/zap4.wav
sound/weapons/electro4.wav
sprites/xspark1.spr
```


### hornet
```
models/hornet.mdl
sound/agrunt/ag_fire1.wav
sound/agrunt/ag_fire2.wav
sound/agrunt/ag_fire3.wav
sound/hornet/ag_buzz1.wav
sound/hornet/ag_buzz2.wav
sound/hornet/ag_buzz3.wav
sound/hornet/ag_hornethit1.wav
sound/hornet/ag_hornethit2.wav
sound/hornet/ag_hornethit3.wav
sprites/laserbeam.spr
sprites/muz1.spr
```


### nihilanth_energy_ball
```
sound/debris/zap4.wav
sound/weapons/electro4.wav
sound/x/x_teleattack1.wav
sprites/animglow01.spr
sprites/exit1.spr
sprites/flare6.spr
sprites/muzzleflash3.spr
sprites/nhth1.spr
sprites/tele1.spr
sprites/xspark4.spr
```


**More to come later. WIP**