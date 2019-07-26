# Huge Sven Co-op entity resources list

This is aimed to mappers which needs to know which resources are used by a specific entity and build its own custom global replacement file.

Remember to drop **sound/** in sound replacement files, and **sprites are 2D models**.

Some of the resources are only used at certain events, such as classic mode or friendly class.

Disclaimer: This was obtained through reverse engineering server.so lib from version 5.20 extracted from its ClassName::Precache() function.

## Monsters


### monster_alien_babyvoltigore (CBabyVoltigore)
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


### monster_alien_commander (CTor)
Same class as **monster_alien_tor**.


### monster_alien_controller (CController)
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


### monster_alien_grunt (CAGrunt)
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
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sprites/muz4.spr
```


### monster_alien_slave (CISlave)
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


### monster_alien_tor (CTor)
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


### monster_alien_voltigore (CVoltigore)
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


### monster_apache (CApache)
**hvr_rocket** entity, plus:
```
models/apache.mdl
models/hlclassic/apache.mdl
models/metalplategibs_green.mdl
sound/apache/ap_rotor2.wav
sound/turret/tu_fire1.wav
sound/weapons/mortarhit.wav
sprites/fexplo.spr
sprites/lgtning.spr
sprites/white.spr
```


### monster_assassin_repel (CMassnRepel)
**monster_male_assassin** entity, plus:
```
models/massn.mdl
models/massnf.mdl
sprites/rope.spr
```


### monster_babycrab (CBabyCrab)
Same resources as **monster_headcrab**, but uses `models/baby_headcrab.mdl` as its main model.


### monster_babygarg (CBabyGarg)
```
models/babygarg.mdl
models/metalplategibs.mdl
sound/babygarg/gar_alert1.wav
sound/babygarg/gar_alert2.wav
sound/babygarg/gar_alert3.wav
sound/babygarg/gar_attack1.wav
sound/babygarg/gar_attack2.wav
sound/babygarg/gar_attack3.wav
sound/babygarg/gar_breathe1.wav
sound/babygarg/gar_breathe2.wav
sound/babygarg/gar_breathe3.wav
sound/babygarg/gar_die1.wav
sound/babygarg/gar_die2.wav
sound/babygarg/gar_flameoff1.wav
sound/babygarg/gar_idle1.wav
sound/babygarg/gar_idle2.wav
sound/babygarg/gar_idle3.wav
sound/babygarg/gar_idle4.wav
sound/babygarg/gar_pain1.wav
sound/babygarg/gar_pain2.wav
sound/babygarg/gar_pain3.wav
sound/babygarg/gar_step1.wav
sound/babygarg/gar_step2.wav
sound/babygarg/gar_stomp1.wav
sound/weapons/mine_charge.wav
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sprites/gargeye1.spr
sprites/xbeam3.spr
```


### monster_barnacle (CBarnacle)
```
models/barnacle.mdl
models/hlclassic/barnacle.mdl
sound/barnacle/bcl_alert2.wav
sound/barnacle/bcl_bite3.wav
sound/barnacle/bcl_chew1.wav
sound/barnacle/bcl_chew2.wav
sound/barnacle/bcl_chew3.wav
sound/barnacle/bcl_die1.wav
sound/barnacle/bcl_die3.wav
```


### monster_barney (CBarney)
```
models/barnabus.mdl
models/barney.mdl
models/hlclassic/barney.mdl
models/hlclassic/shell.mdl
models/shell.mdl
sound/barney/aghh.wav
sound/barney/ba_attack2.wav
sound/barney/ba_die1.wav
sound/barney/ba_die2.wav
sound/barney/ba_die3.wav
sound/barney/ba_pain1.wav
sound/barney/ba_pain2.wav
sound/barney/ba_pain3.wav
sound/barney/down.wav
sound/barney/hey.wav
```
It also uses the following sentence groups:
```
BA_ANSWER
!BA_CUREA
!BA_CUREB
!BA_CUREC
BA_HELLO
BA_IDLE
BA_MORTAL
BA_OK
BA_PQUEST
BA_QUESTION
BA_SMELL
BA_STARE
BA_STOP
BA_WAIT
BA_WOUND
```


### monster_barney_dead (CDeadBarney)
```
models/barney.mdl
models/hlclassic/barney.mdl
```


### monster_bigmomma (CBigMomma)
**monster_babycrab** entity, plus:
```
models/big_mom.mdl
models/big_momgibs.mdl
sound/bullchicken/bc_acid1.wav
sound/bullchicken/bc_spithit1.wav
sound/bullchicken/bc_spithit2.wav
sound/gonarch/gon_alert1.wav
sound/gonarch/gon_alert2.wav
sound/gonarch/gon_alert3.wav
sound/gonarch/gon_attack1.wav
sound/gonarch/gon_attack2.wav
sound/gonarch/gon_attack3.wav
sound/gonarch/gon_birth1.wav
sound/gonarch/gon_birth2.wav
sound/gonarch/gon_birth3.wav
sound/gonarch/gon_childdie1.wav
sound/gonarch/gon_childdie2.wav
sound/gonarch/gon_childdie3.wav
sound/gonarch/gon_die1.wav
sound/gonarch/gon_pain2.wav
sound/gonarch/gon_pain4.wav
sound/gonarch/gon_pain5.wav
sound/gonarch/gon_sack1.wav
sound/gonarch/gon_sack2.wav
sound/gonarch/gon_sack3.wav
sound/gonarch/gon_step1.wav
sound/gonarch/gon_step2.wav
sound/gonarch/gon_step3.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sprites/mommablob.spr
sprites/mommaspit.spr
sprites/mommaspout.spr
```


### monster_blkop_apache (CApache)
Same class as **monster_apache**, but uses `models/blkop_apache.mdl` instead of `models/apache.mdl` when NOT in classic mode.


### monster_blkop_osprey (COspreyBlackOps)
**monster_male_assassin** entity, plus:
```
models/blkop_dead_osprey.mdl
models/blkop_enginegibs.mdl
models/blkop_osprey.mdl
models/blkop_tailgibs.mdl
sound/apache/ap_rotor4.wav
sound/weapons/mortarhit.wav
sprites/fexplo.spr
sprites/rope.spr
```


### monster_bloater (CBloater)
```
models/floater.mdl
```


### monster_bodyguard (CBodyGuard)
```
models/bgman.mdl
models/shell.mdl
models/shotgunshell.mdl
sound/bodyguard/die1.ogg
sound/bodyguard/die2.ogg
sound/bodyguard/die3.ogg
sound/bodyguard/pain1.ogg
sound/bodyguard/pain2.ogg
sound/bodyguard/pain3.ogg
sound/hassault/hw_spin.wav
sound/hassault/hw_spindown.wav
sound/hassault/hw_spinup.wav
sound/minigun/hw_shoot1.wav
sound/otis/ot_attack.wav
sound/weapons/hks1.wav
sound/weapons/hks2.wav
sound/weapons/hks3.wav
sound/weapons/sbarrel1.wav
sound/weapons/uzi/fire_both1.wav
```
It also uses the following sentence groups:
```
BG_ANSWER
!BG_CUREA
!BG_CUREB
!BG_CUREC
BG_HELLO
BG_IDLE
BG_MORTAL
BG_OK
BG_PQUEST
BG_QUESTION
BG_SCARED
BG_SMELL
BG_STARE
BG_STOP
BG_WAIT
BG_WOUND
```


### monster_bullchicken (CBullsquid)
```
models/bullsquid.mdl
models/hlclassic/bullsquid.mdl
sound/bullchicken/bc_acid1.wav
sound/bullchicken/bc_attack2.wav
sound/bullchicken/bc_attack3.wav
sound/bullchicken/bc_attackgrowl.wav
sound/bullchicken/bc_attackgrowl2.wav
sound/bullchicken/bc_attackgrowl3.wav
sound/bullchicken/bc_bite2.wav
sound/bullchicken/bc_bite3.wav
sound/bullchicken/bc_die1.wav
sound/bullchicken/bc_die2.wav
sound/bullchicken/bc_die3.wav
sound/bullchicken/bc_idle1.wav
sound/bullchicken/bc_idle2.wav
sound/bullchicken/bc_idle3.wav
sound/bullchicken/bc_idle4.wav
sound/bullchicken/bc_idle5.wav
sound/bullchicken/bc_pain1.wav
sound/bullchicken/bc_pain2.wav
sound/bullchicken/bc_pain3.wav
sound/bullchicken/bc_pain4.wav
sound/bullchicken/bc_spithit1.wav
sound/bullchicken/bc_spithit2.wav
sound/zombie/claw_miss2.wav
sprites/bigspit.spr
sprites/tinyspit.spr
```


### monster_chumtoad (CChumtoad)
```
models/chumtoad.mdl
sound/ambience/disgusting.wav
sound/doors/aliendoor1.wav
```


### monster_cleansuit_scientist (CScientistCleansuit)
```
models/cleansuit_scientist.mdl
sound/scientist/sci_pain1.wav
sound/scientist/sci_pain2.wav
sound/scientist/sci_pain3.wav
sound/scientist/sci_pain4.wav
sound/scientist/sci_pain5.wav
sound/scientist/scream01.wav
sound/scientist/scream02.wav
sound/scientist/scream05.wav
sound/scientist/scream07.wav
sound/scientist/scream14.wav
sound/scientist/scream21.wav
sound/scientist/scream22.wav
```


### monster_cockroach (CRoach)
```
models/hlclassic/roach.mdl
models/roach.mdl
sound/roach/rch_die.wav
sound/roach/rch_smash.wav
sound/roach/rch_walk.wav
```


### monster_flyer (CFlockingFlyer)
```
models/boid.mdl
sound/boid/boid_alert1.wav
sound/boid/boid_alert2.wav
sound/boid/boid_idle1.wav
sound/boid/boid_idle2.wav
```


### monster_flyer_flock (CFlockingFlyerFlock)
```
models/boid.mdl
sound/boid/boid_alert1.wav
sound/boid/boid_alert2.wav
sound/boid/boid_idle1.wav
sound/boid/boid_idle2.wav
```


### monster_gargantua (CGargantua)
```
models/garg.mdl
models/hlclassic/garg.mdl
models/metalplategibs.mdl
sound/barnacle/bcl_chew1.wav
sound/bullchicken/bc_bite3.wav
sound/garg/gar_alert1.wav
sound/garg/gar_alert2.wav
sound/garg/gar_alert3.wav
sound/garg/gar_attack1.wav
sound/garg/gar_attack2.wav
sound/garg/gar_attack3.wav
sound/garg/gar_breathe1.wav
sound/garg/gar_breathe2.wav
sound/garg/gar_breathe3.wav
sound/garg/gar_flameoff1.wav
sound/garg/gar_idle1.wav
sound/garg/gar_idle2.wav
sound/garg/gar_idle3.wav
sound/garg/gar_idle4.wav
sound/garg/gar_idle5.wav
sound/garg/gar_pain1.wav
sound/garg/gar_pain2.wav
sound/garg/gar_pain3.wav
sound/garg/gar_step1.wav
sound/garg/gar_step2.wav
sound/garg/gar_stomp1.wav
sound/tentacle/te_roar1.wav
sound/weapons/mine_charge.wav
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sprites/gargeye1.spr
sprites/xbeam3.spr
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


### hvr_rocket
```
models/HVR.mdl
sound/weapons/rocket1.wav
sprites/smoke.spr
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


**WIP WIP WIP**