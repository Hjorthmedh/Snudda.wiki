Log on to Tegner:
```
kinit --forwardable hjorth@NADA.KTH.SE
ssh -X -o GSSAPIDelegateCredentials=yes -o GSSAPIKeyExchange=yes -o GSSAPIAuthentication=yes hjorth@tegner.pdc.kth.se
```

Get the latest version of Snudda:
```
git clone https://github.com/Hjorthmedh/Snudda.git
```

or

```
git clone git@github.com:Hjorthmedh/Snudda.git
```

In the ```Snudda/examples/parallel``` folder run:
```
./Tegner_install.sh
```

If you need to change the installation path, then you update the line: 
```
L=/cfs/klemming/nobackup/${USER:0:1}/$USER/local/$SNIC_RESOURCE
```
which exists in ```Tegner_install.sh```, ```Miniconda_install.sh```, ```activate_miniconda.sh```, ```Tegner_runSnudda.job```.

## Test your Snudda installation on Tegner

To generate a test network, in the ```Snudda/examples/parallel``` folder run:

```
sbatch Tegner_runSnudda.job
```

You can check the queueing of your job using 

```squeue -u <yourusername>```

When the job starts, Snudda log files will appear after a few minutes here:

```ls -lrt ../../networks/TegnerNetwork/log```

You can also find slurm log files in the ```Snudda/examples/parallel/save/``` folder


If you for some reason want to start the conda environment on the local login node:
```
source activate_miniconda.sh
conda activate
```
