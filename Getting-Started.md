## Requirements

To launch the system you need to have the following applications installed:

- Docker
- Node (version 14 or 15)[^1]

[^1]: Version 16 and higher is not yet supported, [fipost/issues/#28](https://github.com/FIPost/FIPost/issues/28)

## Steps

### Step 1: Clone the repository

- Clone all of our repositories and place them in a directory called `FIPost`.
```sh
git clone --recursive https://github.com/FIPost/FIPost.git
```

### Step 2: Launch the backend

- Run the `backend-up.bat' in the FIPost folder to launch the local docker environment.

### Step 3: Launch the frontend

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


