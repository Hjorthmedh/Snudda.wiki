Log on to Tegner:
```
kinit --forwardable hjorth@NADA.KTH.SE
ssh -X -o GSSAPIDelegateCredentials=yes -o GSSAPIKeyExchange=yes -o GSSAPIAuthentication=yes hjorth@tegner.pdc.kth.se
```

Download Miniconda from https://docs.conda.io/en/latest/miniconda.html

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

Make the file executable: 

```
chmod u+x Miniconda3-latest-Linux-x86_64.sh
```

Run the installation script: 

```
./Miniconda3-latest-Linux-x86_64.sh
```

When asked for installation location, make sure to put Miniconda on the csf filesystem, e.g: ```/cfs/klemming/nobackup/${USER:0:1}/$USER/local/tegner/miniconda3```

On Tegner ```.bashrc``` is not run, instead they use ```.profile```. So you need to copy setup commands from ```.bashrc```to ```.profile```. Alternative, just paste the following into your ```.profile``` file:
```
module load snic-env
L=/cfs/klemming/nobackup/${USER:0:1}/$USER/local/$SNIC_RESOURCE

__conda_setup="$('$L/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"

if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "$L/miniconda3/etc/profile.d/conda.sh" ]; then
        . "$L/miniconda3/etc/profile.d/conda.sh"
    else
        export PATH="$L/miniconda3/bin:$PATH"
    fi
fi
unset __conda_setup
```

Start conda environment
```
conda activate
```

Get the latest version of Snudda:
```
git clone git@github.com:Hjorthmedh/Snudda.git
```

On Tegner you need to load the following modules to compile mpi4py
```
module load gcc/9.2.0
module load openmpi/4.1-gcc-9.2
```

Install the dependencies:
```
cd Snudda
pip install -r requirements.txt 
```