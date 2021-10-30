## Tools

You'll need the following tools installed to run applications locally:

- [`nvm`](https://github.com/nvm-sh/nvm)

- [NodeJS](https://nodejs.org/en/) v14

   ```bash
   nvm install 14
   ```

- [`pnpm`](https://pnpm.io/)

   ```bash
   npm i -g pnpm
   ```

- [`docker`](https://www.docker.com/get-started)

- [`docker-compose`](https://docs.docker.com/compose/)

   > This can be aliased if your version of docker contains docker compose
   >
   > ```bash
   > alias docker-compose="docker compose"
   > ```
   > 
   > Eventually, all scripts will be moved to use `docker compose` instead of `docker-compose`

## OS Specific Configuration

### Linux

None. Aaron develops on Ubuntu :)

### Windows

- `nvm` - This tool doesn't *exactly* exist for windows. Either install a compatible NodeJS version (14.x), or use [this version of `nvm`](https://github.com/coreybutler/nvm-windows) for windows

### MacOS

> TODO - I don't develop on a mac, fill this out if you run into issues and you do!
