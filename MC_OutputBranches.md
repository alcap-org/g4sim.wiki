Monte Carlo Output Branches (In Progress)
============================
In general the branches follow the following structure:
```
MonitorName_variable
```
where the prefixes to the variable are defined as:
```
o: value at the origin of the track that triggered the hit
O: value at the post-step point of the step that triggered the hit
neither: value at the pre-step point of the step that triggered the hit
```

Here are the list of output branches and what they mean:

```
 M_nHits         = number of hits in entry(?)
 M_Ox            = x-position of post-step point
 M_Oy            = y-position of post-step point
 M_Oz            = z-position of post-step point
 M_Ot            = time of post-step point
 M_x             = x-position of pre-step point
 M_y             = y-position of pre-step point
 M_z             = z-position of pre-step point
 M_t             = time of pre-step point
 M_Opx           = x-momentum of post-step point
 M_Opy           = y-momentum of post-step point
 M_Opz           = z-momentum of post-step point
 M_px            = x-momentum of pre-step point
 M_py            = y-momentum of pre-step point
 M_pz            = z-momentum of pre-step point
 M_ox            = x-position of origin
 M_oy            = y-position of origin
 M_oz            = z-position of origin
 M_ot            = time of origin
 M_opx           = x-momentum of origin
 M_opy           = y-momentum of origin
 M_opz           = z-momentum of origin
 M_e             = energy of post-step point(?)
 M_edep          = energy deposited in SD (?)
 M_edepAll       = all energy deposited in SD (?)
 M_stepL         = ???
 M_volID         = ID of the volume the hit was triggered in
 M_volName       = name of the volume the hit was triggered in
 M_ppid          = parent particle ID(?)
 M_ptid          = parent track ID(?)
 M_oprocess      = process at origin
 M_ovolName      = volume name at origin
 M_tid           = track ID
 M_pid           = particle ID
 M_particleName  = name of the particle
 M_stopped       = ???
 M_stop_time     = ???
 run_num         = run number (the same for all entries in a run)
 evt_num         = event (AKA entry) number
 R0              = ???
 R1              = ???
 ipx             = ???
 ipy             = ???
 ipz             = ???
 weight          = weight of this event
 McTruth_nTracks = ???
 McTruth_pid     = particle ID
 McTruth_tid     = track ID
 McTruth_ptid    = ???
 McTruth_ppid    = ???
 McTruth_time    = time
 McTruth_px      = x-momentum
 McTruth_py      = y-momentum
 McTruth_pz      = z-momentum
 McTruth_e       = energy
 McTruth_ekin    = kinetic energy
 McTruth_x       = x-position
 McTruth_y       = y-position
 McTruth_z       = z-position
 McTruth_charge  = charge
 McTruth_particleName = name of the particle
 McTruth_process = name of the process
 McTruth_volume  = name of the volume
```