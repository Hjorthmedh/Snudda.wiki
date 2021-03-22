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

When asked for installation location, make sure to put Miniconda on the csf filesystem, e.g: ```/cfs/klemming/nobackup/h/hjorth/miniconda3-tegner```

Make sure this is in your .bashrc:

```
export PATH="/cfs/klemming/nobackup/h/hjorth/miniconda3-tegner/bin:$PATH"
```

For me the ```.bashrc``` files does not seem to execute, so I manually run:

```
eval "$(/cfs/klemming/nobackup/h/hjorth/miniconda3-tegner/bin/conda shell.bash hook)"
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