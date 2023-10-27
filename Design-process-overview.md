# Summary
Artificial Intelligence has shown popularity in media generation. However, there is increasing concern that AI-generated art impacts artists' creativity. For example, people use AI-generated art to win competitions which raises the concern of fairness and implies a substantial effect of limiting authentic artists’ contributions. Moreover, issues were discovered within the art community which entails the desire for social interactions during art viewing. Therefore, this application will aim to address both issues by providing an AI-free digital platform for art lovers to facilitate an authentic art community between artists. It also promotes in-person galleries so they can view authentic art in a physical space whilst fostering social interactions. This application consists of four main features, including AI detection, gallery discovery, authentic art showcasing, and live social interaction during exhibitions. 

# Process
In our pursuit of establishing an AI-free platform, we initiated an initial interview phase to uncover potential challenges and insights. The results of these interviews led us to identify the central concept: the ability to differentiate between AI-generated and authentic art, preserving the inherent value of the latter. As a result, our first proposal revolves around the development of an AI-generated art detection system integrated with an authentic art marketplace, designed to fulfil user needs. However, we must also consider how to uphold these values while integrating social and mobile concepts. The following components were initially envisioned:
 
* AI detection: A detection system that is capable of distinguishing AI-generated art and human authentic art. Artwork details will be provided, including the source artist, source name, and the estimated AI percentage.

<img width="720" alt="Screen Shot 2023-10-27 at 10 19 11 am" src="https://github.com/UQdeco3500/NewsBusters/assets/105095935/01c45ac2-d9cb-4341-b38c-9c024fc4b334">

* Feed: A feed page resembling popular platforms like Instagram, where users can publish art that has passed the AI detection test, allowing for discussions and comments.

<img width="720" alt="Screen Shot 2023-10-27 at 10 19 37 am" src="https://github.com/UQdeco3500/NewsBusters/assets/105095935/88cc6215-b4fa-4e8e-8de0-9f58b1bb4b06">

* Marketplace: An AI-free marketplace dedicated to preserving the value of authentic art. It displays nearby authentic artwork available for purchase (based on the user’s geolocation), with artists being able to showcase their pieces and connect with potential buyers.

<img width="720" alt="Screen Shot 2023-10-27 at 10 19 49 am" src="https://github.com/UQdeco3500/NewsBusters/assets/105095935/045d75f4-65e5-4c41-8f9b-e5052a1c4752">

Following the design of three low-fidelity prototypes, we conducted the first round of user testing. During subsequent stand-up discussions, our tutor raised a concern that some artists may be reluctant to disclose their precise location, potentially making the marketplace feature less desirable.
 
Taking this valuable feedback into account, our focus has been switched to discovering the desired feature that could preserve the value of authentic art whilst facilitating an authentic art community. Our solution involves showcasing public galleries and exhibitions instead of specific private artwork locations. This adjustment ensures privacy while continuing to meet our objectives.
 
Considering the social mobile concept in our class, we realised providing discussion or chatting functions does not quite fit into the criteria. Consequently, we started our second user interview to investigate if people would want social interactions during any art events they attend.
 
According to the results, people mentioned social interaction was desired during exhibitions, however still desired the quiet viewing experience. Their common interest was in sharing their favourite artwork during the exhibition, leading to the creation of our fourth feature: the live artwork engagement page.
 
This feature uses geolocation to offer users a link to join a live event when they are detected to be at the exhibition. Within this link, individuals can view and share their preferred artworks in real-time by capturing photos of their chosen pieces. To visually signify the popularity of artworks in real-time, the size of each artwork will expand based on the number of likes it receives. The final proof of concept consists of the following:
 
### AI detection: 
A detection system is able to distinguish between AI-generated art and human authentic art. Artwork details will be provided, including the source artist, source name, and the estimated AI percentage. Users can choose to upload the tested artwork to the public feed page (which is the home page). 
* [AI detection page] (https://github.com/UQdeco3500/NewsBusters/wiki/6.-AI-Detection-Page)
<img width="881" alt="Screen Shot 2023-10-27 at 10 21 42 am" src="https://github.com/UQdeco3500/NewsBusters/assets/105095935/8b0969d0-c317-45f0-b4a5-5a9f5f122120">

### Home: 
A home page will display artworks that have passed the AI detection test and will show ‘people’s choice’ artworks that are determined by voting in the live exhibition. The entry point of the live feature is on this page when users arrive at the exhibition.

* [Home page] (https://github.com/UQdeco3500/NewsBusters/wiki/4.-Feed-Page`)
<img width="858" alt="Screen Shot 2023-10-27 at 10 22 02 am" src="https://github.com/UQdeco3500/NewsBusters/assets/105095935/801c7ab8-4811-4168-a2a9-2793c212a050">

### Live exhibition: 
People can take photos of their favourite art during the exhibition and post them in real-time. The artwork size will expand depending on how many people have liked it. 

* [Live exhibition page] (https://github.com/UQdeco3500/NewsBusters/wiki/8.-Live-artwork-engagement-page)
<img width="877" alt="Screen Shot 2023-10-27 at 10 22 53 am" src="https://github.com/UQdeco3500/NewsBusters/assets/105095935/464a13ed-09a5-4742-af28-53dec798f5da">

### Gallery discovery page: 
A map page that shows the public gallery based on the user's geolocation. The live feature will be activated when people click on the ‘going’ button on this page.

* [Gallery discovery page] (https://github.com/UQdeco3500/NewsBusters/wiki/5.-Gallery-prototype)
<img width="757" alt="Screen Shot 2023-10-27 at 10 22 27 am" src="https://github.com/UQdeco3500/NewsBusters/assets/105095935/b410cbc1-054d-4d99-bd6a-d498a0f065d8">

# Contribution
<img width="713" alt="Screen Shot 2023-10-26 at 2 53 02 pm" src="https://github.com/UQdeco3500/NewsBusters/assets/105095935/a06ddb06-ed45-4d0f-ad5d-807d506b69ce">

# Readme File
This is the tutorial to instruct the users how to develop our project on their own device.

## Getting Started
 
### Install Docker

    sudo apt-get update
    sudo apt-get install docker.io -y
    sudo groupadd docker
    sudo usermod -aG docker $USER
    newgrp docker 

### Install Node.js and npm
[Reference](https://kinsta.com/blog/how-to-install-node-js/#how-to-install-nodejs-on-linux)

    sudo apt install curl
    curl -fsSL https://deb.nodesource.com/setup_14.x | sudo -E bash -
    sudo apt-get install -y nodejs
    Node --version
    npm --version

### Install unzip

    sudo apt install unzip
    
### Clone our project

    git clone https://github.com/UQdeco3500/NewsBusters.git
    unzip NewsBusters
    cd NewsBusters

### Set up the environment through Docker
Build the SQL database through docker-compose.yml by docker

    docker-compose -d docker-compose.yml up -d

### Update library

    npm i mysql2@2.3.3
    sudo npm i -g forever

### Set up and check server

    node backend/server.js

## Access to our application through localhost

[localhost](http://localhost:8080/home.html)
