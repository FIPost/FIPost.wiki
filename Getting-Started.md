# Requirements

To launch the system you need to have the following applications installed:

- Visual Studio (version 2019)
- Node
- Git
- Docker

# Cloning the repository

## Cloning the master repository

For IPost we have a convenient master repository that allows all the applications to be opened within one visual studio solution. The master repository uses sub-modules to reference the individual services of the system. Because it uses sub-modules it requires a slightly different workflow. Make sure to understand submodules in order to prevent loss of changes on your local branch ([link to documentation](https://git-scm.com/book/nl/v2/Git-Tools-Submodules)).

### Steps

1. Open a directory in a terminal or command prompt.
2. Use the following command to clone all repositories in that directory.

```sh
git clone --recursive https://github.com/FIPost/FIPost.git
```
3. Go to the root folder and use the following command to pull in the latest changes.

```sh
git submodule update --remote
```

## Cloning individual repositories

IPost can also be developed in a more traditional way, by pulling all the individual service repositories.

### Steps

1. Open a directory in a terminal or command prompt.
2. Use the following commands to clone all individual services.

```sh
mkdir fipost && cd fipost
git clone https://github.com/FIPost/locatieservice.git
git clone https://github.com/FIPost/pakketservice.git
git clone https://github.com/FIPost/ui.git
git clone https://github.com/FIPost/api-gateway.git
git clone https://github.com/FIPost/personeel-service.git
```

# Running locally in docker

## Launching the backend

### using the master repository

1. Run the backend-up.bat script

### using individual services

1. individually launch every service using docker-compose up

```sh
# from root folder

cd pakketservice
docker-compose up -d --build
cd ..

cd api-gateway
docker-compose up -d --build
cd ..

cd locatieservice
docker-compose up -d --build
cd ..

cd personeel-service
docker-compose up -d --build
cd ..

```

## Launching the frontend

The frontend can also be launched using docker, but it is faster to develop by launching it locally with npm

### using NPM

1. Open the folder `FIPost/UI'
2. Duplicate the env.example file and rename it to .env
3. Edit the content so the URLs point towards the right containers

```
VUE_APP_API_GATEWAY=http://localhost:8123
VUE_APP_URL=http://localhost:8080
```

4. Open a terminal and run the following commands

```sh
# install dependencies
npm install

# launch app
npm run serve
```

### Using docker

- Open the folder `FIPost/UI'
- Run the command `docker build -t ipost_ui .` to build an image
- Run the following command to launch a container:
```sh
docker run -d -p 8080:8080 --network fipost_ipost-network ipost_ui
```

