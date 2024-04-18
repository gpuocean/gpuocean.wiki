These instructions apply specifically for very new GPUs where we encounter some backward compatibility issues...

- Install Ubuntu 20.04 LTS (the necessary cuda version does not allow for a later LTS)
- Install gcc-8 and g++-8 (the necessary cuda version does not allow for a later gcc)
```
sudo apt install gcc-8 g++-8
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-8 30
sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc 30
```
- Install latest nvidia driver for the graphic card, e.g.
```
sudo apt install ubuntu-desktop
sudo apt install nvidia-driver-535 nvidia-dkms-535
```
- Install cuda 11.1 (with a small detour since the keys have changed)
```
wget https://developer.download.nvidia.com/compute/cuda/11.1.0/local_installers/cuda-repo-ubuntu2004-11-1-local_11.1.0-455.23.05-1_amd64.deb
sudo dpkg -i cuda-repo-ubuntu2004-11-1-local_11.1.0-455.23.05-1_amd64.deb
sudo apt-key add /var/cuda-repo-ubuntu2004-11-1-local/7fa2af80.pub
sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/3bf863cc.pub
sudo add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/ /"
sudo apt-get install cuda-11-1
```
- Add cuda to the path in the `.bashrc`
```
export PATH=/usr/local/cuda-11.1/bin${PATH:+:${PATH}}
```
- Install mamba
```
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh
```
- Restart the terminal and create the environment
```
mamba env create -f conda_environment.yml
```
- Follow the remaining steps of the general instructions...
- If the GPU is newer than the GeForce RTX30-series, then the pycuda wrapper needs an adaption: Go to the file `../miniforge3/envs/gpuocean/lib/python3.7/site-packages/pycuda/compiler.py` into the class `SourceModule` and set the variable for the GPU architecture in the initialiser to `arch="sm_80"`. 
- Recommended: To reach the machine via SSH, do not forget to install openssh-server
```
sudo apt install openssh-server
```
