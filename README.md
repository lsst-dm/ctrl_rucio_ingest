# ctrl_rucio_ingest
Rucio to Butler Ingest

HermesK build
-------------

The repository ctrl_rucio_ingest contains the files necessary to rebuild the HermesK container. 

The update is fairly simple.

1) Update the docker/rucio-daemons-hermesk/Dockerfile with the current release version

2) Look at that Rucio release's `rucio/lib/rucio/common/constants.py` file and integrate the changes into the `ctrl_rucio_ingest/lib/rucio/common/constants.py` file.

3) Look at the changes in `rucio/lib/rucio/daemons/hermes/hermes.py` file and integrate any changes into `ctrl_rucio_ingest/lib/rucio/daemons/hermes/kafka/hermesk.py`.  The files under `ctrl_rucio_ingest/lib/rucio/daemons/hermes/kafka` should not need to be modified.  Do not just copy the file from the Rucio release onto that file, because hermesk.py contains the support for Kafka.

Build using the docker compose file under `ctrl_rucio_ingest/docker`

Once this builds locally, push the changes to GitHub and tag the release of ctrl_rucio_ingest.  The convention to use is tag this as the same version as the Rucio version you're updating to.   Tagging will build the release on GitHub through GitHub actions, which you can see here: 

 https://github.com/lsst-dm/ctrl_rucio_ingest/actions

When that builds successfully on GitHub, you should be able to download the container from there.

So, for example, if you look at "Update to version 41.5.1 of Rucio" in the actions tab of ctrl_rucio_ingest under "Push image", you'll see that version 41.5.1 was build, pushed, and can be downloaded from `ghcr.io/lsst-dm/rucio-daemons-hermesk:41.5.1` 
