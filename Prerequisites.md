To use the MISP DXL Python service the following prerequisites must be
satisfied:

* OpenDXL Python Client library installed
  * [https://github.com/opendxl/opendxl-client-python](https://github.com/opendxl/opendxl-client-python)

* The OpenDXL Python Client prerequisites must be satisfied
  * [https://opendxl.github.io/opendxl-client-python/pydoc/installation.html](https://opendxl.github.io/opendxl-client-python/pydoc/installation.html)

* Python 2.7.9 or higher in the Python 2.x series or Python 3.4.0 or higher
  in the Python 3.x series installed within a Windows or Linux environment.

* MISP server installed and configured.

  The following page provides several different options for installing MISP:
  * [http://www.misp-project.org/download](http://www.misp-project.org/download)

  One option for getting a MISP environment up and running fairly quickly is the
  "Docker container" approach provided at
  [https://github.com/opendxl-community/docker-misp](https://github.com/opendxl-community/docker-misp).
  Note that this docker-misp project is a fork of the
  [https://github.com/harvard-itsecurity/docker-misp](https://github.com/harvard-itsecurity/docker-misp)
  project.

  The opendxl-community fork aims to enable the ability to pull an all-in-one
  MISP container from [Docker Hub](https://hub.docker.com/r/opendxlcommunity/misp)
  and launch an image from it with little to no additional configuration. For a
  more robust setup, it would be better to refer to the upstream
  [https://github.com/harvard-itsecurity/docker-misp](https://github.com/harvard-itsecurity/docker-misp)
  project.
