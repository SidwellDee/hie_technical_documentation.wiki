### A. Enable WSL 2
* Open PowerShell as Administrator and run the following command
> `wsl --install`
* Restart your machine.
* If WSL2 is already installed run the following command
> `wsl --set-default-version 2`

### B. Enable Virtual Machine Platform
> `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`
* Restart your machine.

### C. Download & Install Docker Desktop
* Using your web browser go to the Docker Desktop Installer:[ https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
* Download the .exe and run it.
* Install Docker Desktop
* During installation, check Use WSL 2 instead of Hyper-V (recommended)
* Follow the prompts
* Restart if asked
* After installation, start docker desktop
* Wait for the daemon to run
* Open CMD and run the following command, you should see the docker version number
> `docker --version`