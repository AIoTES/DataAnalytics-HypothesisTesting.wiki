# Hypothesis Testing Docker Deployment

This section describes the steps and commands you need to run for deployment of Hypothesis Testing API docker image from Gitlab registry. Follow the following steps to deploy the docker image at your machine.

1. Before running the docker command, you need to have two files listed below at the same directory location. Download the two files listed below by `right click` on each file and then click on `Save link as...`; <br /> <br />
[app.yml](https://gitlab.insight-centre.org/IoT-Unit/activage-hypothesis-testing/blob/master/src/main/docker/app.yml) <br /> [mongodb.yml](https://gitlab.insight-centre.org/IoT-Unit/activage-hypothesis-testing/blob/master/src/main/docker/mongodb.yml)

2. Run the following command from command prompt or terminal. This command should run from the directory location where both files are placed, else you need to specify the full path of `app.yml` file. <br /> <br />
`docker-compose -f app.yml up -d`

3. After running the above command, you can confirm whether the docker image is deployed successfully or not, by clicking on the below link or copy and paste it in your browser. <br /> <br />
[http://localhost:8080/](http://localhost:8080/#/docs)

To stop it and remove the container, run: <br /> <br />
`docker-compose -f app.yml down`