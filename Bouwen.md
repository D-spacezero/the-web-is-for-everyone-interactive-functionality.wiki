### 

# START

In tegenstelling tot andere bedrijfs projecten binnen onze opleiding moesten wij van Ulti-tv "From scratch" beginnen.

Dit project is gebouw: NODE JS, EXPRESS, FS, EJS, JAVASCRIPT, HTML en natuurlijk CSS


***

# Over GET & POST 

Er komt veel data op de site en deze moet opgehaald en bewerkt kunnen worden.

Hieronder importeren we EXPRESS en FS in de index.js


```js
import express from "express";
import fs from "fs";
const url = "https://api.ultitv.fdnd.nl/api/v1/players";
```
***

Hieronder maken we het mogelijk de data die op de site aangepast word terug te sturen naar de .json met de speler informatie:

```js
// Post request data zichtbaar
app.use(express.urlencoded({ extended: false }));

// Update speler binnen de json
app.post("/players/:number", (request, response) => {
  //Haal data uit de body van request
  const { name, gender, nationality, team } = request.body;
  // Speler nummer uit url
  const plyNumber = request.params.number;
  // haalt json uit filemap
  var json = JSON.parse(fs.readFileSync("./public/data/players.json", "utf8"));
  // zoekt index van speler in array
  const index = json.players.findIndex(
    (player) => player.number === Number(plyNumber)
  );
  //console.log(json.players[0]);

  //Update speler met nieuwe data
  json.players[index] = {
    number: Number(plyNumber),
    name: name,
    gender: gender,
    nationality: nationality,
    team: team,
  };

  // Schrijft update terug naar file
  fs.writeFileSync("./public/data/players.json", JSON.stringify(json, null, 2));
  // Redirect home page
  response.redirect("/");
});
```

***



# HTML frame

De data die aangepast word op de site moet natuurlijk ergens vandaan komen. Ik haal mijn data uit een lokale .json file (dit in tegenstelling tot het gebruik een toegewezen API vanuit school of de opdrachtgever, hiermee was te veel gedoe en ik wou gewoon van start)

Hieronder een Snippet van de index.ejs:

```html
 <div class="out-team">

  <div class="team-data-o">
    <img class="flag-o" src="./media/brazil-flag.svg" alt="player info">
    <h1 class="team-name-o">Ignacio</h1>
    <a class="team-info-o" href=""><img src="./media/info-b.svg" alt="player info"></a>
  </div>

  <ul id="player-list" class="ply-data" >
    <ul id="player-number-list" class="ply-nr"></ul>
    <ul id="player-name-list" class="ply-name"></ul>
    <ul id="player-gender-list" class="ply-gen"></ul>
    <ul id="player-info-list" class="ply-info"></ul>
  </ul>

  <div id="overlay">
    <div id="overlay-content">
    </div>  
    <button id="close-button">✖️</button>
  </div>

</div>
```

Zoals je ziet heb ik een (nog) leeg frame neergezet waar de content uit de .json in geplaatst kan worden. 


***

# JSON data inladen en toevoegen aan de index.js via script.js

Bekijk binnen noties van de script.js hoe de informatie uit de .json getrokken word en toegevoegd aan de bestaande html hierboven

```js
// select the <ul> elements from the HTML document
const playerList = document.querySelector("#player-list");
const playerNumberList = document.querySelector("#player-number-list");
const playerNameList = document.querySelector("#player-name-list");
const playerGenderList = document.querySelector("#player-gender-list");
const playerInfoList = document.querySelector("#player-info-list");

// read the player data from the JSON file
fetch("./data/players.json")
  .then((response) => response.json())
  .then((data) => {
    // access the player array
    const players = data.players;

    const overlayContent = document.querySelector("#overlay-content");

    const form = document.createElement("form");
    form.method = "POST";
    form.style.display = "none";
    form.id = "updateForm";

    overlayContent.appendChild(form);

    const playerDiv = document.createElement("div");
    playerDiv.id = "playerDiv";
    overlayContent.appendChild(playerDiv);

    const editButton = document.createElement("button");

    editButton.innerText = "edit";

    editButton.addEventListener("click", () => {
      // wissel naar form
      if (form.style.display === "none") {
        form.style.display = "block";
        playerDiv.style.display = "none";
        overlayContent.style.top = "47.497%";
        editButton.style.display = "none";
      } else {
        form.style.display = "none";
        playerDiv.style.display = "block";
        overlayContent.style.top = "41.96%";
      }
    });

    overlayContent.appendChild(editButton);

    // loop through the players array and create a <li> element for each player
    for (let i = 0; i < players.length; i++) {
      // create a new <li> element for player name
      const playerNameListItem = document.createElement("li");
      //playerNameListItem.classList.add('ply-name');
      playerNameListItem.textContent = players[i].name;

      // create a new <li> element for player number
      const playerNumberListItem = document.createElement("li");
      playerNumberListItem.textContent = players[i].number;

      // create a new <li> element for player gender
      const playerGenderListItem = document.createElement("li");
      playerGenderListItem.textContent = players[i].gender;

      // create a new <button> element for the player information button
      const infoButton = document.createElement("button");

      // create a new <img> element for the SVG icon
      const icon = document.createElement("img");
      icon.setAttribute("src", "./media/info.svg");
      icon.setAttribute("alt", "Player information");

      // add the SVG icon to the button
      infoButton.appendChild(icon);
```

# Over GET & POST 

Oke, de data staat nu op de website weergeven. Heel mooi maar we kunnen er nog niet veel mee doen. We maken een "Edit" en "Save" button die het mogelijk maakt "Onclick" deze data aan te passen. Hoe dit gedaan is en de overige code uit script.js is hieronder te zien. (Opnieuw met notities om duidelijk te maken wat er gebeurt.)

```js
// add an event listener to the button to handle the click event
      infoButton.addEventListener("click", () => {
        // get the player data for the current index from the players array
        const currentPlayer = players[i];

        form.action = `/players/${currentPlayer.number}`;

        // display the player data in an overlay
        const overlay = document.querySelector("#overlay");
        const closeButton = document.querySelector("#close-button");

        overlay.style.display = "block";
        overlayContent.style.top = "41.96%";

        const playerTitle = document.createElement("h2");
        playerTitle.innerText = currentPlayer.name;

        const playerNumber = document.createElement("p");
        playerNumber.innerText = `Number: ${currentPlayer.number}`;

        const playerGender = document.createElement("p");
        playerGender.innerText = `Gender: ${currentPlayer.gender}`;

        const playerNationality = document.createElement("p");
        playerNationality.innerText = `Nationality: ${currentPlayer.nationality}`;

        const playerTeam = document.createElement("p");
        playerTeam.innerText = `Team: ${currentPlayer.team}`;

        playerDiv.appendChild(playerTitle);
        playerDiv.appendChild(playerNumber);
        playerDiv.appendChild(playerGender);
        playerDiv.appendChild(playerNationality);
        playerDiv.appendChild(playerTeam);

        // make an input for each field

        const formTitle = document.createElement("h2");
        formTitle.innerText = currentPlayer.name;

        form.appendChild(formTitle);

        const nameFormDiv = document.createElement("div");
        const nameLabel = document.createElement("label");
        nameLabel.htmlFor = "name";
        nameLabel.innerText = "Name: ";

        const nameInput = document.createElement("input");
        nameInput.name = "name";
        nameInput.value = currentPlayer.name;

        nameFormDiv.appendChild(nameLabel);
        nameFormDiv.appendChild(nameInput);

        const numberFormDiv = document.createElement("div");
        const numberLabel = document.createElement("label");
        numberLabel.htmlFor = "number";
        numberLabel.innerText = "Number: ";

        const numberInput = document.createElement("input");
        numberInput.name = "number";
        numberInput.value = currentPlayer.number;

        numberFormDiv.appendChild(numberLabel);
        numberFormDiv.appendChild(numberInput);

        const genderFormDiv = document.createElement("div");
        const genderLabel = document.createElement("label");
        genderLabel.htmlFor = "gender";
        genderLabel.innerText = "Gender: ";

        const genderInput = document.createElement("input");
        genderInput.name = "gender";
        genderInput.value = currentPlayer.gender;

        genderFormDiv.appendChild(genderLabel);
        genderFormDiv.appendChild(genderInput);

        const natFormDiv = document.createElement("div");
        const natLabel = document.createElement("label");
        natLabel.htmlFor = "nationality";
        natLabel.innerText = "Nationality: ";

        const natInput = document.createElement("input");
        natInput.name = "nationality";
        natInput.value = currentPlayer.nationality;

        natFormDiv.appendChild(natLabel);
        natFormDiv.appendChild(natInput);

        const teamFormDiv = document.createElement("div");
        const teamLabel = document.createElement("label");
        teamLabel.htmlFor = "team";
        teamLabel.innerText = "Team: ";

        const teamInput = document.createElement("input");
        teamInput.name = "team";
        teamInput.value = currentPlayer.team;

        teamFormDiv.appendChild(teamLabel);
        teamFormDiv.appendChild(teamInput);

        form.appendChild(nameFormDiv);
        form.appendChild(numberFormDiv);
        form.appendChild(genderFormDiv);
        form.appendChild(natFormDiv);
        form.appendChild(teamFormDiv);

        const saveButton = document.createElement("button");
        saveButton.type = "submit";
        saveButton.innerText = "save";

        form.appendChild(saveButton);

        // add an event listener to the close button to hide the overlay when clicked
        closeButton.addEventListener("click", () => {
          form.style.display = "none";
          playerDiv.style.display = "block";
          form.innerHTML = "";
          playerDiv.innerHTML = "";
          editButton.style.display = "block";
          overlay.style.display = "none";
        });
      });

      // add the <li> elements to the corresponding <ul> elements
      playerNameList.appendChild(playerNameListItem);
      playerNumberList.appendChild(playerNumberListItem);
      playerGenderList.appendChild(playerGenderListItem);

      // add the player information button to the <li> element for player name
      playerInfoList.appendChild(infoButton);
    }
  })
  .catch((error) => {
    console.error(error);
  });

```