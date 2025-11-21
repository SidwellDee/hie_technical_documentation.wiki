# Install Docker Desktop  with WSL2 (Windows)
## Enable Required Features
###  1. Enable WSL 2
* Open PowerShell as Administrator and run the following command
> `wsl --install`
* Restart your machine.
* If WSL2 is already installed run the following command
> `wsl --set-default-version 2`

### 2. Enable Virtual Machine Platform
> `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`
* Restart your machine.

***

## Download Docker Desktop
Using your web browser go to the Docker Desktop Installer:[ https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
Download the .exe and run it.
Install Docker Desktop
During installation:
Check Use WSL 2 instead of Hyper-V (recommended)


Follow the prompts


Restart if asked


4️⃣ Start Docker Desktop
After installation:
Launch Docker Desktop


Wait for the Docker running status


Open PowerShell and run:


docker version

Implementation Guide Dev Environment

In your preferred location create a folder named eswatini_fhir_ig
Inside eswatini_fhir_ig, create two folders named “fhir_packages” and “ig”
Clone FHIR initializer project
Open CMD and run the following command
Pull the latest hl7fhir/ig-publisher-base image: [hl7fhir/ig-publisher-base - Docker Image | Docker Hub](https://hub.docker.com/r/hl7fhir/ig-publisher-base)
Run docker pull command:
docker pull hl7fhir/ig-publisher-base
Run the ig-publisher-base container using the following command
	Docker run –rm -it 
-v “.\fhir_packages:/home/publisher/.fhir”
-v “.\ig:/home/publisher/ig”
hl7fhir/ig-publisher-base:latest

Command Explanation
Docker run : starts a new container from docker image
–rm: automatically removes the container when it stops
-it: run the container in interactive mode (Allows you to interact with the container)
-v : create a volume that mounts a local folder to a folder inside the running container.
./fhir_packages : this is the local folder
/home/publisher/.fhir : this is the folder inside the container
hl7fhir/ig-publisher-base:latest : this is the docker image your are running. 

FHIR Implementation Guide Project
Create a new FHIR Implementation Guide
Run sushi –help to see all command options
Run sushi init to create a new implementation guide
Provide you IG with a name e.g MyFirstIG
Provide your IG with an id e.g my-first-ig
Provide your IG with a canonical URL
Set status (Default: draft)
Set IG version (Default: 0.1.0)
Set Release Label (Default: ci-build)
Set Publisher Name e.g Ministry of Health
Set Publisher Url e.g http://moh.sz.gov/
Confirm sushi project creation by pressing y
Once your sushi project has been created verify by running ls you should see your IG name.
Compile FHIR Implementation Guide

Cd into your IG e.g cd MyFirstIG
Run sushi . to build your IG.
Update publisher base by running _updatePublisher.sh
Key in “y” to confirm the creation of input-cache folder
Key in y to confirm the replacement of publisher jar
The container will commence downloading the publisher.jar file
Key in y to confirm scripts update

Publish FHIR Implementation Guide
Publish your IG by running _genonce.sh
Navigate to output/index.html to access your implementation guide
