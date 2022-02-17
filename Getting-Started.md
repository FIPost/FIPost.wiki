Clone all of our repositories and place them in a directory called `fipost`.

```sh
git clone --recursive https://github.com/FIPost/FIPost.git
```

Create the `docker network`.
```sh
docker network create ipost-network
```

Run the Shell script. You can find the source code of our script [here](https://github.com/FIPost/docs/blob/master/scripts/up-build-all.sh).
```sh
sh docs/scripts/up-build-all.sh
```