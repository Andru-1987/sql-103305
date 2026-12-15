### Diagrama Entidad-Relación (Notación Peter Chen)

![DER en clase por Leo](.img/der_biblioteca.jpeg)

---

### DDL - PostgreSQL

```sql
CREATE TABLE autores (
    idautor INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100) NOT NULL,
    nacionalidad VARCHAR(80)
);

CREATE TABLE generos (
    idgenero INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(80) NOT NULL UNIQUE
);

CREATE TABLE libros (
    idlibros INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    cantidad INTEGER NOT NULL DEFAULT 0 CHECK (cantidad >= 0),
    precio NUMERIC(10, 2) NOT NULL CHECK (precio >= 0),
    idautor INTEGER NOT NULL,
    idgenero INTEGER NOT NULL,
    CONSTRAINT fk_libros_autor
        FOREIGN KEY (idautor) REFERENCES autores (idautor)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT fk_libros_genero
        FOREIGN KEY (idgenero) REFERENCES generos (idgenero)
        ON UPDATE CASCADE ON DELETE RESTRICT
);

CREATE TABLE clientes (
    idcliente INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100) NOT NULL,
    nacionalidad VARCHAR(80)
);

CREATE TABLE prestamos (
    idprestamo INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    idcliente INTEGER NOT NULL,
    idlibros INTEGER NOT NULL,
    fecha_prestamo DATE NOT NULL DEFAULT CURRENT_DATE,
    fecha_devolucion DATE,
    CONSTRAINT chk_fechas_prestamo
        CHECK (fecha_devolucion IS NULL OR fecha_devolucion >= fecha_prestamo),
    CONSTRAINT fk_prestamos_cliente
        FOREIGN KEY (idcliente) REFERENCES clientes (idcliente)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT fk_prestamos_libro
        FOREIGN KEY (idlibros) REFERENCES libros (idlibros)
        ON UPDATE CASCADE ON DELETE RESTRICT
);
```[cite: 1]

```
