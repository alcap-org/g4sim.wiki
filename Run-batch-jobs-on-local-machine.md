Chen provided a tool to run batch jobs. The source code of the script is in ./bin/.

Settings for the batch should be define in a text file, like in:
https://github.com/alcap-org/g4sim/blob/master/alcap/macros/SiR2.mac

The path for output should be defined by the environment variable: $MYDATA
To submit the batch:
```bash
bg4sim_sub -t sim -b 0 -e 3 -Y SiR2.mac SiR2_1.30
```
Options are shown in: https://github.com/alcap-org/g4sim/blob/master/bin/bg4sim_sub#L56-L73
The output files will be placed in $MYDATA/SiR2_1.30. There are several log files and the ROOT files are *.raw
```bash
$ls SiR2_1.30/
0_job0.raw                  macros                      sim_SiR2_1.30_0.txt.bosserr
configure                   sim_SiR2_1.30_0.txt.boss    sim_SiR2_1.30_0.txt.bosslog
```
