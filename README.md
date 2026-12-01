# Tienda Austro — Semana 8

Autor: Lenin Sarmiento

Proyecto académico de Astro con los seis productos y SVG originales de la referencia. Usa Layout, Header, Footer, ProductCard, Grid y Flexbox.

## Ejecutar

```sh
npm install
npm run dev
```

Abrir http://localhost:4321. Catálogo: http://localhost:4321/productos.

Para comprobar producción: `npm run build` y `npm run preview`.

## Rutas
- `/`: inicio y tres destacados.
- `/productos`: catálogo fiel a la referencia.
- `/categorias`: retos de agrupación, precio sin IVA y etiqueta destacado.
- `/producto/1` a `/producto/6`: detalles estáticos con getStaticPaths().

Los retos se mantienen fuera del catálogo principal para respetar el diseño de referencia. El botón Agregar muestra un aviso de demostración; no implementa carrito ni pagos.

## Entrega
- GitHub: https://github.com/lpsarmiento-sketch/tienda-austro.git
- Vercel: https://tienda-austro.vercel.app/
- Captura del catálogo: 
