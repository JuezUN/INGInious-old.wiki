# How to Deploy

In this section you will see **How to deploy INGInious on your localhost**.

## Install dependencies 
The app need the following dependencies: 
* [docker 1.13.0+](https://docs.docker.com/install/)
* [docker-compose 1.13.0+](https://docs.docker.com/compose/install/)
* [mongodb v3.2 or greater](https://docs.mongodb.com/manual/installation/)

## Download repository 
To deploy all the platform, you need to clone the [Deployment repository](https://github.com/JuezUN/Deployment). 

After that, you will open the _deployment_configuration.env_ file and make the initial and very easy configuration, we recommend to specify wisely the `JUDGE_HOME` variable in this file because this folder will have all the app's repositories and files. 

well, now the only thing that you need to do is run the _run.sh_ file and all the microservices will install and run in you localhost

All ready? Now you can see the INGinius app running in [127.0.0.1:8080](http://localhost:8080),If your change the `INGINIOUS_PORT` variable in the _deployment_configuration.env_ file, the app is running in 127.0.0.1:[INGINIOUS_PORT].


[Now you can go to how to configure](https://github.com/JuezUN/INGInious/wiki/How-to-configure)