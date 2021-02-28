<p align="center">
  <a href="https://docs.microsoft.com/pt-br/windows/wsl/install-win10">
    <img src="https://miro.medium.com/max/2448/1*2DRXWCAWQGioM8BzwTOR3A.png" width="400" alt="WSL2 + Docker" />
  </a>
</p>


<h2 align="center">
WSL2 & Docker
</h2>

<p align="center">
The Windows Subsystem for Linux lets developers run a GNU/Linux environment -- including most command-line tools, utilities, and applications -- directly on Windows, unmodified, without the overhead of a traditional virtual machine or dualboot setup.
</p>

<div align="center">
<img alt="Docker" src="https://img.shields.io/badge/docker%20-%230db7ed.svg?&style=for-the-badge&logo=docker&logoColor=white"/>
</div>

## Overview

WSL 2 is a new version of the Windows Subsystem for Linux architecture that powers the Windows Subsystem for Linux to run ELF64 Linux binaries on Windows. Its primary goals are to increase file system performance, as well as adding full system call compatibility.
- Windows Subsystem for Linux
- Complete execution of Linux kernel
- Greater performance 
- Docker and Kubernetes support
- Virtual Machine Platform as execution base

## Requirements
- Windows 10 Home or Pro
- Version >= 19.03
- 4 GB RAM
- Virtual Machine Platform enabled

## Getting started

#### 1. Enable the WSL on Windows 10
- Run the commands below in PowerShell (admin mode)
```sh
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

#### 2. Download and install Linux kernel WSL2
- Click [here](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi) to download

#### 3. Guarantee that WSL2 is installed
- Run this command in PowerShell (admin mode): `wsl --set-default-version 2`

#### 4. Install Ubuntu
- On Windows Store seek and install Linux 'Ubuntu' (no version)

##### Run Linux
> Inform the user for your Linux. Should be the same as Windows.

#### 5. Testing
- Enter the WSL2
- Go to the path `cd /home/user_name` [user folder]
    - I recommend you to put all projects in here
- Go to the path `cd /mnt/c` [c driver on your Windows]

#### 6. Install Windows Terminal
- On Windows Store seek and install 'Windows Terminal'

<i>Only with this, you already are able to use WSL2 with Windows Terminal</i>😉

#### 7. Update config data
- Open configuration json from Windows Terminal
- Put the json available [here](https://github.com/robertomorel/robertomorel/blob/master/src/windows-terminal-settings.json)

<i>Dont forget to change "startingDirectory" to your user name: `\\\\wsl$\\Ubuntu\\home\\user_name\\`</i>😅

#### 8. Useful commands
- Copy files and folders between OS 
```console
cp /home/user_name /mnt/c/Users/user_name/Documents
```

- Open a folder using interface (Windows explorer)
```console
explorer.exe .
```

- Check instances status from __PowerShell__
```powershell
wsl -l -v
```

- Stop instances from PowerShell
```powershell
wsl --shutdown [kill all]
wsl --shutdown Ubuntu [kill Ubuntu instance]
```

##### How to limit resources from your machine used by WSL2
- Create a file named `.wslconfig` in your user folder with the following content:
```console
[wsl2]
options=metadata,umask=22,fmask=11
memory=6GB
processors=6
swap=1GB
```
- Test with the command `cat .wslconfig` on Bash

#### 9. Useful extensions for VS Code
- Remote Development 

## Docker

#### 1. Instalation 
- Run the code `choco install docker-desktop`
    - Must have [chocolatey](https://chocolatey.org/install)

#### 2. Configuration
<img src="https://raw.githubusercontent.com/robertomorel/robertomorel/master/src/assets/docker-wsl2.jpeg" width="800" alt="WSL2 + Docker" />

- Open Docker Desktop on admin mode
- Go to config set
    - Navigate to __Resources__
    - Set info by the image above

<br />
<h4 align="center">
Congratz!!! At this point you should be good to go 🚀
</h4>

<hr>

## Tutorials

- [WSL 2](https://docs.microsoft.com/en-us/windows/wsl/about)
- [WSL2 Docker Quickstart](https://github.com/codeedu/wsl2-docker-quickstart) 

## About me

Well guys, lets talk 🤗

[Github](https://github.com/robertomorel)

[LinkedIn](https://www.linkedin.com/in/roberto-morel-6b9065193/)

