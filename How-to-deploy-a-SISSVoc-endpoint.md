Welcome to the sissvoc-package wiki!
## Here we will learn how to add new endpoints.

### Pre-requisites
 * A SPARQL enpoint (example: [Docker-fuseki](https://github.com/CSIRO-enviro-informatics/docker-fuseki) )
 * 

## Steps for deployment with Linux
#### 1. Set up a SPARQL endpoint (For this demo we will be using Docker-fuseki)
  1. Download and install pre-requisites for Docker-fuseki: [Docker-fuseki pre-requisites](Docker-fuseki https://github.com/CSIRO-enviro-informatics/docker-fuseki) 
   * To install Docker use this link: [Docker installation](https://docs.docker.com/installation/#installation)
   * To install Git use this link: [Git installation](http://git-scm.com/download/linux)
  2. Deploy/install Docker fuseki
   * Clone this repo.
     1. From your terminal use the command `git clone https://github.com/CSIRO-enviro-informatics/docker-fuseki.git `
       * Success will show this: ![alt text](http://i.imgur.com/HYSRJOM.png "Successful clone")
   * Navigate in to the docker-fuseki dir with ` cd docker-fuseki/ `

   * In that docker-fuseki directory **Build** with the command: ` sudo ./build.sh `

   * & **Run** with the command: ` sudo ./run.sh ` (**The first time may return an error, if this is the case then run it again**)
       * Success will show: ![alt text](http://i.imgur.com/HmxDTPA.png "Successful run")
   * To double check success use the command ` sudo docker ps ` and this should return:
       * ![alt text](http://i.imgur.com/axZN8vF.png "Successful")

#### 2.

#### 3. Run package-sissvoc-vanilla--no-build.sh
1. When in the sissvoc-package-master directory (see below, note path may not be the same for you), from the terminal use the command `bash package-sissvoc-vanilla--no-build.sh`
  * ![alt text](http://i.imgur.com/TBfUIwM.png "ls of the sissvoc-package-master dir")

2. A successful run should return the following: 
  * ![alt text](http://i.imgur.com/TBfUIwM.png "A successful run of the no build script")

3. This will create a .war file called `sissvoc.war` in the sissvoc-package-master directory that includes your vocabulary information.

#### 4. Deploy sissvoc.war locally with jetty-runner
1. From the terminal enter `java -jar jar/jetty-runner.jar --path /sissvoc sissvoc.war`

  1. **Optional**: (The jetty-runner automatically sets the localhost location to 8080, this can be changed. [Read here for more info](http://www.eclipse.org/jetty/documentation/current/runner.html))
2. Visit the url http://localhost:8080/sissvoc/meta/api
  1. If done correctly you will notice 3 configurations (test and default are automatically set up)
    * ![alt text](http://i.imgur.com/TB1WGtX.png "SISSVoc config")

  2. Select `show` on your SPARQL end point and you will will be given drop down options
    * ![alt text](http://i.imgur.com/qaOGrmL.png "SISSVoc")

  3. A successful set up will display your vocabulary with SISSVoc.
    * ![alt text](http://i.imgur.com/YiYVIk4.png "Successful SISSVoc deployment of the AGIFT vocabulary")

#### 5. **DONE**
1. Congratulations!