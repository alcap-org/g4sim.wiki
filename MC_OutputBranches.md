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
 M_local_Ox      = x-position local (volume) post-step point [cm]
 M_Oy            = y-position of post-step point [cm]
 M_local_Oy
 M_Oz            = z-position of post-step point [cm]
 M_local_Oz
 M_Ot            = time of post-step point [ns]
 M_x             = x-position of pre-step point [cm]
 M_local_x       = x-position local (volume) pre-step point [cm]
 M_y             = y-position of pre-step point [cm]
 M_local_y
 M_z             = z-position of pre-step point [cm]
 M_local_z
 M_t             = time of pre-step point [ns]
 M_Opx           = x-momentum of post-step point [GeV]
 M_Opy           = y-momentum of post-step point [GeV]
 M_Opz           = z-momentum of post-step point [GeV]
 M_px            = x-momentum of pre-step point [GeV]
 M_py            = y-momentum of pre-step point [GeV]
 M_pz            = z-momentum of pre-step point [GeV]
 M_ox            = x-position of origin [cm]
 M_local_ox      = x-position local (volume) of vertex
 M_oy            = y-position of origin [cm]
 M_local_oy
 M_oz            = z-position of origin [cm]
 M_local_oz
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
 M_charge
 M_stopped       = ???
 M_stop_time     = ???
 run_num         = run number (the same for all entries in a run)
 evt_num         = event (AKA entry) number
 R0              = ???
 R1              = ???
 i_px             = ???
 i_py             = ???
 i_pz             = ???
 weight          = weight of this event
 i_particleName
```
(Old branches which are no longer available)
```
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
Output of tree.Print()
```
******************************************************************************
*Tree    :tree      : tree                                                   *
*Entries :   100000 : Total =       384120843 bytes  File  Size =  171548027 *
*        :          : Tree compression factor =   2.24                       *
******************************************************************************
*Br    0 :M_nHits   : M_nHits/I                                              *
*Entries :   100000 : Total  Size=     401074 bytes  File Size  =     106149 *
*Baskets :        8 : Basket Size=      68608 bytes  Compression=   3.77     *
*............................................................................*
*Br    1 :M_Ox      : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254894 bytes  File Size  =    6589153 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.25     *
*............................................................................*
*Br    2 :M_local_Ox : vector<double>                                        *
*Entries :   100000 : Total  Size=    8255254 bytes  File Size  =    6712910 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   1.23     *
*............................................................................*
*Br    3 :M_Oy      : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254894 bytes  File Size  =    6700747 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.23     *
*............................................................................*
*Br    4 :M_local_Oy : vector<double>                                        *
*Entries :   100000 : Total  Size=    8255254 bytes  File Size  =    6703837 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   1.23     *
*............................................................................*
*Br    5 :M_Oz      : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254894 bytes  File Size  =    4061578 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   2.03     *
*............................................................................*
*Br    6 :M_local_Oz : vector<double>                                        *
*Entries :   100000 : Total  Size=    8255254 bytes  File Size  =    3426232 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   2.41     *
*............................................................................*
*Br    7 :M_Ot      : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254894 bytes  File Size  =    6129053 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.35     *
*............................................................................*
*Br    8 :M_x       : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254834 bytes  File Size  =    5219109 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.58     *
*............................................................................*
*Br    9 :M_local_x : vector<double>                                         *
*Entries :   100000 : Total  Size=    8255194 bytes  File Size  =    5394270 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   1.53     *
*............................................................................*
*Br   10 :M_y       : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254834 bytes  File Size  =    5342554 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.54     *
*............................................................................*
*Br   11 :M_local_y : vector<double>                                         *
*Entries :   100000 : Total  Size=    8255194 bytes  File Size  =    5392914 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   1.53     *
*............................................................................*
*Br   12 :M_z       : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254834 bytes  File Size  =    2651028 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   3.11     *
*............................................................................*
*Br   13 :M_local_z : vector<double>                                         *
*Entries :   100000 : Total  Size=    8255194 bytes  File Size  =    2028648 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   4.07     *
*............................................................................*
*Br   14 :M_t       : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254834 bytes  File Size  =    4944806 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.67     *
*............................................................................*
*Br   15 :M_Opx     : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254954 bytes  File Size  =    4435602 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.86     *
*............................................................................*
*Br   16 :M_Opy     : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254954 bytes  File Size  =    4434968 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.86     *
*............................................................................*
*Br   17 :M_Opz     : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254954 bytes  File Size  =    4437919 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.86     *
*............................................................................*
*Br   18 :M_px      : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254894 bytes  File Size  =    6335467 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.30     *
*............................................................................*
*Br   19 :M_py      : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254894 bytes  File Size  =    6335107 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.30     *
*............................................................................*
*Br   20 :M_pz      : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254894 bytes  File Size  =    6333331 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.30     *
*............................................................................*
*Br   21 :M_ox      : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254894 bytes  File Size  =    2052806 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   4.02     *
*............................................................................*
*Br   22 :M_local_ox : vector<double>                                        *
*Entries :   100000 : Total  Size=    8255254 bytes  File Size  =    2536125 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   3.25     *
*............................................................................*
*Br   23 :M_oy      : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254894 bytes  File Size  =    2058030 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   4.01     *
*............................................................................*
*Br   24 :M_local_oy : vector<double>                                        *
*Entries :   100000 : Total  Size=    8255254 bytes  File Size  =    2330780 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   3.54     *
*............................................................................*
*Br   25 :M_oz      : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254894 bytes  File Size  =    2043263 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   4.04     *
*............................................................................*
*Br   26 :M_local_oz : vector<double>                                        *
*Entries :   100000 : Total  Size=    8255254 bytes  File Size  =    2479238 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   3.33     *
*............................................................................*
*Br   27 :M_ot      : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254894 bytes  File Size  =    2455648 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   3.36     *
*............................................................................*
*Br   28 :M_opx     : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254954 bytes  File Size  =    6191696 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.33     *
*............................................................................*
*Br   29 :M_opy     : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254954 bytes  File Size  =    6191446 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.33     *
*............................................................................*
*Br   30 :M_opz     : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254954 bytes  File Size  =    6191861 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.33     *
*............................................................................*
*Br   31 :M_ekin    : vector<double>                                         *
*Entries :   100000 : Total  Size=    8255014 bytes  File Size  =    4534229 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.82     *
*............................................................................*
*Br   32 :M_e       : vector<double>                                         *
*Entries :   100000 : Total  Size=    8254834 bytes  File Size  =    4545271 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   1.82     *
*............................................................................*
*Br   33 :M_edep    : vector<double>                                         *
*Entries :   100000 : Total  Size=    8255014 bytes  File Size  =    2419269 *
*Baskets :       56 : Basket Size=    1440768 bytes  Compression=   3.41     *
*............................................................................*
*Br   34 :M_edepAll : vector<double>                                         *
*Entries :   100000 : Total  Size=    8255194 bytes  File Size  =    2419735 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   3.41     *
*............................................................................*
*Br   35 :M_stepL   : vector<double>                                         *
*Entries :   100000 : Total  Size=    8255074 bytes  File Size  =    5956490 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   1.39     *
*............................................................................*
*Br   36 :M_volID   : vector<int>                                            *
*Entries :   100000 : Total  Size=    4828710 bytes  File Size  =     691468 *
*Baskets :       38 : Basket Size=     841216 bytes  Compression=   6.98     *
*............................................................................*
*Br   37 :M_volName : vector<string>                                         *
*Entries :   100000 : Total  Size=   12766577 bytes  File Size  =    1064356 *
*Baskets :       79 : Basket Size=    2256896 bytes  Compression=  11.99     *
*............................................................................*
*Br   38 :M_ppid    : vector<int>                                            *
*Entries :   100000 : Total  Size=    4828668 bytes  File Size  =     841922 *
*Baskets :       38 : Basket Size=     841216 bytes  Compression=   5.73     *
*............................................................................*
*Br   39 :M_ptid    : vector<int>                                            *
*Entries :   100000 : Total  Size=    4828668 bytes  File Size  =     896792 *
*Baskets :       38 : Basket Size=     841216 bytes  Compression=   5.38     *
*............................................................................*
*Br   40 :M_oprocess : vector<string>                                        *
*Entries :   100000 : Total  Size=   13251115 bytes  File Size  =    1017283 *
*Baskets :       83 : Basket Size=    2293760 bytes  Compression=  13.02     *
*............................................................................*
*Br   41 :M_ovolName : vector<string>                                        *
*Entries :   100000 : Total  Size=   12813481 bytes  File Size  =     863747 *
*Baskets :       79 : Basket Size=    2265088 bytes  Compression=  14.83     *
*............................................................................*
*Br   42 :M_tid     : vector<int>                                            *
*Entries :   100000 : Total  Size=    4828626 bytes  File Size  =    1573391 *
*Baskets :       38 : Basket Size=     841216 bytes  Compression=   3.07     *
*............................................................................*
*Br   43 :M_pid     : vector<int>                                            *
*Entries :   100000 : Total  Size=    4828626 bytes  File Size  =     916468 *
*Baskets :       38 : Basket Size=     841216 bytes  Compression=   5.27     *
*............................................................................*
*Br   44 :M_particleName : vector<string>                                    *
*Entries :   100000 : Total  Size=    5889524 bytes  File Size  =     978813 *
*Baskets :       43 : Basket Size=    1022464 bytes  Compression=   6.02     *
*............................................................................*
*Br   45 :M_charge  : vector<int>                                            *
*Entries :   100000 : Total  Size=    4828752 bytes  File Size  =     723122 *
*Baskets :       38 : Basket Size=     841216 bytes  Compression=   6.68     *
*............................................................................*
*Br   46 :M_stopped : vector<int>                                            *
*Entries :   100000 : Total  Size=    4828794 bytes  File Size  =     600535 *
*Baskets :       38 : Basket Size=     841216 bytes  Compression=   8.04     *
*............................................................................*
*Br   47 :M_stop_time : vector<double>                                       *
*Entries :   100000 : Total  Size=    8255314 bytes  File Size  =    1062937 *
*Baskets :       56 : Basket Size=    1441280 bytes  Compression=   7.77     *
*............................................................................*
*Br   48 :run_num   : run_num/I                                              *
*Entries :   100000 : Total  Size=     401074 bytes  File Size  =       2833 *
*Baskets :        8 : Basket Size=      68608 bytes  Compression= 141.40     *
*............................................................................*
*Br   49 :evt_num   : evt_num/I                                              *
*Entries :   100000 : Total  Size=     401074 bytes  File Size  =     140314 *
*Baskets :        8 : Basket Size=      68608 bytes  Compression=   2.85     *
*............................................................................*
*Br   50 :R0        : R0/I                                                   *
*Entries :   100000 : Total  Size=     401014 bytes  File Size  =     400552 *
*Baskets :        8 : Basket Size=      68608 bytes  Compression=   1.00     *
*............................................................................*
*Br   51 :R1        : R1/I                                                   *
*Entries :   100000 : Total  Size=     401014 bytes  File Size  =     400552 *
*Baskets :        8 : Basket Size=      68608 bytes  Compression=   1.00     *
*............................................................................*
*Br   52 :i_px      : i_px/D                                                 *
*Entries :   100000 : Total  Size=     801208 bytes  File Size  =       4522 *
*Baskets :       10 : Basket Size=     137728 bytes  Compression= 177.07     *
*............................................................................*
*Br   53 :i_py      : i_py/D                                                 *
*Entries :   100000 : Total  Size=     801208 bytes  File Size  =       4522 *
*Baskets :       10 : Basket Size=     137728 bytes  Compression= 177.07     *
*............................................................................*
*Br   54 :i_pz      : i_pz/D                                                 *
*Entries :   100000 : Total  Size=     801208 bytes  File Size  =       5412 *
*Baskets :       10 : Basket Size=     137728 bytes  Compression= 147.95     *
*............................................................................*
*Br   55 :i_x       : i_x/D                                                  *
*Entries :   100000 : Total  Size=     801194 bytes  File Size  =     544298 *
*Baskets :       10 : Basket Size=     137728 bytes  Compression=   1.47     *
*............................................................................*
*Br   56 :i_y       : i_y/D                                                  *
*Entries :   100000 : Total  Size=     801194 bytes  File Size  =     530567 *
*Baskets :       10 : Basket Size=     137728 bytes  Compression=   1.51     *
*............................................................................*
*Br   57 :i_z       : i_z/D                                                  *
*Entries :   100000 : Total  Size=     801194 bytes  File Size  =       5362 *
*Baskets :       10 : Basket Size=     137728 bytes  Compression= 149.33     *
*............................................................................*
*Br   58 :weight    : weight/D                                               *
*Entries :   100000 : Total  Size=     801236 bytes  File Size  =       5446 *
*Baskets :       10 : Basket Size=     137728 bytes  Compression= 147.03     *
*............................................................................*
*Br   59 :i_particleName : string                                            *
*Entries :   100000 : Total  Size=     802187 bytes  File Size  =     125162 *
*Baskets :       17 : Basket Size=     138240 bytes  Compression=   6.40     *
*............................................................................*
```