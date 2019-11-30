Cached Package Install In Docker Build
======================================

For anyone who likes to work outside the prospect of rebuilding docker
containers can quickly eat up your monthly data cap.

As such some magic was needed to avoid spending 200MB of data every
time rtorrent-docker rebuilds after minor changes to the docker files,
while still minimizing the size of the docker context being sent to
the docker build process.

First step was to add to rtorrent-docker the ability to build images
with a custom build context, e.g. apk packages for libtorrent uses
`./context/apk/libtorrent` with pre- and post-build hooks.

```bash
rdo docker context build --context-type "apk" --context-name "apk/libtorrent" "${build_args[@]}" "build/libtorrent-base"
```

The `apk` context type uses labels to identify the intermediate
container with the apk package cache, and with the magic of checksums
and custom hash checks decides if the context's `apk-cache` should be
updated.

With this the packages are only downloaded once, and docker image
cache is used after the second time building.

Since labels are used to mark the intermediate build stages with the
package cache, one can create images without the cache in its history
and reduce size by deleting the cache and copying the whole content of
the image to an empty image.

An example of this can be found in `docker/dockerfile.build.base`,
where the size of the image is reduced from 600MB to 450MB.
