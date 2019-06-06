## Continuous integration environment
Travis is our current CI/CD system.

PlanetaryImager build page is here: [https://travis-ci.org/GuLinux/PlanetaryImager](https://travis-ci.org/GuLinux/PlanetaryImager).

## CI Settings file and docker images

The CI settings file [.travis.yml](https://github.com/GuLinux/PlanetaryImager/blob/master/.travis.yml) should *not* be edited manually.

There's a [python script](https://github.com/GuLinux/PlanetaryImager/blob/master/support/docker/docker.py) that manages both building the docker images for the build system and also generates `.travis.yml` using whatever images are available.  

## Development Workflow
Planetary Imager `master` branch is protected, which means development is done into feature branches, and commits into master are only done only via Pull Requests on github.

Reviews are *not* enforced, which means anyone can merge his/her own PR at any given time, with the only condition that builds on Travis must be passing.
## Commit message triggers

 - `#skip_ci`: skips triggering a build for this commit
 - `#trigger_ci`: force this commit to be built by Travis, even if it would otherwise be ignored. 