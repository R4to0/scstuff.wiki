# Huge Sven Co-op entity resources list

This is aimed to mappers which needs to know which resources are used by a specific entity and build its own custom global replacement file.

Remember to drop **sound/** in sound replacement files, and **sprites are 2D models**.

Some of the resources are only used at certain events, such as classic mode or friendly class.

Disclaimer: This was obtained through reverse engineering server.so lib from version 5.20 extracted from its ClassName::Precache() function and may not be 100% accurate.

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
BA_ATTACK
!BA_CUREA
!BA_CUREB
!BA_CUREC
BA_HELLO
BA_IDLE
BA_KILL
BA_MAD
BA_MORTAL
BA_OK
BA_POK
BA_PQUEST
BA_QUESTION
BA_SHOT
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
BG_ATTACK
!BG_CUREA
!BG_CUREB
!BG_CUREC
BG_HELLO
BG_IDLE
BG_KILL
BG_MAD
BG_MORTAL
BG_POK
BG_OK
BG_PQUEST
BG_QUESTION
BG_SCARED
BG_SHOT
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


### monster_generic (CGenericMonster)
Unless specified, it uses `models/loader.mdl` when called from **monster_op4loader**.


### monster_gman (CGMan)
```
models/gman.mdl
models/hlclassic/gman.mdl
```

### monster_gonome
```
models/gonome.mdl
sound/bullchicken/bc_acid1.wav
sound/bullchicken/bc_spithit1.wav
sound/bullchicken/bc_spithit2.wav
sound/gonome/gonome_death2.wav
sound/gonome/gonome_death3.wav
sound/gonome/gonome_death4.wav
sound/gonome/gonome_eat.wav
sound/gonome/gonome_idle1.wav
sound/gonome/gonome_idle2.wav
sound/gonome/gonome_idle3.wav
sound/gonome/gonome_jumpattack.wav
sound/gonome/gonome_melee1.wav
sound/gonome/gonome_melee2.wav
sound/gonome/gonome_pain1.wav
sound/gonome/gonome_pain2.wav
sound/gonome/gonome_pain3.wav
sound/gonome/gonome_pain4.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sound/zombie/zo_alert10.wav
sound/zombie/zo_alert20.wav
sound/zombie/zo_alert30.wav
sprites/blood_chnk.spr
```


### monster_grunt_ally_dead (CDeadOp4HGrunt)
```
models/hgrunt_opforf.mdl
```


### monster_grunt_ally_medic_dead (CDeadOp4HGruntMedic)
```
models/hgrunt_medic.mdl
```


### monster_grunt_ally_repel (CHGruntOp4Repel)
**monster_human_grunt_ally** entity, plus:
```
models/hgrunt_opforf.mdl
models/hgrunt_opfor.mdl
sprites/rope.spr

```


### monster_grunt_ally_torch_dead (CDeadOp4HGruntTorch)
```
models/hgrunt_torch.mdl
```


### monster_grunt_repel (CHGruntRepel)
**monster_human_grunt** entity, plus:
```
models/hgruntf.mdl
models/hgrunt.mdl
sprites/rope.spr
```


### monster_handgrenade (CGrenade)
```
models/cretegibs.mdl
models/grenade.mdl
models/hlclassic/grenade.mdl
models/hlclassic/w_grenade.mdl
models/mortarshell.mdl
models/w_grenade.mdl
sound/common/null.wav
sound/misc/bbimpact.wav
sound/weapons/debris1.wav
sound/weapons/debris2.wav
sound/weapons/debris3.wav
sound/weapons/explode3.wav
sound/weapons/explode4.wav
sound/weapons/explode5.wav
sound/weapons/grenade_hit1.wav
sound/weapons/grenade_hit2.wav
sound/weapons/grenade_hit3.wav
sound/weapons/ofmortar.wav
sound/weapons/rocket1.wav
```


### monster_headcrab (CHeadCrab)
```
models/headcrab.mdl
models/hlclassic/headcrab.mdl
sound/headcrab/hc_alert1.wav
sound/headcrab/hc_attack1.wav
sound/headcrab/hc_attack2.wav
sound/headcrab/hc_attack3.wav
sound/headcrab/hc_die1.wav
sound/headcrab/hc_die2.wav
sound/headcrab/hc_headbite.wav
sound/headcrab/hc_idle1.wav
sound/headcrab/hc_idle2.wav
sound/headcrab/hc_idle3.wav
sound/headcrab/hc_pain1.wav
sound/headcrab/hc_pain2.wav
sound/headcrab/hc_pain3.wav
```


### monster_hevsuit_dead (CDeadHEV)
```
models/player.mdl
```


### monster_hgrunt_dead (CDeadHGrunt)
```
models/hlclassic/hgrunt.mdl
models/hgrunt.mdl
```


### monster_houndeye (CHoundeye)
```
models/hlclassic/houndeye.mdl
models/houndeye.mdl
sound/houndeye/he_alert1.wav
sound/houndeye/he_alert2.wav
sound/houndeye/he_alert3.wav
sound/houndeye/he_attack1.wav
sound/houndeye/he_attack3.wav
sound/houndeye/he_blast1.wav
sound/houndeye/he_blast2.wav
sound/houndeye/he_blast3.wav
sound/houndeye/he_die1.wav
sound/houndeye/he_die2.wav
sound/houndeye/he_die3.wav
sound/houndeye/he_hunt1.wav
sound/houndeye/he_hunt2.wav
sound/houndeye/he_hunt3.wav
sound/houndeye/he_idle1.wav
sound/houndeye/he_idle2.wav
sound/houndeye/he_idle3.wav
sound/houndeye/he_pain1.wav
sound/houndeye/he_pain3.wav
sound/houndeye/he_pain4.wav
sound/houndeye/he_pain5.wav
sprites/shockwave.spr
```


### monster_human_assassin (CHAssassin)
```
models/hassassin.mdl
models/hassassinf.mdl
models/hlclassic/hassassin.mdl
models/hlclassic/shell.mdl
models/shell.mdl
sound/debris/beamstart1.wav
sound/weapons/pl_gun1.wav
sound/weapons/pl_gun2.wav
```


### monster_human_grunt (CHGrunt)
```
models/hgrunt.mdl
models/hgruntf.mdl
models/hlclassic/hgrunt.mdl
models/hlclassic/shell.mdl
models/hlclassic/shotgunshell.mdl
models/shell.mdl
models/shotgunshell.mdl
sound/hgrunt/gr_die1.wav
sound/hgrunt/gr_die2.wav
sound/hgrunt/gr_die3.wav
sound/hgrunt/gr_mgun1.wav
sound/hgrunt/gr_pain1.wav
sound/hgrunt/gr_pain2.wav
sound/hgrunt/gr_pain3.wav
sound/hgrunt/gr_pain4.wav
sound/hgrunt/gr_pain5.wav
sound/hgrunt/gr_reload1.wav
sound/hgrunt/yessir.wav
sound/hlclassic/hgrunt/gr_mgun1.wav
sound/hlclassic/hgrunt/gr_mgun2.wav
sound/hlclassic/weapons/sbarrel1.wav
sound/weapons/glauncher.wav
sound/weapons/hks1.wav
sound/weapons/hks2.wav
sound/weapons/hks3.wav
sound/weapons/m16_3round.wav
sound/weapons/sbarrel1.wav
sound/weapons/sniper_bolt1.wav
sound/weapons/sniper_fire.wav
sound/weapons/sniper_reload_first_seq.wav
sound/zombie/claw_miss2.wav
```
It also uses the following sentence groups:
```
HG_ALERT
HG_ANSWER
HG_CHARGE
HG_CHECK
HG_CLEAR
HG_COVER
HG_GREN
HG_IDLE
HG_MONST
HG_QUEST
HG_TAUNT
HG_THROW
```


### monster_human_grunt_ally (CHGruntOp4)
```
models/hgrunt_opfor.mdl
models/hgrunt_opforf.mdl
models/saw_shell.mdl
models/shell.mdl
models/shotgunshell.mdl
sound/fgrunt/death1.wav
sound/fgrunt/death2.wav
sound/fgrunt/death3.wav
sound/fgrunt/gr_pain1.wav
sound/fgrunt/gr_pain2.wav
sound/fgrunt/gr_pain3.wav
sound/fgrunt/gr_pain4.wav
sound/fgrunt/gr_pain5.wav
sound/fgrunt/medic.wav
sound/hgrunt/gr_mgun1.wav
sound/hgrunt/gr_reload1.wav
sound/weapons/glauncher.wav
sound/weapons/hks1.wav
sound/weapons/hks2.wav
sound/weapons/hks3.wav
sound/weapons/m16_3round.wav
sound/weapons/saw_fire1.wav
sound/weapons/saw_reload.wav
sound/weapons/sbarrel1.wav
sound/zombie/claw_miss2.wav
```
It also uses the following sentence groups:
```
FG_ALERT
FG_ANSWER
FG_ATTACK
FG_CHECK
FG_CLEAR
!FG_CUREA
!FG_CUREB
!FG_CUREC
FG_GREN
FG_HELLO
FG_IDLE
FG_KILL
FG_MAD
FG_MONST
FG_MORTAL
FG_OK
FG_POK
FG_QUEST
FG_QUESTION
FG_SHOT
FG_SMELL
FG_STARE
FG_STOP
FG_TAUNT
FG_THROW
FG_WAIT
FG_WOUND
```


### monster_human_grunt_ally_dead (CDeadOp4HGrunt)
```
models/hgrunt_opforf.mdl
```


### monster_human_medic_ally (CHGruntOp4Medic)
```
models/hgrunt_medic.mdl
models/hgrunt_medicf.mdl
models/shell.mdl
sound/fgrunt/death1.wav
sound/fgrunt/death2.wav
sound/fgrunt/death3.wav
sound/fgrunt/gr_pain1.wav
sound/fgrunt/gr_pain2.wav
sound/fgrunt/gr_pain3.wav
sound/fgrunt/gr_pain4.wav
sound/fgrunt/gr_pain5.wav
sound/hgrunt/gr_reload1.wav
sound/otis/ot_attack.wav
sound/zombie/claw_miss2.wav
```
It also uses the following sentence groups:
```
FG_ALERT
FG_ANSWER
FG_ATTACK
FG_CHECK
FG_CLEAR
!FG_CUREA
!FG_CUREB
!FG_CUREC
FG_GREN
FG_HELLO
FG_IDLE
FG_KILL
FG_MAD
FG_MONST
FG_MORTAL
FG_OK
FG_POK
FG_QUEST
FG_QUESTION
FG_SHOT
FG_SMELL
FG_STARE
FG_STOP
FG_TAUNT
FG_THROW
FG_WAIT
FG_WOUND
```


### monster_human_medic_ally_dead (CDeadOp4HGruntMedic)
```
models/hgrunt_medic.mdl
```


### monster_human_torch_ally (CHGruntOp4Torch)
```
models/hgrunt_torch.mdl
models/hgrunt_torchf.mdl
models/shell.mdl
sound/fgrunt/death1.wav
sound/fgrunt/death2.wav
sound/fgrunt/death3.wav
sound/fgrunt/gr_pain1.wav
sound/fgrunt/gr_pain2.wav
sound/fgrunt/gr_pain3.wav
sound/fgrunt/gr_pain4.wav
sound/fgrunt/gr_pain5.wav
sound/hgrunt/gr_mgun1.wav
sound/hgrunt/gr_reload1.wav
sound/otis/ot_attack.wav
sound/weapons/glauncher.wav
sound/zombie/claw_miss2.wav
sprites/lgtning.spr
```
It also uses the following sentence groups:
```
FG_ALERT
FG_ANSWER
FG_ATTACK
FG_CHECK
FG_CLEAR
!FG_CUREA
!FG_CUREB
!FG_CUREC
FG_GREN
FG_HELLO
FG_IDLE
FG_KILL
FG_MAD
FG_MONST
FG_MORTAL
FG_OK
FG_POK
FG_QUEST
FG_QUESTION
FG_SHOT
FG_SMELL
FG_STARE
FG_STOP
FG_TAUNT
FG_THROW
FG_WAIT
FG_WOUND
```


### monster_human_torch_ally_dead (CDeadOp4HGruntTorch)
```
models/hgrunt_torch.mdl
```


### monster_hwgrunt (CHWGrunt)
```
models/hwgrunt.mdl
models/hwgruntf.mdl
models/shell.mdl
sound/hassault/hw_spin.wav
sound/hassault/hw_spindown.wav
sound/hassault/hw_spinup.wav
sound/hgrunt/gr_die1.wav
sound/hgrunt/gr_die2.wav
sound/hgrunt/gr_die3.wav
sound/hgrunt/gr_pain1.wav
sound/hgrunt/gr_pain2.wav
sound/hgrunt/gr_pain3.wav
sound/hgrunt/gr_pain4.wav
sound/hgrunt/gr_pain5.wav
sound/hgrunt/yessir.wav
sound/minigun/hw_shoot1.wav
sound/otis/ot_attack.wav
sound/weapons/357_shot1.wav
sound/weapons/pl_gun3.wav
```
It also uses the following sentence groups:
```
HG_ALERT
HG_ANSWER
HG_CHECK
HG_CLEAR
HG_GREN
HG_IDLE
HG_QUEST
HG_TAUNT
```


### monster_hwgrunt_repel (CHWGruntRepel)
**monster_hwgrunt** entity, plus:
```
models/hwgruntf.mdl
models/hwgrunt.mdl
sprites/rope.spr
```


### monster_ichthyosaur (CIchthyosaur)
```
models/icky.mdl
sound/ichy/ichy_alert2.wav
sound/ichy/ichy_alert3.wav
sound/ichy/ichy_attack1.wav
sound/ichy/ichy_attack2.wav
sound/ichy/ichy_bite1.wav
sound/ichy/ichy_bite2.wav
sound/ichy/ichy_die2.wav
sound/ichy/ichy_die4.wav
sound/ichy/ichy_idle1.wav
sound/ichy/ichy_idle2.wav
sound/ichy/ichy_idle3.wav
sound/ichy/ichy_idle4.wav
sound/ichy/ichy_pain2.wav
sound/ichy/ichy_pain3.wav
sound/ichy/ichy_pain5.wav
```


### monster_kingpin (CKingpin)
**kingpin_crawler_beam** and **kingpin_plasma_ball** entities, plus:
```
models/kingpin.mdl
models/stickygibpink.mdl
sound/controller/con_attack1.wav
sound/controller/con_attack2.wav
sound/controller/con_attack3.wav
sound/debris/beamstart10.wav
sound/kingpin/kingpin_alert1.wav
sound/kingpin/kingpin_alert2.wav
sound/kingpin/kingpin_alert3.wav
sound/kingpin/kingpin_death1.wav
sound/kingpin/kingpin_death2.wav
sound/kingpin/kingpin_idle1.wav
sound/kingpin/kingpin_idle2.wav
sound/kingpin/kingpin_idle3.wav
sound/kingpin/kingpin_pain1.wav
sound/kingpin/kingpin_pain2.wav
sound/kingpin/kingpin_pain3.wav
sound/kingpin/port_suckin1.wav
sound/kingpin/port_suckout1.wav
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sprites/b-tele1.spr
sprites/boss_glow.spr
sprites/flare2.spr
sprites/kingpin_beam.spr
sprites/laserbeam.spr
sprites/lgtning.spr
sprites/muz4.spr
sprites/nhth1.spr
sprites/shockwave.spr
```


### monster_leech (CLeech)
```
models/leech.mdl
sound/leech/leech_alert1.wav
sound/leech/leech_alert2.wav
sound/leech/leech_bite1.wav
sound/leech/leech_bite2.wav
sound/leech/leech_bite3.wav
```


### monster_male_assassin (CMassn)
```
models/massn.mdl
models/massnf.mdl
models/shell.mdl
sound/barney/heyfella.wav
sound/barney/standguard.wav
sound/barney/stop2.wav
sound/barney/teamup2.wav
sound/hgrunt/gr_die1.wav
sound/hgrunt/gr_die2.wav
sound/hgrunt/gr_die3.wav
sound/hgrunt/gr_mgun1.wav
sound/hgrunt/gr_reload1.wav
sound/weapons/glauncher.wav
sound/weapons/hks1.wav
sound/weapons/hks2.wav
sound/weapons/hks3.wav
sound/weapons/m16_3round.wav
sound/weapons/sniper_bolt1.wav
sound/weapons/sniper_fire.wav
sound/weapons/sniper_reload_first_seq.wav
sound/zombie/claw_miss2.wav
```


### monster_medic_ally_repel (CHGruntOp4MedicRepel)
**monster_human_medic_ally** entity, plus:
```
models/hgrunt_medicf.mdl
sprites/rope.spr
```


### monster_miniturret (CMiniTurret)
```
models/miniturret.mdl
sound/debris/metal6.wav
sound/turret/tu_active2.wav
sound/turret/tu_alert.wav
sound/turret/tu_deploy.wav
sound/turret/tu_die.wav
sound/turret/tu_die2.wav
sound/turret/tu_die3.wav
sound/turret/tu_ping.wav
sound/turret/tu_search.wav
sound/turret/tu_spindown.wav
sound/turret/tu_spinup.wav
sound/weapons/hks_hl3.wav
```


### monster_mortar (CMortar)
```
sprites/lgtning.spr
```


### monster_nihilanth (CNihilanth)
**monster_alien_controller**, **monster_alien_slave** and **nihilanth_energy_ball** entities, plus:
```
models/nihilanth.mdl
sound/debris/beamstart7.wav
sound/X/x_attack1.wav
sound/X/x_attack2.wav
sound/X/x_attack3.wav
sound/X/x_ballattack1.wav
sound/X/x_die1.wav
sound/X/x_laugh1.wav
sound/X/x_laugh2.wav
sound/X/x_pain1.wav
sound/X/x_pain2.wav
sound/X/x_recharge1.wav
sound/X/x_shoot1.wav
sprites/lgtning.spr
```


### monster_op4loader (CGenericMonster)
**monster_generic** with `models/loader.mdl` model.


### monster_osprey (COsprey)
Spawn these entities:
```
monster_human_medic_ally
monster_hwgrunt
monster_male_assassin
monster_human_grunt
monster_human_grunt_ally
```
Plus, uses the following resources:
```
models/dead_osprey.mdl
models/hlclassic/osprey.mdl
models/osprey.mdl
models/osprey_enginegibs.mdl
models/osprey_tailgibs.mdl
sound/apache/ap_rotor4.wav
sound/weapons/mortarhit.wav
sprites/fexplo.spr
sprites/rope.spr
```


### monster_otis (COtis)
```
models/otis.mdl
models/otisf.mdl
models/shell.mdl
sound/barney/ba_die1.wav
sound/barney/ba_die2.wav
sound/barney/ba_die3.wav
sound/barney/ba_pain1.wav
sound/barney/ba_pain2.wav
sound/barney/ba_pain3.wav
sound/otis/ot_attack.wav
```
It also uses the following sentence groups:
```
OT_ANSWER
OT_ATTACK
!OT_CUREA
!OT_CUREB
!OT_CUREC
OT_HELLO
OT_IDLE
OT_KILL
OT_MAD
OT_MORTAL
OT_OK
OT_POK
OT_PQUEST
OT_QUESTION
OT_SCARED
OT_SHOT
OT_SMELL
OT_STARE
OT_STOP
OT_WAIT
OT_WOUND
```


### monster_otis_dead (CDeadOtis)
```
models/otis.mdl
```


### monster_pitdrone (CPitdrone)
```
models/pit_drone.mdl
models/pit_drone_gibs.mdl
models/pit_drone_spike.mdl
sound/bullchicken/bc_bite2.wav
sound/pitdrone/pit_drone_alert1.wav
sound/pitdrone/pit_drone_alert2.wav
sound/pitdrone/pit_drone_alert3.wav
sound/pitdrone/pit_drone_attack_spike1.wav
sound/pitdrone/pit_drone_die1.wav
sound/pitdrone/pit_drone_die2.wav
sound/pitdrone/pit_drone_die3.wav
sound/pitdrone/pit_drone_eat.wav
sound/pitdrone/pit_drone_idle1.wav
sound/pitdrone/pit_drone_idle2.wav
sound/pitdrone/pit_drone_idle3.wav
sound/pitdrone/pit_drone_melee_attack1.wav
sound/pitdrone/pit_drone_melee_attack2.wav
sound/pitdrone/pit_drone_pain1.wav
sound/pitdrone/pit_drone_pain2.wav
sound/pitdrone/pit_drone_pain3.wav
sound/pitdrone/pit_drone_pain4.wav
sound/weapons/xbow_hit1.wav
sound/zombie/claw_miss2.wav
sprites/pitdronespit.spr
sprites/spike_trail.spr
```


### monster_rat (CRat)
```
models/bigrat.mdl
```


### monster_robogrunt (CRobotGrunt)
```
models/chromegibs.mdl
models/computergibs.mdl
models/rgrunt.mdl
models/rgruntf.mdl
models/shell.mdl
models/shotgunshell.mdl
sound/buttons/button2.wav
sound/buttons/button3.wav
sound/debris/beamstart14.wav
sound/hgrunt/gr_mgun1.wav
sound/hgrunt/gr_reload1.wav
sound/turret/tu_die.wav
sound/turret/tu_die2.wav
sound/weapons/glauncher.wav
sound/weapons/hks1.wav
sound/weapons/hks2.wav
sound/weapons/hks3.wav
sound/weapons/m16_3round.wav
sound/weapons/sbarrel1.wav
sound/zombie/claw_miss2.wav
```
It also uses the following sentence groups:
```
RB_ALERT
RB_ANSWER
RB_CHECK
RB_CLEAR
RB_GREN
RB_IDLE
RB_MONST
RB_QUEST
RB_TAUNT
RB_THROW
```


### monster_robogrunt_dead (CDeadRobotGrunt)
```
models/rgrunt.mdl
```


### monster_robogrunt_repel (CRobotGruntRepel)
**monster_robogrunt** entity, plus:
```
sprites/rope.spr
```


### monster_satchel (CSatchelCharge)
```
models/grenade.mdl
sound/weapons/g_bounce1.wav
sound/weapons/g_bounce2.wav
sound/weapons/g_bounce3.wav
```


### monster_scientist (CScientist)
```
models/hlclassic/scientist.mdl
models/scientist.mdl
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

It also uses the following sentence groups:
```
SC_ANSWER
!SC_CUREA
!SC_CUREB
!SC_CUREC
SC_DEADALLY
SC_FEAR
SC_HEAL
SC_HELLO
SC_IDLE
SC_MORTAL
SC_OK
SC_PHELLO
SC_PIDLE
SC_PLFEAR
SC_POK
SC_PQUEST
SC_QUESTION
SC_REVIVE
SC_SCARED
SC_SCREAM
SC_SMELL
SC_STARE
SC_STOP
SC_WAIT
SC_WOUND
```


### monster_scientist_dead (CDeadScientist)
```
models/hlclassic/scientist.mdl
models/scientist.mdl
```


### monster_sentry (CSentry)
```
models/chromegibs.mdl
models/computergibs.mdl
models/sentry.mdl
sound/debris/beamstart14.wav
sound/debris/metal6.wav
sound/turret/tu_active2.wav
sound/turret/tu_alert.wav
sound/turret/tu_deploy.wav
sound/turret/tu_die.wav
sound/turret/tu_die2.wav
sound/turret/tu_die3.wav
sound/turret/tu_ping.wav
sound/turret/tu_search.wav
sound/turret/tu_spindown.wav
sound/turret/tu_spinup.wav
sound/weapons/hks_hl3.wav
```


### monster_shockroach (CShockRoach)
```
models/w_shock_rifle.mdl
sound/shockroach/shock_bite.wav
sound/shockroach/shock_die.wav
sound/shockroach/shock_flinch.wav
sound/shockroach/shock_idle1.wav
sound/shockroach/shock_idle2.wav
sound/shockroach/shock_idle3.wav
sound/shockroach/shock_jump1.wav
sound/shockroach/shock_jump2.wav
sound/shockroach/shock_walk.wav
sound/weapons/shock_discharge.wav
sprites/blueflare1.spr
```


### monster_shocktrooper (CShocktrooper)
**monster_shockroach**, **shock_beam** and **sporegrenade** entities, plus:
```
models/strooper.mdl
models/strooper_gibs.mdl
sound/shocktrooper/shock_fire.wav
sound/shocktrooper/shock_trooper_die1.wav
sound/shocktrooper/shock_trooper_die2.wav
sound/shocktrooper/shock_trooper_die3.wav
sound/shocktrooper/shock_trooper_pain1.wav
sound/shocktrooper/shock_trooper_pain2.wav
sound/shocktrooper/shock_trooper_pain4.wav
sound/shocktrooper/shock_trooper_pain5.wav
sound/zombie/claw_miss2.wav
sprites/muzzle_shock.spr
```


### monster_sitting_scientist (CSittingScientist)
```
models/hlclassic/scientist.mdl
models/scientist.mdl
```


### monster_snark (CSqueakGrenade)
```
models/hlclassic/w_squeak.mdl
models/w_squeak.mdl
sound/common/bodysplat.wav
sound/squeek/sqk_blast1.wav
sound/squeek/sqk_deploy1.wav
sound/squeek/sqk_die1.wav
sound/squeek/sqk_hunt1.wav
sound/squeek/sqk_hunt2.wav
sound/squeek/sqk_hunt3.wav
```


### monster_sqknest (CSqkNest)
**monster_snark** entity, plus:
```
models/fleshgibs.mdl
models/w_sqknest.mdl
sound/debris/bustflesh1.wav
sound/debris/bustflesh2.wav
sound/debris/flesh1.wav
sound/debris/flesh2.wav
sound/debris/flesh3.wav
sound/debris/flesh5.wav
sound/debris/flesh6.wav
sound/debris/flesh7.wav
```


### monster_stukabat (CStukabat)
```
models/stukabat.mdl
sound/headcrab/hc_headbite.wav
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
```


### monster_tentacle (CTentacle)
```
models/hlclassic/tentacle2.mdl
models/tentacle2.mdl
sound/ambience/flies.wav
sound/ambience/squirm2.wav
sound/player/pl_dirt1.wav
sound/player/pl_dirt2.wav
sound/player/pl_dirt3.wav
sound/player/pl_dirt4.wav
sound/player/pl_dirt5.wav
sound/player/pl_dirt6.wav
sound/player/pl_dirt7.wav
sound/player/pl_dirt8.wav
sound/player/pl_slosh1.wav
sound/player/pl_slosh2.wav
sound/player/pl_slosh3.wav
sound/player/pl_slosh4.wav
sound/tentacle/te_alert1.wav
sound/tentacle/te_alert2.wav
sound/tentacle/te_flies1.wav
sound/tentacle/te_move1.wav
sound/tentacle/te_move2.wav
sound/tentacle/te_roar1.wav
sound/tentacle/te_roar2.wav
sound/tentacle/te_search1.wav
sound/tentacle/te_search2.wav
sound/tentacle/te_sing1.wav
sound/tentacle/te_sing2.wav
sound/tentacle/te_squirm2.wav
sound/tentacle/te_strike1.wav
sound/tentacle/te_strike2.wav
sound/tentacle/te_swing1.wav
sound/tentacle/te_swing2.wav
```


### monster_tentaclemaw (CTentacleMaw)
```
models/maw.mdl
```


### monster_torch_ally_repel (CHGruntOp4TorchRepel)
**monster_human_torch_ally** entity, plus:
```
models/hgrunt_torchf.mdl
models/hgrunt_torch.mdl
sprites/rope.spr
```


### monster_tripmine (CTripmineGrenade)
```
models/hlclassic/w_tripmine.mdl
models/w_tripmine.mdl
sound/weapons/mine_activate.wav
sound/weapons/mine_charge.wav
sound/weapons/mine_deploy.wav
```


### monster_turret (CTurret)
```
models/turret.mdl
sound/debris/metal6.wav
sound/turret/tu_active2.wav
sound/turret/tu_alert.wav
sound/turret/tu_deploy.wav
sound/turret/tu_die.wav
sound/turret/tu_die2.wav
sound/turret/tu_die3.wav
sound/turret/tu_fire1.wav
sound/turret/tu_ping.wav
sound/turret/tu_search.wav
sound/turret/tu_spindown.wav
sound/turret/tu_spinup.wav
sprites/flare3.spr
```


### monster_vortigaunt (CISlave)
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
sound/sprites/lgtning.spr
sound/weapons/cbar_miss1.wav
sound/weapons/electro4.wav
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sound/zombie/zo_pain2.wav
```

It also uses the following sentence groups:
```
SLV_ALERT
SLV_IDLE
```


### monster_zombie (CZombie)
```
models/hlclassic/zombie.mdl
models/zombie.mdl
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sound/zombie/zo_alert10.wav
sound/zombie/zo_alert20.wav
sound/zombie/zo_alert30.wav
sound/zombie/zo_attack1.wav
sound/zombie/zo_attack2.wav
sound/zombie/zo_idle1.wav
sound/zombie/zo_idle2.wav
sound/zombie/zo_idle3.wav
sound/zombie/zo_idle4.wav
sound/zombie/zo_pain1.wav
sound/zombie/zo_pain2.wav
```


### monster_zombie_barney (CZombieBarney)
```
models/zombie_barney.mdl
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sound/zombie/zo_alert10.wav
sound/zombie/zo_alert20.wav
sound/zombie/zo_alert30.wav
sound/zombie/zo_attack1.wav
sound/zombie/zo_attack2.wav
sound/zombie/zo_idle1.wav
sound/zombie/zo_idle2.wav
sound/zombie/zo_idle3.wav
sound/zombie/zo_idle4.wav
sound/zombie/zo_pain1.wav
sound/zombie/zo_pain2.wav
```


### monster_zombie_soldier (CZombieSoldier)
```
models/zombie_soldier.mdl
sound/zombie/claw_miss1.wav
sound/zombie/claw_miss2.wav
sound/zombie/claw_strike1.wav
sound/zombie/claw_strike2.wav
sound/zombie/claw_strike3.wav
sound/zombie/zo_alert10.wav
sound/zombie/zo_alert20.wav
sound/zombie/zo_alert30.wav
sound/zombie/zo_attack1.wav
sound/zombie/zo_attack2.wav
sound/zombie/zo_idle1.wav
sound/zombie/zo_idle2.wav
sound/zombie/zo_idle3.wav
sound/zombie/zo_idle4.wav
sound/zombie/zo_pain1.wav
sound/zombie/zo_pain2.wav
```


## Weapons
TODO


## Projectiles


### controller_energy_ball (CControllerZapBall)
```
sprites/xspark4.spr
```


### controller_head_ball (CControllerHeadBall)
```
sound/debris/zap4.wav
sound/weapons/electro4.wav
sprites/xspark1.spr
```


### gonomespit (CGonomeSpit)
```
sound/bullchicken/bc_acid1.wav
sound/bullchicken/bc_spithit1.wav
sound/bullchicken/bc_spithit2.wav
sprites/blood_chnk.spr
```


### hornet (CHornet)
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


### hvr_rocket (CApacheHVR)
```
models/HVR.mdl
sound/weapons/rocket1.wav
sprites/smoke.spr
```


### kingpin_crawler_beam (CKingpinCrawlerBeam)
```
sound/debris/beamstart14.wav
sprites/lgtning.spr
sprites/muz7.spr
```


### kingpin_plasma_ball (CKingpinPlasmaBall)
```
sound/kingpin/kingpin_seeker_amb.wav
sound/tor/tor-staff-discharge.wav
sprites/laserbeam.spr
sprites/nhth1.spr
sprites/shockwave.spr
```


### nihilanth_energy_ball (CNihilanthHVR)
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

]
### shock_beam (CShockEffect)
```
models/shock_effect.mdl
sound/weapons/shock_impact.wav
sprites/lgtning.spr
sprites/redflare2.spr
```


### sporegrenade (CSporeGrenade)
```
models/spore.mdl
sound/weapons/splauncher_impact.wav
sound/weapons/spore_hit1.wav
sprites/glow01.spr
sprites/pitdronespit.spr
sprites/spore_exp_01.spr
sprites/spore_exp_c_01.spr
```


### squidspit (CSquidSpit)
```
sound/bullchicken/bc_acid1.wav
sound/bullchicken/bc_spithit1.wav
sound/bullchicken/bc_spithit2.wav
sprites/bigspit.spr
```