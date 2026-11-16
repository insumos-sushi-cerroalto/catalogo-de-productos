# catalogo-de-productos

## Precios de oferta

Los productos se configuran en la lista `products` de `index.html`. Para mostrar un precio anterior tachado en el catálogo, agrega el atributo opcional `previousPrice` con el precio anterior en pesos:

```js
{ id: 1, name: "Producto", price: 2500, previousPrice: 3000, category: "algas", stock: 8, unit: "pack", image: "images/products/alga-nori.png" }
```

Sin `previousPrice`, el producto muestra únicamente su precio actual. El precio del carrito y del pedido sigue siendo `price`.
