First create your miniconda environment on Beskow:

In ```Snudda/examples/parallel``` run:

```./Miniconda_install.sh```

Since git does not work on the compute nodes, first manually download Neuron:

```
mkdir /cfs/klemming/nobackup/${USER:0:1}/$USER/local/beskow/build
pushd /cfs/klemming/nobackup/${USER:0:1}/$USER/local/beskow/build
git clone https://github.com/neuronsimulator/nrn -b 8.0.0
popd
```

Then run:

```
sbatch ./Beskow_install.sh
```

