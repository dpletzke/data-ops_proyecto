# Dominio de negocio — Administración de inmuebles

## 1. El ámbito

Nuestra inmobiliaria **administra** inmuebles por cuenta de sus propietarios. No vive de
intermediar una venta y desaparecer: vive de sostener la relación en el tiempo. Un empleado
**capta** el inmueble e ingresa al portafolio; cuando un cliente decide, se firma un
**contrato** de arriendo o de venta; y a partir de ahí la operación consiste en **cobrar el
canon mes a mes** y **atender los daños** que el arrendatario reporta.

Por eso los dos hechos que se repiten en el tiempo —y que el modelo transaccional existe
para registrar— son los **pagos** y las **solicitudes de mantenimiento**. Las preguntas que
la operación necesita responder todos los días son de ese tipo: *¿qué contratos están en
mora y por cuántos periodos?*, *¿qué inmuebles tienen solicitudes abiertas sin asignar?*,
*¿qué asesor responde por este contrato?* La estructura interna —empleados con rol y
supervisor— existe porque esas preguntas siempre terminan en un responsable.

Todos los valores monetarios están en **pesos colombianos (COP)**, con `NUMERIC(14,2)` para
no perder precisión al agregar cartera.

El glosario de términos del dominio vive en [`CONTEXT.md`](../CONTEXT.md).

## 2. Modelo entidad-relación

Refleja el esquema **después de aplicar todas las migraciones**, incluida
`pago.periodo` (añadida en `V202608121200`).

```mermaid
erDiagram
    ROL_EMPLEADO ||--o{ EMPLEADO : clasifica
    EMPLEADO ||--o{ EMPLEADO : supervisa
    EMPLEADO ||--o{ INMUEBLE : capta
    EMPLEADO ||--o{ CONTRATO : gestiona
    EMPLEADO ||--o{ SOLICITUD_MANTENIMIENTO : atiende
    PROPIETARIO ||--o{ INMUEBLE : posee
    INMUEBLE ||--o{ CONTRATO : origina
    INMUEBLE ||--o{ SOLICITUD_MANTENIMIENTO : recibe
    CLIENTE ||--o{ CONTRATO : firma
    CONTRATO ||--o{ PAGO : recibe

    ROL_EMPLEADO {
        int id_rol PK
        text nombre_rol UK
        text descripcion
    }
    EMPLEADO {
        int id_empleado PK
        int id_rol FK
        int id_supervisor FK
        text nombre
        text telefono
        date fecha_contratacion
        boolean activo
    }
    PROPIETARIO {
        int id_propietario PK
        text nombre
        text documento_identidad UK
        text telefono
        text email
    }
    CLIENTE {
        int id_cliente PK
        text nombre
        text telefono
        text email UK
    }
    INMUEBLE {
        int id_inmueble PK
        int id_propietario FK
        int id_empleado_captador FK
        text direccion UK
        text tipo_inmueble
        numeric area_m2
        smallint habitaciones
        smallint banos
        numeric valor_arriendo
        numeric valor_venta
        text estado
    }
    CONTRATO {
        int id_contrato PK
        int id_inmueble FK
        int id_cliente FK
        int id_empleado FK
        text tipo_contrato
        date fecha_inicio
        date fecha_fin
        numeric valor_total
        text estado
    }
    PAGO {
        int id_pago PK
        int id_contrato FK
        date fecha_pago
        date periodo
        numeric monto
        text tipo_pago
        text estado_pago
    }
    SOLICITUD_MANTENIMIENTO {
        int id_solicitud PK
        int id_inmueble FK
        int id_empleado FK
        date fecha_solicitud
        text descripcion
        text estado
    }
```

## 3. Reglas de negocio y cómo se expresan en la base

| # | Regla | Cómo se expresa |
|---|---|---|
| R1 | Un inmueble tiene un solo propietario y un solo empleado captador | FK obligatorias en `inmueble` |
| R2 | Un inmueble se ofrece en arriendo, en venta, o en ambos — pero con algún precio | `CHECK (valor_arriendo IS NOT NULL OR valor_venta IS NOT NULL)`; no hay columna `operacion`: el precio que existe *es* la oferta |
| R3 | Todo valor monetario es positivo | `CHECK (... > 0)` en `valor_arriendo`, `valor_venta`, `valor_total`, `monto` |
| R4 | Un contrato de arriendo siempre tiene fecha de terminación; uno de venta no | `CHECK (tipo_contrato <> 'arriendo' OR fecha_fin IS NOT NULL)` |
| R5 | Un inmueble acumula varios contratos a lo largo del tiempo | Sin restricción de unicidad: la renovación con otro arrendatario es el caso normal |
| R6 | Un pago siempre corresponde a un **periodo** del contrato | `pago.periodo DATE`, anclado al día 1 por `CHECK` |
| R7 | **Un periodo puede cubrirse con varios pagos parciales** | Sin unicidad sobre `(id_contrato, periodo)` — ver §4 |
| R8 | Una solicitud asignada tiene siempre un responsable | `CHECK (estado <> 'asignada' OR id_empleado IS NOT NULL)` |
| R9 | El rol de un cliente —arrendatario o comprador— se deriva de sus contratos | No existe `cliente.tipo_cliente`: duplicarlo permitiría contradecir a `contrato.tipo_contrato` |
| R10 | La mora se calcula comparando lo causado con lo recaudado por periodo | Vista repetible `vw_estado_cartera` |

## 4. Error de diseño corregido vía roll forward

`V202608121300` implementó R6 como una restricción **`UNIQUE (id_contrato, periodo)`** sobre
`pago`: si un pago cubre un periodo, parecía evidente que el canon de agosto se pagaba una
sola vez. La migración aplicó **en verde**, porque los datos semilla tenían exactamente un
pago por mes y no había con qué contradecir la suposición.

Esa lectura confunde *"un pago cubre un periodo"* con *"un periodo se cubre con un solo
pago"*. Cuando `V202608121400` cargó los cobros reales de agosto de 2026 —tres arrendatarios
que abonaron el canon en dos entregas, como hace cualquiera que cobra quincenalmente— el
`INSERT` falló en el pipeline:

```text
ERROR: duplicate key value violates unique constraint "uq_pago_contrato_periodo"
```

El **entorno `dev` detuvo el error antes de que llegara a `main`**: la migración corrió
sobre un pull request, no sobre producción. Eso es precisamente para lo que existen dos
entornos.

La corrección (`V202608121350`) no reescribe la migración anterior. Elimina la restricción,
porque no estaba mal implementada sino mal concebida: un pago ya está identificado
unívocamente por `id_pago` y no hay nada que restringir. Lo que sí hacía falta era el índice
para agrupar pagos por periodo, que es como los consulta `vw_estado_cartera` — ese era el
requisito real desde el principio.

```sql
ALTER TABLE pago DROP CONSTRAINT uq_pago_contrato_periodo;
CREATE INDEX ix_pago_contrato_periodo ON pago (id_contrato, periodo);
```

El fix lleva el número `202608121350` —**menor** que la migración que falló— porque se
escribió a las 13:50, diez minutos antes de que la de las 14:00 volviera a intentarse. Es
legal: Flyway solo prohíbe aplicar una versión inferior a otra ya aplicada **con éxito**, y
`…1400` nunca se aplicó. Ver
[`docs/adr/0002-fix-numerado-entre-versiones.md`](adr/0002-fix-numerado-entre-versiones.md).

Ambas migraciones quedan en el historial. La cicatriz es el registro de auditoría.
