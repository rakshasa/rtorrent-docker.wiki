Caching Packages Using Docker BuildKit And A Cache Image
========================================================

Introduction
------------

The goal of this project is to create a docker build process that
allows us to retain alpine's `apk` package cache across builds. This
should preferably be achieved with no increase in the build context
size or time to build.

Docker BuildKit's mount type `cache` is not sufficient for this
purpose as the cache is specific for the particular build step's image
hash.

Build Process
-------------

An empty package cache image named `rdo/cache/apk:global` is created
before we build the actual image.

```
RUN --mount=type=bind,from=rdo/cache/apk:global,source=/deploy,target=/var/cache/apk-stage \
pkg-add bash rsync tar
```

When calling `RUN` we mount the package cache image's `/deploy`
directory at `/var/cache/apk-stage`, then perform the following steps:

 * Create symlinks in `/var/cache/apk` to files in `/var/cache/apk-stage`.
 * Attempt to install packages with `--no-network` flag, skip
   remaining steps if successful.
 * Attempt to install packages with network, return error if it fails.
 * Move all non-symlink files to `/var/cache/apk-deploy`.

The image we built now contains new packages not found in the package
cache image, located at `/var/cache/apk-deploy`. The next step is to
rebuild the package cache image, adding the new cache files.

```
FROM "rdo/cache/apk:global"

RUN --mount=type=bind,from=rdo/ancestor:default,source=/var/cache/apk-deploy,target=/stage
```

The dockerfile to update the package cache bases the new image on the
current package cache image, using earlier builds of itself as the
base image.

New files to add to the cache from the actual image is mounted to
`/stage`, and any new cache files are copied to `/deploy`.

Missing BuildKit Features
-------------------------

Current version of BuildKit does not support using arguments from
`ARG` in the mount options on `RUN`, requiring separate dockerfiles if
there are multiple package install steps across several docker image
builds.

Using Mount Type Tmpfs For `/var/cache/apk`
-------------------------------------------

It is possible to avoid leaving symlinks in the image history by
mounting `/var/cache/apk` as a `tmpfs` mount point, as the symlinks
are created each time the package install script is run.

From Cold Cache To Hot
----------------------

This technique requires two runs of the build process to get an image
free of cached packages in its history, thus the docker build cache
does not work until the third build.