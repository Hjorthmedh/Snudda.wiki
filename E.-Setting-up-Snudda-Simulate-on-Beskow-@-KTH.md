First create your miniconda environment on Beskow:


Since git does not work on the compute nodes, first manually download Neuron:

```
mkdir /cfs/klemming/nobackup/${USER:0:1}/$USER/local/beskow
pushd /cfs/klemming/nobackup/${USER:0:1}/$USER/local/beskow
git clone https://github.com/neuronsimulator/nrn -b 8.0.0
popd
```

Then to install Snudda and to compile NEURON run:

```
sbatch Beskow_install.job
```

Setup a symbolic link to your favourite mechanisms from the ```Snudda/examples/parallel```directory:

```
ln -s /cfs/klemming/nobackup/"${USER:0:1}"/$USER/Snudda/snudda/data/neurons/mechanisms
```

Then to run a Snudda simulation:

```
sbatch Beskow_simulate.job
```

If you need to change the installation path, then update the line: 
```
L=/cfs/klemming/nobackup/${USER:0:1}/$USER/local/$SNIC_RESOURCE
```
which exists in ```Beskow_install.sh```, ```Miniconda_install.sh``` and ```activate_miniconda.sh```.
