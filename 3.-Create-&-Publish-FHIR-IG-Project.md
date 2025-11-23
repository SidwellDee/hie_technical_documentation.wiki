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

# Publish FHIR Implementation Guide
* Publish your IG by running _genonce.sh
> `_genonce.sh`
* Navigate to output/index.html to access your implementation guide