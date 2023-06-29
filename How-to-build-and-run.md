## How to build

### Install dependencies

- [Node JS](https://nodejs.org/en/download/)
- [FFmpeg](https://ffmpeg.org/)

### Clone the repository

```sh
git clone https://github.com/guilhermeg2k/neofy.git
```

### Create and change a .env file as the example

- If you want to use on other devices you need to put your local ipv4
- Example:

```sh
NEXT_PUBLIC_IP=localhost
NEXT_PUBLIC_PORT=3000
NEXT_PUBLIC_WS_DEV_PORT=3001
NODE_ENV=production
```

### In the project folder install dependencies and build
Make sure that your build folder it's empty or doesn't exists yet
```sh
npm install
npm run build
```

### Generate SQLITE DataBase
```sh
npm run db-generate
npm run db-seed
```

### Start the local server

```sh
npm run start
```