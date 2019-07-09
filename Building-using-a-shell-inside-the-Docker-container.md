Note: This is sometimes useful for debugging; however, you should be using `jet build` or `jet run`, instead of these bash snippets in most cases.

```shell
# Make sure the Docker image is up to date
jet image --pull

# Start a Docker container and attach to an interactive shell in it
docker run -it -v ~/repos/hover-jet:/jet hoverjet/jet
```

Now, inside the Docker container

```shell
# Make sure you're in the Docker container!!!!!!!
cd hover-jet

# Build the project manually
mkdir -p bin
cd bin
cmake ..
make -j "$(expr $(nproc) - 1)"  # This will build with one less than the total number of cores
```