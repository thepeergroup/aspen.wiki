At the moment, installation doesn't let Aspen act as a system-wide command-line tool. This documentation will show commands like `aspen new` and `aspen build`. You may have to alter the specific command by using `bundle install` and/or pointing directly to the Aspen executable in `bin/aspen`.

I use `bundle exec bin/aspen {command}` from the Aspen root folder, and once I create a project and `cd` into the project folder, I use `bundle exec ../bin/aspen {command}` to point back up to the same executable while remaining in the project context.

### New project

To generate a new Aspen project:

```sh
aspen new {project_name}
```

This will set up a folder with the files you need to start building an Aspen project.

If you already have a Neo4j database you want to use, use the `--database-url` option to point to that database: 

```sh
aspen new {project_name} --database-url {URL to Neo4j database}
```

By default, `new` generates a Docker Compose file with a sandbox Neo4j database. To skip generating this file, use the `--no-docker` option.

```sh
aspen new {project_name} --no-docker
```

### Building a project

To build your Aspen project, from inside the project folder, run:

```sh
aspen build
```

If you're outputting to Cypher, Aspen uses batching by default to speed up the database query. To ensure that batching is turned off, use the --no-batch option:

```sh
aspen build --no-batch
```

The build process does the following steps every time:

- Checks to make sure the command is run from an Aspen project.
- Downloads all [attached resources](https://github.com/thepeergroup/aspen/wiki/Adding-Data) specified in `manifest.yml`.
- Runs the `bin/convert` script, whose purpose is to define how to convert all the non-Aspen data in the project into Aspen syntax.
- Collects all the narrative, discourse, and grammar files from the `src` folder into one main Aspen file in the `build` folder.
- Transpiles the main Aspen file into all of the formats specified in `manifest.yml`, and stores them in the project's `build` folder.


### Pushing data to Neo4j

**⚠️ WARNING: Pushing data to Neo4j using the Aspen CLI will DELETE ALL THE DATA in the database. Never use the Aspen CLI with a production database.**

To push the latest Cypher build to a Neo4j database, run:

```sh
aspen push
```

Files longer than a few dozen lines may take some time to run.