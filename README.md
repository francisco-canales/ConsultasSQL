# 🏡 Sistema de Reservas de Alojamientos Turísticos - PostgreSQL

## 📖 Descripción

Este proyecto contiene una colección de **20 consultas SQL desarrolladas en PostgreSQL utilizando pgAdmin**, orientadas a la gestión de una plataforma de alojamientos turísticos similar a Airbnb.

Las consultas permiten realizar operaciones de:

* Inserción de datos (`INSERT`)
* Consulta de información (`SELECT`)
* Actualización de registros (`UPDATE`)
* Eliminación de datos (`DELETE`)
* Combinación de tablas (`JOIN`)
* Funciones de agregación (`SUM`, `AVG`, `COUNT`)
* Agrupamiento y filtrado (`GROUP BY`, `HAVING`)
* Subconsultas (`SUBQUERY`)

---

## 🛠️ Tecnologías Utilizadas

* PostgreSQL
* pgAdmin 4
* SQL

---

## 📂 Estructura de la Base de Datos

La base de datos está compuesta por las siguientes tablas:

| Tabla        | Descripción                                     |
| ------------ | ----------------------------------------------- |
| propietarios | Información de los propietarios de alojamientos |
| alojamientos | Datos de las propiedades publicadas             |
| huespedes    | Información de los huéspedes                    |
| reservas     | Reservas realizadas por los huéspedes           |
| pagos        | Registro de pagos asociados a reservas          |
| resenas      | Opiniones y calificaciones de los huéspedes     |

---

# 📋 Consultas Implementadas

## 1️⃣ Insertar un nuevo propietario

```sql
INSERT INTO propietarios (nombre, apellido, email, telefono)
VALUES ('Roberto', 'Hernández', 'roberto.h@email.com', '+503-7890-1234');
```

**Objetivo:** Registrar un nuevo propietario en el sistema.

---

## 2️⃣ Insertar un alojamiento

```sql
INSERT INTO alojamientos (...)
VALUES (...);
```

**Objetivo:** Registrar una nueva propiedad asociada a un propietario.

---

## 3️⃣ Insertar huésped y reserva

```sql
INSERT INTO huespedes (...);
INSERT INTO reservas (...);
```

**Objetivo:** Crear un huésped y posteriormente registrar una reserva.

---

## 4️⃣ Registrar un pago

```sql
INSERT INTO pagos (...);
```

**Objetivo:** Almacenar el pago correspondiente a una reserva.

---

## 5️⃣ Consultar alojamientos activos

```sql
SELECT nombre, tipo, ciudad, precio_noche
FROM alojamientos
WHERE activo = true;
```

**Objetivo:** Mostrar únicamente los alojamientos disponibles.

---

## 6️⃣ Consultar huéspedes por nacionalidad

```sql
SELECT nombre, apellido, email, nacionalidad
FROM huespedes
WHERE nacionalidad = 'Estados Unidos';
```

**Objetivo:** Filtrar huéspedes según su país de origen.

---

## 7️⃣ Consultar reservas entre fechas

```sql
SELECT *
FROM reservas
WHERE fecha_entrada BETWEEN '2025-07-01' AND '2025-08-31';
```

**Objetivo:** Obtener reservas realizadas en un período determinado.

---

## 8️⃣ Actualizar precio de alojamiento

```sql
UPDATE alojamientos
SET precio_noche = 50.00
WHERE id_alojamiento = 1;
```

**Objetivo:** Modificar el precio por noche de una propiedad.

---

## 9️⃣ Actualizar estado de reserva

```sql
UPDATE reservas
SET estado = 'completada'
WHERE id_reserva = 5;
```

**Objetivo:** Cambiar el estado de una reserva.

---

## 🔟 Eliminar una reseña

```sql
DELETE FROM resenas
WHERE id_resena = 3;
```

**Objetivo:** Eliminar una reseña específica del sistema.

---

## 1️⃣1️⃣ INNER JOIN entre reservas y huéspedes

```sql
SELECT ...
FROM reservas r
INNER JOIN huespedes h
ON r.id_huesped = h.id_huesped;
```

**Objetivo:** Mostrar información conjunta de reservas y huéspedes.

---

## 1️⃣2️⃣ INNER JOIN múltiple

```sql
SELECT ...
FROM alojamientos a
INNER JOIN propietarios p ...
INNER JOIN reservas r ...
```

**Objetivo:** Relacionar alojamientos, propietarios y reservas.

---

## 1️⃣3️⃣ JOIN entre pagos, reservas y huéspedes

```sql
SELECT ...
FROM pagos pag
INNER JOIN reservas r ...
INNER JOIN huespedes h ...
```

**Objetivo:** Consultar información completa de pagos realizados.

---

## 1️⃣4️⃣ LEFT JOIN para alojamientos sin reseñas

```sql
SELECT ...
FROM alojamientos a
LEFT JOIN resenas res ...
```

**Objetivo:** Identificar propiedades que aún no han recibido reseñas.

---

## 1️⃣5️⃣ LEFT JOIN para alojamientos sin reservas

```sql
SELECT ...
FROM alojamientos a
LEFT JOIN reservas r ...
WHERE r.id_reserva IS NULL;
```

**Objetivo:** Encontrar propiedades que nunca han sido reservadas.

---

## 1️⃣6️⃣ Calcular ingresos totales por alojamiento

```sql
SELECT
    a.nombre,
    SUM(r.precio_total)
FROM alojamientos a
INNER JOIN reservas r ...
GROUP BY a.nombre;
```

**Objetivo:** Obtener los ingresos generados por cada alojamiento.

---

## 1️⃣7️⃣ Calcular promedio de calificaciones

```sql
SELECT
    a.nombre,
    AVG(res.calificacion)
FROM alojamientos a
INNER JOIN resenas res ...
GROUP BY a.nombre;
```

**Objetivo:** Determinar la valoración promedio de cada propiedad.

---

## 1️⃣8️⃣ Top 5 alojamientos con más reservas

```sql
SELECT ...
ORDER BY total_reservas DESC
LIMIT 5;
```

**Objetivo:** Identificar los alojamientos más populares.

---

## 1️⃣9️⃣ Alojamientos con más de una reserva

```sql
SELECT ...
GROUP BY a.nombre
HAVING COUNT(r.id_reserva) > 1;
```

**Objetivo:** Filtrar propiedades con alta demanda.

---

## 2️⃣0️⃣ Subconsulta: alojamiento más caro

```sql
SELECT nombre, precio_noche
FROM alojamientos
WHERE precio_noche =
(
    SELECT MAX(precio_noche)
    FROM alojamientos
);
```

**Objetivo:** Encontrar el alojamiento con el precio por noche más alto.

---

# 🎯 Competencias Aplicadas

Durante el desarrollo de estas consultas se aplicaron conceptos fundamentales de bases de datos:

* Diseño relacional
* Integridad referencial
* Manipulación de datos (DML)
* Consultas avanzadas
* Funciones de agregación
* Relaciones entre tablas
* Optimización mediante JOINs
* Uso de subconsultas

---

# 👨‍💻 Autor

**Francisco Canales**

Proyecto académico desarrollado utilizando PostgreSQL y pgAdmin como parte de la práctica de Bases de Datos.
