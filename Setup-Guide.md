## Setup

DRES consists of two components: the backend and the frontend, each in subdirectories of this repository.
The backend is written in Kotlin and requires a JVM. The frontend is written in Angular.
The entire build process is Gradle based.

### Building DRES

```bash
./gradlew distZip
```

or alternatively:

```bash
./gradlew distTar
```

### Updating DRES

Pull the latest changes from the repository, then run:

```bash
./gradlew clean distZip
```

## Configuration

Both the backend and the frontend have several properties which can be configured using a JSON configuration file.

### Backend Configuration

The backend looks for a file named `config.json` at the location from where it is started. If this file is not found, default values are used for all configurable settings. To use a different configuration file, pass its path as the first parameter when starting the backend. The configuration file is structured as follows. All values are optional and override the defaults listed below if set.

```json
{
  "httpPort":         8080,
  "httpsPort":        8443,
  "enableSsl":        true,
  "keystorePath":     "keystore.jks",
  "keystorePassword": "password",
  "externalPath":     "./external",
  "dataPath":         "./data",
  "cachePath":        "./cache"
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `httpPort` | `8080` | Port used for HTTP |
| `httpsPort` | `8443` | Port used for HTTPS, if enabled |
| `enableSsl` | `false` | If `true`, HTTP connections will be upgraded to HTTPS |
| `keystorePath` | — | Path to the Java KeyStore file for the SSL certificate |
| `keystorePassword` | — | Password for the KeyStore file |
| `externalPath` | `./external` | Path for external media items |
| `dataPath` | `./data` | Path where the local database is stored |
| `cachePath` | `./cache` | Path where pre-rendered media items are cached |

See [Advanced Setup Options](./Advanced-Setup-Options) for instructions on generating a KeyStore for HTTPS.

## First Steps

The following steps walk through the initial setup of a DRES instance. The DRES CLI `help` command lists all available commands; use `-h` on any command for more detail.

### Create User

Using the CLI, create your first administrator user:

```
DRES> user create -u admin -p password -r ADMIN
```

> **Do not use this password in production.**

Additional users are required to run an evaluation:
- `-r PARTICIPANT` — a user that belongs to a competing team and submits results
- `-r JUDGE` — a user that can manually judge submissions
- `-r VIEWER` — a read-only user that can observe a run without interacting

See [User Management](./User-Management) for more detail.

### Create Media Collection

Create a media collection using the CLI:

```
DRES> collection create -n first -d "A description of the collection" -p path/to/media
```

Then scan the folder to import media items:

```
DRES> collection scan -c first -vt mp4 -it jpg
```

Use `-vt` for video file extensions and `-it` for image file extensions. Both can be specified together for mixed collections.

See [Media Collection Management](./Collection-Management) for the full process including importing video segment information.

### Create a Competition Template

Competition templates are created and managed from the DRES web UI. Log in with your administrator account and navigate to the **Evaluation Templates** section.

From there you can add task groups, task types, and individual tasks. See [Competition Management](./Competition-Management) for details.

### Create a Competition Run

A competition template serves as the template for one or more competition runs. Once a run is created, changes to the template are not reflected in the run.

Competition runs are created from the **Evaluation Runs** view using the "+" button. Both _SYNCHRONOUS_ and _ASYNCHRONOUS_ run types are supported.

### Running the Competition

As the competition operator, start the run, select a task, and start the task. Query hints are displayed to all viewers as configured once they are loaded (this may take a brief moment depending on the media type).

Viewers and participants see the message _"Waiting for host to start task"_. If this persists, the operator can open the admin view and manually mark participants as ready.

See [Run Management](./Run-Management) for more detail on operating a run.
