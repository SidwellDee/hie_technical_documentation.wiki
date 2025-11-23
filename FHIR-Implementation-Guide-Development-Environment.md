# FHIR Implementation Guide Development Environment

* In your preferred location create a folder named eswatini_fhir_ig
* Inside eswatini_fhir_ig, create two folders named “fhir_packages” and “ig”
* Open CMD and run the following command to pull the latest hl7fhir/ig-publisher-base image.
> `docker pull hl7fhir/ig-publisher-base:latest`
* Run the ig-publisher-base container using the following command
> `docker run --rm -it -v “./fhir_packages:/home/publisher/.fhir” -v “.\ig:/home/publisher/ig” hl7fhir/ig-publisher-base:latest`
* Docker run command details
>> **Docker run :** _starts a new container from docker image_ <br />
>> **–rm :** _automatically removes the container when it stops_ <br />
>> **-it :** _run the container in interactive mode (Allows you to interact with the container)_ <br />
>> **-v :** _create a volume that mounts a local folder to a folder inside the running container_ <br />
>> **./fhir_packages :** _this is the local folder_ <br />
>> **/home/publisher/.fhir :** _this is the folder inside the container_ <br />
>> **hl7fhir/ig-publisher-base:latest :** _this is the docker image your are running_ <br />
