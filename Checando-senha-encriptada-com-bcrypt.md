Para verificar uma senha encriptada com bcript

1. Tenha o bcript instalado

```
npm install bcryptjs
```

2. Faça a importação do bcrypt (modo assíncrono)

```
const  { compare } = require('bcryptjs')
```

3. execute a comparação

```
// carregue o valor de hashedPassword do BD.

const resultado = await compare("1234", hashed) 

// resultado = true ou false 
```


