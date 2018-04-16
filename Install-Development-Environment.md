Nebula uses [docker-compose](https://docs.docker.com/compose/) to build a developer environment. Besides the Nebula Worker and Nebula App containers it also provides Postgres, RabbitMQ, OpenLDAP, and phpLDAPAdmin- complete with a prepopulated LDAP schema.

## Configuring

## Docker and Docker Compose

To run the development environment you will need both [docker](https://docs.docker.com/install/) and [docker-compose](https://docs.docker.com/compose/install/).

### Settings File

Before building the environment you will need to alter the settings file `docker/app/settings.yaml` and add your `AWS` region, subnets, and security group. 

If you don't know what those values are or have not yet set up an account with AWS then [this tutorial](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html) might be a good place to start.

### AWS Credentials

You will need to add your AWS Credentials to your machine before building the environment. The easiest way to do that is with the [aws cli configure](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html) command, which will add give you an interactive prompt to enter the your credentials and create the needed files.

## Controlling the Environment

### Launching

Now you need to run `docker-compose up --build` inside the project directory. From there the containers will build, the servers will launch, and the initial development data will get imported in. You will see the output logs from each container in the terminal you ran the command in.

### Stopping and Destroying

Stopping the existing containers is as simple as `ctrl-c`'ing the running command from above. 

To actually destroy the existing containers run `docker-compose down`. Since this is a development environment no care is spent on preserving data between runs, so any database or LDAP changes you made will be gone. Running instances, however, will still exist- make sure you clear out any test machines either with Nebula or using the AWS Console to avoid a surprise bill.

### Helpful Hints

* Individual containers can be restarted by running `docker-compose restart servicename` (ie, `docker-compose restart app`).
* `docker-compose exec -u root servicename /bin/bash` will launch a shell as root for that service.

## Accessing the Application

### Emulating Production

The web application portion of Nebula should be available through `127.0.0.1`.

### Development Server

Running Flask in debug mode makes development easier, as it provides much more detailed logs and will reload the application when files change.

```
docker-compose exec -u nebula app /bin/bash
./bin/devserv.sh
```

When run this `debug` server is available at `127.0.0.1:5000`.

### Users

There are two users in the LDAP directory-

* `admin` (password: `admin`)
* `user` (password: `user`)
