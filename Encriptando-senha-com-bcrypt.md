Para encriptar uma senha de forma assíncrona
1. Instale o bcrypt

```js
npm install bcryptjs
```
2. Faça a importação do bcrypt

```js
const { hash, genSalt } = require('bcryptjs')
```

3) Gere um valor de "salt"

```js
const salt = genSalt(10);
``` 

4) Aplique o hash ao valor a ser encriptado 

```js
const password = '1234'
const hashed = await hash(password, salt)
// salve o hash no BD.
``` 