# Option 1: docker (Author recommended) in WSL2(Ubuntu22.04)
## Step#0: Set up preliminaries
1. NVIDIA Drivers (in Windows)
2. WSL2
3. Docker (in WSL2)

## Step#1: CUDA Installation
### Install CUDA
https://developer.nvidia.com/cuda-toolkit-archive


### Install the new cuda-keyring package
```
wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
```
### Remove the outdated signing key
`sudo apt-key del 7fa2af80`
### Update the package index files
`sudo apt-get update`

https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#wsl  
https://forums.developer.nvidia.com/t/updating-the-cuda-linux-gpg-repository-key/212897/60?page=4

## Step#2: Source CUDA Installation Path
### Add Path to .bahsrc (System Environment)
```
export CUDA_HOME=/usr/local/cuda-12.3
export PATH=$PATH:$CUDA_HOME/bin
export LD_LIBRARY_PATH=/usr/local/cuda-12.3/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```  

`source ~/.bashrc`

### Add Path to .profile (System Environment)
`export PATH=/usr/local/cuda-12.3/bin${PATH:+:${PATH}}`  
`source ~/.profile`


## Step#3: FoundationPose 
GitHub: https://github.com/NVlabs/FoundationPose  
### Docker build Preparation
```
sudo apt-get install x11-xserver-utils
sudo apt-get update
```

### Build docker
1. Update docker image and torch version in `docker/dockerfile`:
```
FROM nvidia/cuda:12.1.0-devel-ubuntu20.04

...

RUN conda init bash &&\
    echo "conda activate my" >> ~/.bashrc &&\
    conda activate my &&\
    pip install torchvision==0.16.0+cu121 torchaudio==2.1.0 torch==2.1.0+cu121 --index-url https://download.pytorch.org/whl/cu121 &&\
...
```

2. Update the compiler flags in bundlesdf/mycuda/setup.py from c++14 to c++17:
```
nvcc_flags = ['-Xcompiler', '-O3', '-std=c++17', '-U__CUDA_NO_HALF_OPERATORS__', '-U__CUDA_NO_HALF_CONVERSIONS__', '-U__CUDA_NO_HALF2_OPERATORS__']
c_flags = ['-O3', '-std=c++17']
```  
https://github.com/NVlabs/FoundationPose/issues/27

3. Setup the remaining steps as the author recommended


### Data Prepare
Setup `weights` as the author recommended

## Common Installation Issues and Their Solution
Click each issue for its solutions:
<details>
<summary>docker: Error response from daemon</summary>
<br>

**Error message** `docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]].`  
**Solution**  
NVIDIA Container Toolkit installation  
**Steps**  
1. Configure the repository
```
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey |sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
&& curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list \
&& sudo apt-get update
```
2. Install the NVIDIA Container Toolkit packages  
`sudo apt-get install -y nvidia-container-toolkit`  
3. Configure the container runtime by using the nvidia-ctk command  
`sudo nvidia-ctk runtime configure --runtime=docker`  
4. Restart the Docker daemon  
`sudo service docker restart`  

https://stackoverflow.com/questions/75118992/docker-error-response-from-daemon-could-not-select-device-driver-with-capab

</details>