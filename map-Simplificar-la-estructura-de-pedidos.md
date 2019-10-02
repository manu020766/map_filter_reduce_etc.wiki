# 1º Simplificar la estructura de pedidos
```
let pedidos = [
    {
        pedidoId: 1,
        cliente: {
            nombre: "cliente 1"
        }
    },{
        pedidoId: 2,
        cliente: {
            nombre: "cliente 2"
        }
    },{
        pedidoId: 3,
        cliente: {
            nombre: "cliente 3"
        }
    }
]

let simplificarPedidos = pedidos.map(pedido => {
  return {
    pedidoId: pedido.pedidoId,
    cliente: pedido.cliente.nombre
  }
})
console.log("simplificarPedidos => ", simplificarPedidos)
```