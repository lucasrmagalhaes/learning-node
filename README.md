```
npm i lodash
```

```
npm i -g nodemon
```

```
npm init --yes
```

```
npm i -s express
```

```
npm i -s body-parser
```

```
npm i -s socket.io
```

[MongoDB](https://account.mongodb.com/account/login)

```
npm i -s mongoose
```

```
npm i --save-dev jasmine
```

```
./node_modules/.bin/jasmine init
```

```
npm i --save-dev request
```

## Banco de dados

O `server.js` lê a conexão da variável `MONGO_CONNECTION`. Sem ela, usa um MongoDB local (`mongodb://localhost:27017/learning_node`).

```
MONGO_CONNECTION="mongodb://localhost:27017/learning_node" npm start
```
