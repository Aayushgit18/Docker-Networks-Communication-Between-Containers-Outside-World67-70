# Docker-Networks-Communication-Between-Containers-Outside-World67-70

### 1. Why Networks Matter

Real-world apps rarely run inside a single container. They usually need to:

1. **Talk to external APIs** (e.g., `https://swapi.dev/`)
2. **Talk to host machine services** (e.g., MongoDB installed locally)
3. **Talk to other containers** (multi-container setup)

---

### 2. Case 1 – Container → World Wide Web 🌍

Your app inside a container might call an external API.

**Example:** Node.js app using Axios:

```js
// app.js
const axios = require("axios");

axios.get("https://swapi.dev/api/films")
     .then(res => console.log(res.data))
     .catch(err => console.log(err));
```

✅ Works out of the box – containers can send outbound HTTP requests automatically.

---

### 3. Case 2 – Container → Host Machine 🖥️

Your containerized app may need to access a service **running directly on your host system**.

**Example:** Node.js app connecting to MongoDB running locally:

```js
// app.js
const mongoose = require("mongoose");

mongoose.connect("mongodb://host.docker.internal:27017/mydb")
        .then(() => console.log("Connected to MongoDB"))
        .catch(err => console.log(err));
```

🔑 Use `host.docker.internal` for host communication

* Works on **Windows/Mac** by default.
* On **Linux**, you may need additional setup.

---

### 4. Case 3 – Container → Another Container 📦 📦

Most apps need **multiple containers** (app + database + cache + …).
Best practice: **one container = one responsibility**.

Example:

* Container 1 → Node.js app (`app.js`, routes, models, etc.)
* Container 2 → MongoDB database

Instead of putting both inside a single container, keep them separate.

**Why?**

* Easier to scale (e.g., run multiple MongoDB containers)
* Cleaner separation of concerns
* Follows Docker best practices

**Networking setup:**

* Create a **custom Docker network**:

  ```bash
  docker network create mynetwork
  ```
* Run both containers inside this network:

  ```bash
  docker run -d --name mongodb --network=mynetwork mongo
  docker run -d --name app --network=mynetwork mynodeapp
  ```
* Inside the app, connect to MongoDB using the **container name**:

  ```js
  mongoose.connect("mongodb://mongodb:27017/mydb")
  ```

  Here, `"mongodb"` is the container name, and Docker resolves it like a hostname.

---

### 5. Theory Recap (short & clear)

* **Container isolation** = containers don’t see each other or the host unless told.
* **Networking solves this**:

  * Default bridge → outbound requests (internet).
  * `host.docker.internal` → container to host.
  * Custom network → container to container (using names as hostnames).

---
