# Setup

To setup an instance of the service yourself you will need to clone the repository locally:

```sh
git clone https://github.com/tkottke90/StreamHelper.git
```

Next, add a _docker compose env_ file and populate it with your configuration

```sh
echo "# Stream Helper Configuration" > .docker-compose-env
```

> See the [Configuration](#configuration) Section below for how to configure your environment.

You can then use docker compose to build and deploy the service

```sh
docker compose up -d --build
```

This will build copies of your image locally and deploy them.

> CICD Pipelines
> There is a Github Action file in this repository as well if you wanted to automate the deployment.  Simply fork this repository and add an environment variables/secrets to your forked repository to do an SSH Deployment (basically logs in and runs the above docker command automatically).

## Configuration

To configure your service you will need to include the following in your environment file:

```sh
# Server Setup
HOST=
BASE_STREAM_URL=

# Database Setup
DATABASE_URL="file:../data/dev.db"
DATABASE_SCHEMA="sqlite"

# OAuth2 Integration
OAUTH_AUTHORIZATION_URL=
OAUTH_TOKEN_URL=
OAUTH_CLIENT_ID=
OAUTH_CLIENT_SECRET=
OAUTH_LOGOUT_URL=
OAUTH_USER_URL=
OAUTH_CALLBACK_URL=
```

These configurations are primarily broken up into 3 types of variables: Core Variables, Database Variables, OAuth2 Variables.

### Core Variables

The core variables manage how the application functions.  These will be related to your own hosting setup

| Variable        | Description                | Required  | Default       |
|---------------|------------------------------|----------|-------------|
| HOST         | The interface that the application should bind to within the container.  This is originally set to `0.0.0.0` so that it binds to every interface.  If you are using a host networking pattern however you may want to bind to a specific interface instead. | No | '0.0.0.0'     |
| PORT         | The HTTP Port the application should bind to within the container.  Similar to HOST, if you are using the _host_ networking on your docker instance, you may need to update this otherwise it will be based on the container. | No | 5000 |
| BASE\_STREAM\_URL | The base RTMP url for your service.  This will be the Hostname or IP + port for RTMP Application (Note port 1935 is the default RTMP port per the protocol spec).  Example: `rtmp://example.com:1935`.  This is displayed to the users so they can configure their Streaming Applications to target the service when streaming. | Yes | |

### Database Configuration

The application does require an SQL database to operate.  The Database configurations describe what type of database and how to connect to it.  

| Variable        | Description                | Required  | Default       |
|---------------|------------------------------|----------|-------------|
| DATABASE\_URL   | The connection string for the database used by the application.              | Yes      | ''            |
| DATABASE\_SCHEMA | The "flavor" of your database.  This can be: `sqlite`, `postgresql`, or `mysql` and needs to match the database your connection string is connecting too. | Yes      | |

### OAuth2 Configuration

This application does not itself manage users. You will need to source your own authentication provider and integrate it with the application.  The application is setup to integrate with OAuth2 services by populating the following variables:

| Variable        | Description                | Required  | Default       |
|---------------|------------------------------|----------|-------------|
| OAUTH\_AUTHORIZATION\_URL  | URL for obtaining an authorization code from the OAuth provider.             | Yes      | ''            |
| OAUTH\_TOKEN\_URL    | URL for exchanging an authorization code for an access token.              | Yes      | ''            |
| OATH\_CLIENT\_ID   | The client ID assigned to your application by the OAuth provider.            | Yes      | ''            |
| OAUTH\_CLIENT\_SECRET  | The secret key assigned to your application by the OAuth provider.           | Yes      | ''            |
| OAUTH\_LOGOUT\_URL    | URL for logging out of the user session on the OAuth provider.               | No      | ''            |
| OAUTH\_USER\_URL     | URL for fetching user information from the OAuth provider.                   | No      | ''            |
| OAUTH\_CALLBACK\_URL  | The URL where the OAuth provider will send a response after a user logs in. | Yes      | ''            |