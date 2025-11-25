<!--API Clientes-->
## API Clientes

### GET/clientes
-**Descrição**: Lista todos os clientes 

-**Response**: Array clientes

#### POST/Clientes
-**Descrição**: Gera um novo cliente
-**Body**: 
```
{
    "nomeCliente": "nome e sobrenome",
	"cpfCliente": "12345678910",
	"foneCliente": "19991762955",
	"emailCliente": "nome.cliente@example.com",
	"enderecoCliente": "Avenida Elza Zagui Menuzzo , 367, Jardim Maria Luiza, Sumaré, SP, 13178-833"
}
```
-**Response**: 
```
{
    "message": "Cliente cadastrado com sucesso!"
}
```

#### PUT/clientes
-**Descrição**: Atualiza os dados do cliente
-**Body**:
```
{
    "nomeCliente": "nome e sobrenome atualizado",
	"cpfCliente": "12345689761",
	"foneCliente": "49212897860",
	"emailCliente": "nome.cliente@example.com",
	"enderecoCliente": "Avenida Elza Zagui Menuzzo , 367, Jardim Maria Luiza, Sumaré, SP, 13178-833"
}
```
-**Response**:
```
{
    "message": "Cliente atualizado com sucesso!"
}
```


#### DELETE/clientes
-**Descrição**: Deleta um cliente
-**Response**:
```
{
    "message": "Cliente deletado com sucesso!"
}
```

<!--API Pedidos-->

## API Pedidos

### Pedidos

#### GET/pedidos
-**Descrição**: Lista todos os clientes 
-**Response**: Array de pedidos

#### POST/pedidos
-**Descrição**: Gera um novo pedido
-**Body**: 
```
{
    "idCliente": "78CA14ED-8105-4BE7-B7C2-E6E536708D0E",
    "dataPedido": "2025-10-03",
    "tipoEntrega": "urgente",
    "distanciaKm": 70,
    "pesoCarga": 28.5,
    "valorKm": 4.7,
    "valorKg": 2.9
}
```
-**Response**: 
```
{
    "message": "Pedido cadastrado com sucesso!"
}
```

#### PUT/pedidos
-**Descrição**: Atualiza um Pedido já existente
-**Body**:
```
{
    "dataPedido": "2025-10-03",
    "tipoEntrega": "normal",
    "distanciaKm": 70,
    "pesoCarga": 28.5,
    "valorKm": 4.7,
    "valorKg": 2.9
}
```
-**Response**:
```
{
    "message": "Pedido atualizado com sucesso!"
}
```


#### DELETE/clientes
-**Descrição**: Deleta um Pedido já existente
-**Response**:
```
{
    "message": "Pedido deletado com sucesso!"
}
```

<!--API Entregas-->