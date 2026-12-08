## DER (Diagrama Entidad-Relación)

```mermaid
erDiagram
    USUARIO ||--o{ RESERVA : realiza
    USUARIO {
        bigint id PK
        varchar username
        varchar password
        varchar first_name
        varchar last_name
        varchar email
        varchar telefono
        varchar rol
    }
    RESERVA {
        bigint id PK
        date fecha
        time hora_inicio
        time hora_fin
        int cantidad_personas
        bigint usuario_id FK
    }
```

Un usuario puede realizar muchas reservas. Cada reserva pertenece a un solo usuario.

## Modelo relacional

- **Usuario** (**id**, username, password, first_name, last_name, email, telefono, rol)
- **Reserva** (**id**, fecha, hora_inicio, hora_fin, cantidad_personas, *usuario_id*)
  - `usuario_id` es clave foránea que referencia a `Usuario.id`

## Diagrama de clases simplificado

```mermaid
classDiagram
    class Usuario {
        +int id
        +String username
        +String password
        +String email
        +String telefono
        +String rol
    }
    class Reserva {
        +int id
        +Date fecha
        +Time hora_inicio
        +Time hora_fin
        +int cantidad_personas
        +Usuario usuario
    }
    Usuario "1" --> "0..*" Reserva : realiza
```