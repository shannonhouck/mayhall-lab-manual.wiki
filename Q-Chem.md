# Running Q-Chem On The Cluster

Add the following to the .bashrc file in your home directory:
```
# Set up QChem
export GROUP=/groups/nmayhall_lab/
export PATH=$GROUP/scripts:$PATH
export qcSoft="/home/nmayhall/newriver/qcSoftware"
```

# Running Q-Chem 4

To run with Q-Chem 4, add a file called `bashrc.qchem.svn-casman` to your home directory containing the following:
```
export QCPATH="$qcSoft/qchem"
export QC="$QCPATH/qchem.svn-casman"
export QC_EXT_LIBS="$QCPATH/qc_ext_libs"
export QCSCRATCH="$HOME/.qchem_scratch/"
export QCAUX="$QCPATH/qcaux"
export PATH=$PATH:$QC/bin:$QC/bin/perl
```
Then, either source this file yourself, or add the following line to your `~/.bashrc` to load it by default with each new session:
```
source $HOME/bashrc.qchem.svn-casman
```

# Running Q-Chem 5.2 Beta (librassf)

We also have a beta version of the librassf Q-Chem 5.2 branch installed in our group folder on the cluster. To run it, make a file called `bashrc.qchem.librassf` in your home directory and fill it with the following:
```
export qcSoft="/groups/nmayhall_lab/"
export QCPATH="$qcSoft/qchem5"
export QC="$QCPATH/qchem.librassf-dev"
export QC_EXT_LIBS="$qcSoft/qchem/qc_ext_libs"
export QCSCRATCH="$HOME/.qchem_scratch/"
export QCAUX="$QCPATH/qcaux"
export PATH=$PATH:$QC/bin:$QC/bin/perl
```
Then, either source this file yourself, or add the following line to your `~/.bashrc` to load it by default with each new session:
```
source $HOME/bashrc.qchem.librassf
```

# Sample Submission Script

A sample submission script for Q-Chem 4:
```
#PBS -l walltime=00:000:05:00
#PBS -l nodes=1:ppn=24
#PBS -l mem=120GB
#PBS -q nmayhall_lab
#PBS -A qcvt_doe
#PBS -W group_list=nmayhall_lab

# load environment
source $HOME/bashrc.qchem.svn-casman

# Do calculation
cd $PBS_O_WORKDIR
qchem input.in

exit;
```
To run with Q-Chem 5, just source the appropriate version of the `bashrc.qchem` file.