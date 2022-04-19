## Requirements

To launch the system you need to have the following applications installed:

- Visual Studio (version 2019)
- Node (version 14 or 15)[^1]
- Git
- Docker

[^1]: Version 16 and higher is not yet supported, [fipost/issues/#28](https://github.com/FIPost/FIPost/issues/28)

## Steps

### Step 1: Clone the repository

- Open a directory in a terminal.
- Use the following command to clone all repositories in that directory
```sh
git clone --recursive https://github.com/FIPost/FIPost.git
```

### Step 2 (docker): Launch the backend

*(This step requires visual studio and docker to be installed)*

- Run the `backend-up.bat' in the FIPost folder to launch the local docker environment.

### Step 3 (local): Launch the frontend 

*(This step requires Node.js to be installed)*

- Open the folder `FIPost/UI`.
- Duplicate the `.env.example` file and rename it to `.env`.
- Update the values within the `.env` file to `localhost`:
```
VUE_APP_API_GATEWAY=http://localhost:8123
VUE_APP_URL=http://localhost:8080
```
- Open the folder `FIPost/UI` in a terminal.
- Run the command `npm install`, to install the dependencies.
- Run the command `npm run serve`, to launch the application

### Step 3 (docker): Launch the frontend

*(This step requires Node.js and docker to be installed)*

- Open the folder `FIPost/UI'
- Run the command `docker build -t ipost_ui .` to build an image
- Run the following command to launch a container:
```sh
docker run -d -p 8080:8080 --network fipost_ipost-network ipost_ui
```