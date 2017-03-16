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
 M_Ox            = x-position of post-step point [cm]
 *M_local_Ox*
 M_Oy            = y-position of post-step point [cm]
 *M_local_Oy*
 M_Oz            = z-position of post-step point [cm]
 *M_local_Oz*
 M_Ot            = time of post-step point [ns]
 M_x             = x-position of pre-step point [cm]
 *M_local_x*
 M_y             = y-position of pre-step point [cm]
 *M_local_y*
 M_z             = z-position of pre-step point [cm]
 *M_local_z*
 M_t             = time of pre-step point [ns]
 M_Opx           = x-momentum of post-step point [GeV]
 M_Opy           = y-momentum of post-step point [GeV]
 M_Opz           = z-momentum of post-step point [GeV]
 M_px            = x-momentum of pre-step point [GeV]
 M_py            = y-momentum of pre-step point [GeV]
 M_pz            = z-momentum of pre-step point [GeV]
 M_ox            = x-position of origin [cm]
 *M_local_ox*
 M_oy            = y-position of origin [cm]
 *M_local_oy*
 M_oz            = z-position of origin [cm]
 *M_local_oz*
 M_ot            = time of origin [ns]
 M_opx           = x-momentum of origin [GeV]
 M_opy           = y-momentum of origin [GeV]
 M_opz           = z-momentum of origin [GeV]
 M_e             = energy of post-step point(?) [GeV]
 M_edep          = energy deposited in SD (?) [GeV]
 M_edepAll       = all energy deposited in SD (?)
 M_stepL         = ???  [cm]
 M_volID         = ID of the volume the hit was triggered in
 M_volName       = name of the volume the hit was triggered in
 M_ppid          = parent particle ID(?)
 M_ptid          = parent track ID(?)
 M_oprocess      = process at origin
 M_ovolName      = volume name at origin
 M_tid           = track ID
 M_pid           = particle ID
 M_particleName  = name of the particle
 *M_charge*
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
 *i_particleName*

(Old branches which are no longer available)
 McTruth_nTracks = ???
 McTruth_pid     = particle ID
 McTruth_tid     = track ID
 McTruth_ptid    = ???
 McTruth_ppid    = ???
 McTruth_time    = time [ns]
 McTruth_px      = x-momentum [GeV]
 McTruth_py      = y-momentum [GeV]
 McTruth_pz      = z-momentum [GeV]
 McTruth_e       = energy [GeV]
 McTruth_ekin    = kinetic energy [GeV]
 McTruth_x       = x-position [cm]
 McTruth_y       = y-position [cm]
 McTruth_z       = z-position [cm]
 McTruth_charge  = charge
 McTruth_particleName = name of the particle
 McTruth_process = name of the process
 McTruth_volume  = name of the volume
```