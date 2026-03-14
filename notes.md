## Docker Handy Notes

### 1. Cleaning Up Individual Resources

**Remove a container**

```bash
docker rm <container_id>
```

Use when a container is stopped and you no longer need it.

**Remove an image**

```bash
docker rmi <image_id>
```

Use when you want to delete an image to free up space or remove old versions.

**Remove a volume**

```bash
docker volume rm <volume_name>
```

Use when you no longer need the data stored in a named or anonymous volume.

**Remove a network**

```bash
docker network rm <network_name>
```

Use when a custom network is no longer used by any containers.

---

### 2. Pruning (Bulk Cleanup)

**What is pruning?**

Pruning in Docker means removing **unused or dangling resources** to free up disk space.  
Unlike `rm` commands (which remove specific resources by ID/name), prune commands **automatically clean up all unused resources of a given type**.

**Common prune commands**

- `docker container prune` – removes all **stopped** containers
- `docker image prune` – removes **unused/dangling** images
- `docker volume prune` – removes **unused** volumes
- `docker network prune` – removes **unused** networks
- `docker system prune` – removes all unused containers, networks, images, and optionally volumes

Use prune when you want a quick cleanup of stuff Docker is no longer using.

---

### 3. React App in Docker (Vite)

**Build the image**

```bash
docker build -t react-docker .
```

- `-t react-docker` – tags the image with the name `react-docker`
- `.` – uses the current directory as the build context (looks for your `Dockerfile` here)

**Start a shell in the container (debugging)**

```bash
docker run -it react-docker sh
```

- `-it` – interactive terminal (good for debugging inside the container)
- `sh` – starts a shell session inside the container

**Run the React app with a simple port mapping**

```bash
docker run -it -p 5173:5173 react-docker
```

- `-p 5173:5173` – maps container port 5173 (Vite default) to your host port 5173
- Open `http://localhost:5173` in your browser

> **Important (Vite):**  
> In `package.json`, change the dev script to:
>
> ```json
> "dev": "vite --host"
> ```
>
> This makes Vite listen on all interfaces (`0.0.0.0`), so it’s reachable from outside the container.

---

### 4. Best Dev Setup: Live Reload via Volumes

To develop in Docker but still get fast local-style DX with hot reload:

```bash
docker run -p 5173:5173 -v "$(pwd):/app" -v /app/node_modules react-docker
```

**What this command does**

- **`docker run`** – creates and runs a new container
- **`-p 5173:5173`** – exposes the Vite dev server at `http://localhost:5173`
- **`-v "$(pwd):/app"`** – mounts your current folder into `/app` in the container
  - File changes on your host are instantly visible inside the container
  - Enables live reload / HMR without rebuilding the image
- **`-v /app/node_modules`** – creates a separate volume for `node_modules` inside the container
  - Avoids overwriting dependencies with your host folder
  - Keeps container dependencies clean and isolated
- **`react-docker`** – the image to run

**Why this pattern is great for development**

1. **Live development** – edit files locally, see changes immediately in the browser
2. **No rebuild loop** – you don’t need `docker build` after every small change
3. **HMR works** – Vite’s hot module replacement stays fast and responsive
4. **Clean dependencies** – `node_modules` are managed inside the container, not on your host
5. **Realistic environment** – you develop in the same Docker image you can later use in CI or prod

docker login
╰─ docker tag react-docker aniket00736/react-docker
╰─ docker push aniket00736/react-docker

# docker compose

cd vite-project

╰─ docker init

Welcome to the Docker Init CLI!

This utility will walk you through creating the following files with sensible defaults for your project:

- .dockerignore
- Dockerfile
- compose.yaml
- README.Docker.md

Let's get started!

? What application platform does your project use? Node
? What version of Node do you want to use? 25.8.0
? Which package manager do you want to use? npm
? Do you want to run "npm run build" before starting your server? No
? What command do you want to use to start the app? npm run dev
? What port does your server listen on? 5173

✔ Created → .dockerignore
✔ Created → Dockerfile
✔ Created → compose.yaml
✔ Created → README.Docker.md

→ Your Docker files are ready!
Review your Docker files and tailor them to your application.
Consult README.Docker.md for information about using the generated files.

What's next?
Start your application by running → docker compose up --build
Your application will be available at http://localhost:5173

sudo docker compose up
--add --host in package.json
