```
let pedidos = [
    {
        cliente: {
            nombreCliente: "Oscar Blancarte"
        },
        productos: [
            {
                id: 1,
                nombre: "Banana"
            },{
                id: 2,
                nombre: "strawberry"
            }
        ]
    },{
        cliente: {
            nombreCliente: "Carlos Raygoza"
        },
        productos: [
            {
                id: 3,
                nombre: "apple"
            },{
                id: 2,
                nombre: "strawberry"
            }
        ]
    },{
        cliente: {
            nombreCliente: "Andres Bedoya"
        },
        productos: [
            {
                id: 4,
                nombre: "Watermelon"
            },{
                id: 2,
                nombre: "apple"
            },{
                id: 1,
                nombre: "Banana"
            }
        ]
    }
]

let simplesPedidos = pedidos.map(pedido => {
    return pedido.productos.map(producto => { return {cliente: pedido.cliente.nombreCliente, producto: producto.nombre }})
})

console.log("simplesPedidos => ", simplesPedidos)

[{
  cliente: "Oscar Blancarte",
  producto: "Banana"
},{
  cliente: "Oscar Blancarte",
  producto: "strawberry"
}], {
  cliente: "Carlos Raygoza",
  producto: "apple"
}, {
  cliente: "Carlos Raygoza",
  producto: "strawberry"
}, {
  cliente: "Andres Bedoya",
  producto: "Watermelon"
}, {
  cliente: "Andres Bedoya",
  producto: "apple"
}, {
  cliente: "Andres Bedoya",
  producto: "Banana"
}]

```