# Getting Started (development environment)

## Configuration
First, let's create our custom configuration to run `fwcloud` for development purposes.

```
cp .env.example .env
```

Fill the `TYPEORM_*` variables with your database settings. If you want to use a dockerized `mysql`, let them empty and check out next section.


## Development / Testing Databases (optional)
A `docker-compose.yml` is provided in order to run dockerized `mysql` for testing and development. If you want to use these databases and you have docker installed, run the following commands:

```
cd tests/
docker-compose up -d
```

It will run a dockerized `mysql` instance using port `8887` (for development) and other instance using port `8888` for testing.

By default, tests expects a `mysql` at port `8888` thus no changes are required. However, if you want to use the development database, then change your `.env` file with:

```
TYPEORM_HOST=localhost
TYPEORM_PORT=8887
TYPEORM_DATABASE=fwcloud
TYPEORM_USERNAME=fwcdbusr
TYPEORM_PASSWORD=fwcdbusr
```

## Compile
As you know, we use TypeScript thus before running `fwcloud` we must compile the code. You can run `npm run build` or `npm run watch` (keep a process which compiles the project after a file save).
For use `fwcli`, code must be compiled first too. So, let's do it:

```
npm install
npm run build
```

## Generate keys
Now, let's generate the keys application use for `crypt` stuff:

```
node fwcli keys:generate
```

## Run migrations
Now let's run migration to be sure our database contains the last schema version:

```
node fwcli migration:run
```

And assure it contains all default data:
```
node fwcli migration:data
```

## Run FwCloud
Now, we can run the application:

```
npm run start
```

