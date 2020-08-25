# Install of ab1-quality

This system is designed to run on a Windows system. In my implementation, I use a Windows system with conda installed (miniconda or the full Anaconda) and use that to produce a standalone program that does not need conda installed on the system. 

## Preparing standalone installation
This is to be done on the Windows system that will be making the standalone program.
1. Install [miniconda](https://docs.conda.io/en/latest/miniconda.html) or [anaconda](https://docs.anaconda.com/anaconda/install/windows/). The version you install can either use Python2 or Python3. ab1-quality currently uses Python2 (update is planned), but either install will work because we will create a python2 conda environment. For 64 vs 32-bit, (I believe) you should choose the same version as the system that will be running the standalone program.