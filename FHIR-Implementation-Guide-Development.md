# 1.  Install Docker Desktop with WSL2 (Windows)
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

# 2. Setup IG Development Environment

1. In your preferred location create a folder named eswatini_fhir_ig
2. Inside eswatini_fhir_ig, create two folders named “fhir_packages” and “ig”
3. Open CMD and run the following command to pull the latest hl7fhir/ig-publisher-base image.
> `docker pull hl7fhir/ig-publisher-base:latest`
4. Run the ig-publisher-base container using the following command
> `docker run --rm -it -v “./fhir_packages:/home/publisher/.fhir” -v “.\ig:/home/publisher/ig” hl7fhir/ig-publisher-base:latest`
5. Docker run command details
>> **Docker run :** _starts a new container from docker image_ <br />
>> **–rm :** _automatically removes the container when it stops_ <br />
>> **-it :** _run the container in interactive mode (Allows you to interact with the container)_ <br />
>> **-v :** _create a volume that mounts a local folder to a folder inside the running container_ <br />
>> **./fhir_packages :** _this is the local folder_ <br />
>> **/home/publisher/.fhir :** _this is the folder inside the container_ <br />
>> **hl7fhir/ig-publisher-base:latest :** _this is the docker image your are running_ <br />

# 3. Create FHIR IG Project
* Run `sushi --help` to see available command options
> `sushi --help`
* Run `sushi init` to create a new implementation guide
> `sushi init`
* Provide you IG with a name e.g MyFirstIG
* Provide your IG with an id e.g my-first-ig
* Provide your IG with a canonical URL
* Set status (Default: draft)
* Set IG version (Default: 0.1.0)
* Set Release Label (Default: ci-build)
* Set Publisher Name e.g Ministry of Health
* Set Publisher URL e.g http://example.gov/
* Confirm sushi project creation by pressing y
* Once your sushi project has been created verify by running ls you should see your IG name.
* Compile your FHIR Implementation Guide using the following command
> `sushi .`
* CD into your IG e.g cd MyFirstIG
> `cd MyFirstIG`
* Run `sushi .` command to build your implementation guide
> `sushi .`
* Update publisher base by running _updatePublisher.sh
> `_updatePublisher.sh`
* Key in y to confirm the creation of input-cache folder
* Key in y to confirm the replacement of publisher jar
* The container will commence downloading the publisher.jar file
* Key in y to confirm scripts update

# 4. Publish FHIR Implementation Guide
* Publish your IG by running _genonce.sh
> `_genonce.sh`
* Navigate to output/index.html to access your implementation guide
