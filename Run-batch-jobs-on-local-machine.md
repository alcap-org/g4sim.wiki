Chen provided a tool to run batch jobs. The source code of the script is in ./bin/.

Settings for the batch should be define in a text file, like in:
https://github.com/alcap-org/g4sim/blob/master/alcap/macros/SiR2.mac

The path for output should be defined by the environment variable: $MYDATA
```bash
export MYDATA=alcap/output
```

To submit the batch, use:
```bash
bg4sim_sub -t sim -b 0 -e 1 -Y SiR2_1.30 test
```
Options are explained in: https://github.com/alcap-org/g4sim/blob/master/bin/bg4sim_sub#L56-L73

The outputs will be placed in $MYDATA/test. There are several log files and the ROOT files are *.raw. The settings of the batch are also copied over.
```bash
@nam-mac:run_config nam $ ls $MYDATA/test
0_job0.raw             configure              sim_test_0.txt.boss    sim_test_0.txt.bosslog sim_test_1.txt.bosserr
1_job0.raw             macros                 sim_test_0.txt.bosserr sim_test_1.txt.boss    sim_test_1.txt.bosslog
```
