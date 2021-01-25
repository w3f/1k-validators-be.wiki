# Internals

This page documents the components of the Thousand Validators backend and aims to provide something of a map
for how it all works under the surface.

The main entry point of the backend is the `src/index.ts` file which handles the initialization of the various components.
In overview these components are:

- Loads the configuration.
- Establishes a connection to the chain via the `ApiHandler`.
- Establishes a connection to the Mongo database.
- Clears the stale data from previous runs.
- Establishes a connection to the private Telemetry.
- Starts a cronjob for the node version `Monitor`.
- Starts a cronjob to routinely clear the `offlineAccumulated` (the accumulated  time that a node was offline).
- Creates the `Scorekeeper` which is the main process for starting and ending nomination rounds.
- Initializes the candidate data from the configuration.
- Starts the `Scorekeeper`.
- Starts the server.