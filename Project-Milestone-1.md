# Welcome to the ampersand wiki

## Our Team:

```
1. Aditi Pednekar
2. Dhruti Patel
3. Nikhil Kamble
```

### Napkin Diagram: <br/>
![](https://github.com/airavata-courses/ampersand/blob/3e886149506ab13bc6ca42e88bbf66ba27f5ec80/NapkinDiagram.jpeg)

### Architecture Diagram: <br/>
![](https://github.com/airavata-courses/ampersand/blob/12b1ccbe5724c54b18349ebc2ced70b7b07f535b/ADS_Project1_Architecture.drawio.png)

## Our release branch " **release/project-milestone-1** " consists of 6 microservices. Click on the arrow for more information about each microservice

<details>
           <summary>account-service</summary>
           <p>Contains google-authentication for user</p>
           <p>Technologies Used - Passport JS, Axios, JWT Token, OpenID Conenct, OAuth 2.0</p>
</details>
<details>
           <summary>greetings-service</summary>
           <p>Fetches username from google-authentication service</p>
           <p>Technologies Used - Passport JS, Axios, JWT Token, OpenID Conenct, OAuth 2.0</p>
</details>
<details>
           <summary>data-ingestor</summary>
           <p>Fetches URL from AWS</p>
           <p>Technologies Used - Python, Fast API, Docker</p>
</details>
<details>
           <summary>data-plotting</summary>
           <p>Plots the image from file written</p>
           <p>Technologies Used - Python, Fast API, Docker</p>
</details>
<details>
           <summary>radar-station</summary>
           <p>Gets the equivalent radar station code for the queried city</p>
           <p>Technologies Used - Java, SpringBoot</p>

</details>
<details>
           <summary>api-gateway</summary>
           <p>Keeps record of all user history. This service is also the API Gateway of our application. It redirects all the requests from the frontend to all other microservices and connects with DB to store and retrieve user history.</p>
           <p>Technologies Used - Express JS, Axios, Mongo DB</p>
</details>

### Pre-requisites
- Docker Desktop (Download -> https://www.docker.com/products/docker-desktop)
- MongoDB (Download -> https://www.mongodb.com/try/download/community)

## Steps for deploying each service (please open new terminal for each step/service in our release-branch)

#### [Step 0] - Clone our repo and switch to our release branch (**release/project-milestone-1**)

<hr/>

#### [Step 1] - Deploy account-service

```
cd account-service
npm i
npm start
```

<hr/>

#### [Step 2] - Deploy greetings-service
```
cd greetings-service
npm i
npm start
```

<hr/>

#### [Step 3] - Deploy data-ingestor
```
cd data-ingestor
```

Keep your docker engine running in background <br/>

```
docker build -t data-ingestor-image .
docker run -d --name adscontainer1 -p 81:81 data-ingestor-image
```

**OR (to run without docker execute below 3 steps)** <br/>

```
cd data-ingestor
pip install -r requirements.txt
python -m uvicorn app.data_ingestor:app --reload --port 81
```

<hr/>

#### [Step 4] - Deploy data-plotting
```
cd data-plotting
```

Keep your docker engine running in background <br/>

```
docker build -t data-plotting-image .
docker run -d --name adscontainer -p 82:82 data-plotting-image
```    

> **OR (to run without docker execute below 3 steps)** <br/>

```
cd data-plotting
pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 82
```

<hr/>

#### [Step 5] - Deploy radar-station
```
    > Download Eclipse
    > Open exisiting project (open the radar-station project that you just cloned)
    > Right click on Application.java file and select Run as Java application (it is in src->java->main->nexraddata->Application.java)
    > Now the microservice should be up and running on port 8080
```

<hr/>

#### [Step 6] - Deploy api-gateway

Open terminal and run below command: <br/>
```
$ mongod
```

#### If above command gives error follow the steps given below exclusively for Windows - <br/>
```
    >> create directory "data" in C drive
    >> go inside "data" directory
    >> create directory "db"
```

Open terminal and run below command again: <br/>
```
$ mongod
```

#### Open another terminal and run below commands - <br/>
```
cd api-gateway
npm i
npm run devStart
```
 
<hr/>

#### [Step 7] - Deploy GUI

```
cd gui
npm i
npm start
```

<hr/>