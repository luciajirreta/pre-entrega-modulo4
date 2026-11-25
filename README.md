# Pre-entrega Módulo 4 - SQL

## Objetivo

Extraer información relevante para la toma de decisiones de negocio mediante consultas SQL que combinan múltiples tablas, funciones de agregación y subconsultas.

## Herramientas utilizadas

- PostgreSQL
- pgAdmin 4
- GitHub

## Base de datos

Se utiliza la base de datos `tienda`, proporcionada durante el curso.

Debido a que esta base no contiene una tabla denominada `ventas`, las consultas se adaptaron utilizando las tablas `pedidos` y `detalle_pedidos`.

Se consideran únicamente los pedidos con estado `Completado` como compras realizadas.

## Consultas desarrolladas

### 1. Rentabilidad por categoría

Identifica las categorías con mayores ingresos, mostrando las unidades vendidas y el ingreso total. Permite orientar decisiones comerciales y de inventario.

### 2. Clientes sin compras

Identifica a los clientes que todavía no realizaron compras completadas, facilitando el desarrollo de promociones para incentivar su primera compra.

### 3. Top de compras por cliente

Identifica el producto comprado con mayor frecuencia por cada cliente y la fecha de su última compra, permitiendo personalizar promociones y estrategias de fidelización.

## Conceptos aplicados

- INNER JOIN y LEFT JOIN
- Alias de tablas
- GROUP BY y HAVING
- Funciones de agregación: SUM, COUNT y MAX
- IS NULL y COALESCE
- Subconsultas correlacionadas
- ORDER BY y LIMIT

## Archivo de entrega

`pre-entrega-modulo4.sql`: contiene las tres consultas SQL comentadas y ejecutadas correctamente en PostgreSQL.
