
## Images

### [Nebula App](https://hub.docker.com/r/tedivm/nebula_app/)

This image contains the Nebula Website App. It exposes the web application over port 80. It is recommended that another SSL terminated container (such as [fsouza/docker-ssl-proxy](https://hub.docker.com/r/fsouza/docker-ssl-proxy/) or [jwilder/nginx-proxy](https://hub.docker.com/r/jwilder/nginx-proxy/)) sit in front of this specific service to expose it.

### [Nebula Worker](https://hub.docker.com/r/tedivm/nebula_worker/)

This image contains the Nebula Worker, which processes jobs sent to the queue service by the web application. Without this service the web application itself would never get anything done.

In addition to the general worker, this container also runs the `beat` service. This is a scheduler for recurring jobs, such as running scheduled shutdowns. To prevent duplicate jobs from occurring, if more than one worker container is running only one should be running `beat` and the rest should have the environmental variable `DISABLE_BEAT` set.

## Configuration

When running containers based off of these images you have two options for storing the [[configuration details|Configuration]]- saving the configuration details in `/app/settings.yaml` or storing them in the AWS Secrets Manager. 

Storing the settings in a file can be accomplished by building a new image with the configuration present or by mounting a volume. 

Storing the settings in the AWS Secrets Manager simply requires you to define the environmental variable `AWS_SECRETS_SETTINGS` with the name of the secret.

## AWS Credentials

Both services require [[AWS Credentials|AWS Permissions]].

## Versions

Images are organized with a number of tags.

The containers tagged `latest` are run using the code directly out of the `master` branch. This is not recommended for production use as it can result in unintended updates and potentially broken environments.

Another option that still provides a lot of flexibility is the `v1` tag, which always contain images that are backwards compatibility with other `v1` tags. Automated updates can still occur, but with much less risk of problems.

For those who want the most control using a specific tag, such as `v1.0.3`, is a good bet.

