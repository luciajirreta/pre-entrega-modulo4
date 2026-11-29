-- PRE-ENTREGA MODULO 4
-- Consultas multicapa para analisis de negocio
-- Base de datos: tienda
-- Motor: PostgreSQL

-- CONSULTA 1: Rentabilidad por categoria
-- Identificar las categorias que generan mayores ingresos
-- para orientar las decisiones comerciales y de inventario.
-- Se consideran solamente los pedidos completados.
-- Umbral definido en 1000 para identificar categorias
-- con ingresos superiores a ese importe.

SELECT
    c.nombre_categoria,
    SUM(d.cantidad) AS unidades_vendidas,
    SUM(d.subtotal) AS ingreso_total
FROM categorias AS c
INNER JOIN productos AS p
    ON c.categoria_id = p.categoria_id
INNER JOIN detalle_pedidos AS d
    ON p.producto_id = d.producto_id
INNER JOIN pedidos AS pe
    ON d.pedido_id = pe.pedido_id

WHERE pe.estado = 'Completado'
GROUP BY c.categoria_id, c.nombre_categoria
HAVING SUM(d.subtotal) > 1000
ORDER BY ingreso_total DESC;

-- CONSULTA 2: Clientes sin compras
-- Identificar clientes que aun no realizaron compras completadas
-- para desarrollar promociones e incentivar su primera compra.

SELECT
    c.cliente_id,
    c.nombre,
    c.apellido,
    COALESCE(pe.pedido_id, 0) AS compras
FROM clientes AS c
LEFT JOIN pedidos AS pe
    ON c.cliente_id = pe.cliente_id
    AND pe.estado = 'Completado'
WHERE pe.pedido_id IS NULL
ORDER BY c.cliente_id ASC;

-- CONSULTA 3: Top de compras por cliente
-- Identificar el producto comprado con mayor frecuencia
-- por cada cliente y la fecha de su ultima compra.
-- Esta informacion permite personalizar promociones
-- y desarrollar estrategias de fidelizacion.
-- Se consideran solamente los pedidos completados.

SELECT
    c.cliente_id,
    c.nombre,
    c.apellido,
    (
        SELECT p.nombre_producto
        FROM pedidos AS pe2
        INNER JOIN detalle_pedidos AS d
            ON pe2.pedido_id = d.pedido_id
        INNER JOIN productos AS p
            ON d.producto_id = p.producto_id
        WHERE pe2.cliente_id = c.cliente_id
            AND pe2.estado = 'Completado'
        GROUP BY p.producto_id, p.nombre_producto
        ORDER BY COUNT(*) DESC, p.producto_id ASC
        LIMIT 1
    ) AS producto_favorito,
    MAX(pe.fecha_pedido) AS ultima_compra
FROM clientes AS c
INNER JOIN pedidos AS pe
    ON c.cliente_id = pe.cliente_id
WHERE pe.estado = 'Completado'
GROUP BY c.cliente_id, c.nombre, c.apellido
ORDER BY c.cliente_id ASC;
