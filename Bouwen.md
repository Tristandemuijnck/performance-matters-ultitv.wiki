# Setup
De bouwfase van dit project is begonnen met het opzetten van het project. Hier wordt gebruik gemaakt van de volgende commands:
* `npm init`
* `npm install express ejs nodemon dotenv`

Vervolgens hebben we de basis code in de server.js file gezet. Hieronder valt het importeren van benodigde functies uit packages, het instellen van de server en het opzetten van een index get.

```javascript
import express from "express";
import bodyParser from "body-parser"
```

```javascript
const server = express();

server.set("view engine", "ejs")
server.set("views", "./views")
server.set("port", process.env.PORT || 8000)

server.use(express.static("public"))
server.use(bodyParser.json())
server.use(bodyParser.urlencoded({extended: true}))

server.listen(server.get("port"), () => {
    console.log(`Application started on http://localhost:${server.get("port")}`)
})
```

```javascript
server.get("/", async (req, res) => {
    res.render("index")
})
```

Daarnaast hebben we de mappenstructuur opgezet met daarin:
* **Public** folder voor _assets_, _fonts_, _scripts_ & _styles_.
* **Views** folder voor alles wat te maken heeft met pages. Denk hierbij aan een _modules folder_, _partials folder_ en een _index.ejs_ file.
* **.gitignore** file om ervoor te zorgen dat de een aantal files en folders niet mee worden gestuurd met een commit, zoals de _node_modules_ folder.
