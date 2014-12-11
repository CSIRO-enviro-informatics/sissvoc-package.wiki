Welcome to the sissvoc-package instructional wiki!

While this process may be long the first time around it will surely speed up after your first deployment.

last edit - 11/12/2014

## Here we will learn how to deploy a vocabulary with SISSVoc
![alt text](http://i.imgur.com/llD3KFb.jpg "CSIRO")

<br />

### Pre-requisites
 * SISSVoc:  https://github.com/CSIRO-enviro-informatics/sissvoc-package
 * A SPARQL enpoint (example: [Docker-fuseki](https://github.com/CSIRO-enviro-informatics/docker-fuseki) )


## Steps for deployment with Linux
<br />
#### 1. Deploy/install SISSVOC
1. Follow instructions from this link if you haven't done already (no need to deploy sissvoc.war yet, we will do this later)
  *  https://github.com/CSIRO-enviro-informatics/sissvoc-package
<br />

#### 2. Set up a SPARQL endpoint (for this demo we will be using Docker-fuseki)
  1. Download and install pre-requisites for Docker-fuseki: [Docker-fuseki pre-requisites](Docker-fuseki https://github.com/CSIRO-enviro-informatics/docker-fuseki) 
   * To install Docker use this link: [Docker installation](https://docs.docker.com/installation/#installation)
   * To install Git use this link: [Git installation](http://git-scm.com/download/linux)
  2. Deploy/install Docker fuseki
   * Clone this repo.
     1. From your terminal use the command `git clone https://github.com/CSIRO-enviro-informatics/docker-fuseki.git `
       * Success will show this: ![alt text](http://i.imgur.com/HYSRJOM.png "Successful clone")

* **IMPORTANT** 
We must edit the config.ttl file so that running Docker-fuseki will reflect our dataset.  
     1. Navigate to the ` ~/ ..... /sissvoc-package-master/docker-fuseki/config$ dir `

     2. Open the config.ttl file with a text editor (In our case we will be using vim, other options include vi and nano). The command to open with vim is ` vim config.ttl `.

     3. The **following** lines need to be added

   * ![alt text](http://i.imgur.com/LwRPdue.png "Step 1")
   
   * To save time copy the service 1 information and paste it below.  Then make the following changes:

   * ![alt text](http://i.imgur.com/VCBIzLE.png "Step 2, 3 and 4")

* **CONTINUE**

   * Navigate in to the docker-fuseki dir with ` cd ~/ ..... /docker-fuseki/ `

   * In that docker-fuseki directory **Build** with the command: ` sudo ./build.sh `

   * & **Run** with the command: ` sudo ./run.sh ` (**The first time may return an error, if this is the case then run it again**)
       * Success will show: ![alt text](http://i.imgur.com/HmxDTPA.png "Successful run")
   * To check success use the command ` sudo docker ps ` and this should return:
       * ![alt text](http://i.imgur.com/axZN8vF.png "Successful")
<br />

#### 3. Find the SPARQL end point URL and add the .ttl file of your vocabulary to the docker-fuseki config dir
1. Copy your vocabulary.ttl file in to ` ~/ ..... /sissvoc-package-master/docker-fuseki/config$ dir ` with the name you specified in step 2 config.ttl file and path (as the example).

1. After running ` sudo docker ps ` you will be displayed with the following: ![alt text](http://i.imgur.com/8phHTda.png "copy the port number in")

2. Take note of the port number and then in your browser visit the URL ` http://localhost:**YOUR PORT NUMBER**/ ` for example http://localhost:49172/.

3. You will be displayed with this page: 
![alt text](http://i.imgur.com/VTt02Bc.png "Click the SPARQL query form")
   * Select the SPARQL query form

   * Then run a basic SPARQL query

   * ![alt text](http://i.imgur.com/HyfGzMh.png "Run a basic SPARQL query")

   * Take note of the URL of this new page.  The SPARQL endpoint URL will be the whole URL up until ` /sparql?query `.
<br />

#### 4. Create the (You Choose the Name)-config.properties file and place it in the correct directory.
1. Navigate to the configs dir in the sissvoc master package (` ~/......./sissvoc-package-master/configs `) using the `cd` command from the terminal.

2. Copy the ` default-config.properties ` 
  1.Use the command `cp default-config.properties ~/(**replace path**)/sissvoc-package-master/configs/(**name your file**)-config.properties`
     * You should now have a third ` .properties ` file which you named.

3. Edit the ` default-config.properties ` file using a text editor to reflect your SPARQL endpoint and vocabulary. In our example we will use vim (may need to install).
  
  1. Open the ` .properties ` file which you named.
     * To open with vim use the command ` vim **name of your file**-config.properties `

  2. Edit the required information (note: the SPARQL endpoint is the most important and you will have this from **Step 3**)
     * ![alt text](http://i.imgur.com/mPQnBok.png "The .properties file in vim")
     * For vim use :wq to write and quit in vi/vim
<br />

#### 5. Edit the `package-sissvoc-vanilla--no-build.sh` script to include your vocabulary
1. Access the package-sissvoc-vanilla--no-build.sh script using a text editor. As an example you can use vim ( from the terninal in the sissvoc-package-master directory use the command` vim package-sissvoc-vanilla--no-build.sh ` )

2. You will need to add and edit the two following lines:
     * ![alt text](http://i.imgur.com/BzawcXp.png "The package-sissvoc-vanilla--no-build.sh in vim")

     * We suggest you copy and paste from the lines above then just edit the lines to save time. **Please note that the paths and names must be correct**. In this example we used agift as an example.
<br />

#### 6. Run package-sissvoc-vanilla--no-build.sh

1. When in the sissvoc-package-master directory (see below, note path may not be the same for you), from the terminal use the command `bash package-sissvoc-vanilla--no-build.sh`
  * ![alt text](http://i.imgur.com/TBfUIwM.png "ls of the sissvoc-package-master dir")

2. A successful run should return the following last two lines: 
  * ![alt text](http://i.imgur.com/zWiRNob.png "A successful run of the no build script")

3. This will create a .war file called `sissvoc.war` in the sissvoc-package-master directory that includes your vocabulary information.
<br />

#### 7. Deploy sissvoc.war locally with jetty-runner
1. From the terminal enter `java -jar jar/jetty-runner.jar --path /sissvoc sissvoc.war`

  1. **Optional**: (The jetty-runner automatically sets the localhost location to 8080, this can be changed. [Read here for more info](http://www.eclipse.org/jetty/documentation/current/runner.html))
2. Visit the url http://localhost:8080/sissvoc/meta/api
  1. If done correctly you will notice 3 configurations (test and default are automatically set up)
    * ![alt text](http://i.imgur.com/TB1WGtX.png "SISSVoc config")

  2. Select `show` on your SPARQL end point and you will will be given drop down options
    * ![alt text](http://i.imgur.com/qaOGrmL.png "SISSVoc")

  3. A successful set up will display your vocabulary with SISSVoc.
    * ![alt text](http://i.imgur.com/YiYVIk4.png "Successful SISSVoc deployment of the AGIFT vocabulary")
<br />

#### 8. **DONE**
1. Congratulations!