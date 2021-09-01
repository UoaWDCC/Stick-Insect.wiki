# Screens

Below are the screens (pages) of our application.

### Landing Page

This is the first page that is shown to the user when the website is visited. When the user clicks "PLAY NOW", the screen will change to "Consent Page"

<img src="https://github.com/jekb2019/STINS-image-store/blob/main/landing_page.png" width="400px"/>

### Consent Page

This page asks user for permission (data collectio, etc.). When "I AGREE" is clicked, the user will be redirected to the "Instruction Page". If "NO, TAKE ME AWAY", the user will be alerted and will be redirected to the "Landing Page".

<img src="https://github.com/jekb2019/STINS-image-store/blob/main/consent_page.png" width="400px"/>

### Instruction Page

This page shows basic instructions of the game. In this page, the user can select whether they are first timem playing the game or not. Both button will take them to the "Game Page".

<img src="https://github.com/jekb2019/STINS-image-store/blob/main/instruction_page.png" width="400px"/>

### Game Page

In this page, the user will complete ONE game. One game consists of twenty rounds. In each round, the user will be given 15 seconds to find a hidden stick insect. In completion, the user will be redirected to the "Results Page".

<img src="https://github.com/jekb2019/STINS-image-store/blob/main/game_page.png" width="400px"/>

### Results Page

In this page, the user can see how he/she performed in the game. It will show the number of stick insects found and average time taken. The user can supply email address if he/she would like to be notified of the outcome of the research.

<img src="https://github.com/jekb2019/STINS-image-store/blob/main/results_page.png" width="400px"/>

# User Flow Diagram

Below describes the user flow of our application.

<img src="https://github.com/jekb2019/STINS-image-store/blob/main/flow.png" width="900px"/>

# Game & Rounds

### Game

- During one complete cycle (Welcome Page - Results Page) in the user-flow-diagram, the user will play ONE game.

- One game consists of TWENTY rounds.

### Round

- In a round, the user will be given 15 seconds to spot the stick insect hidden in the background.

- In each round, stick insect will be located randomly in a background.

# Frontend - Server Communication

For detailed request/response structure, see [REST API Document](https://github.com/UoaWDCC/Stick-Insect/wiki/REST-API-Document) 

### Game Data

At the end of a single game, frontend (React App) will send the game result to the server via http request using REST API format.

| Method | Endpoint |
| ------ | -------- |
| POST | /game|

### Email

If the user decides to supply email address, the frontend will also need to send the email to the server.

| Method | Endpoint |
| ------ | -------- |
| POST | /email|
