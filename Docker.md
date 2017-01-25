# Basics
* Pre-virtualiation
* Hardware virtualization (VMs)
* **Container virtualization** (Docker!)

## Docker-compose
* .yml
* extends (common yml files)

# Cheatsheet

# Deploying

IMG: APP -> Github -> CircleCI -> DockerHub -> DigitalOcean

## App

## Github

## CircleCI
Wikipedia defines Continuous Integration as

    … the practice, in software engineering, of merging all developer working copies with a shared mainline several times a day.

If you have an open source project, whenever it’s a tiny NPM module or a large application, if it’s publicly hosted on GitHub or BitBucket and has automated tests, you can take advantage of CI right away. You will immediately see some benefits:

 Each time you push new changes, CI will pull your latests code, build, configure and run your tests in a clean environment. This means that if you forgot to commit a required library for example and the tests pass locally, they will fail on CI letting you know about the omission.
At a minimum you could show your users on the README page that you have a passing build. At best, if you have hooked up a Code Coverage tool you could show how much of the code is exercised by the automated test. 

[More][1]

https://circleci.com/docs/docker/
http://bencane.com/2016/01/11/using-travis-ci-to-test-docker-builds/

## DockerHub

## DO
https://docs.docker.com/machine/get-started-cloud/
https://docs.docker.com/machine/drivers/digital-ocean/
docker-machine create --driver digitalocean --digitalocean-access-token <xxxxx> docker-app-machine

https://www.digitalocean.com/community/tutorials/how-to-configure-a-continuous-integration-testing-environment-with-docker-and-docker-compose-on-ubuntu-14-04

# References
* https://www.udemy.com/docker-tutorial-for-devops-run-docker-containers/
* https://www.digitalocean.com/community/tutorials/how-to-configure-a-continuous-integration-testing-environment-with-docker-and-docker-compose-on-ubuntu-14-04
[1]: https://strongloop.com/strongblog/node-js-travis-circle-codeship-compare/