# Inmobiliaria — Administración de Inmuebles

Este contexto cubre la **administración** de inmuebles por cuenta de sus propietarios: la
inmobiliaria capta el inmueble, firma un contrato con un cliente, y a partir de ahí
sostiene la relación en el tiempo cobrando el canon y atendiendo los daños. Los hechos
recurrentes del negocio son los **pagos** y las **solicitudes de mantenimiento**.

## Lenguaje

### El negocio

**Administración**:
Gestionar un inmueble por cuenta de su propietario durante la vigencia de un contrato:
cobrar, atender mantenimiento, responder por el inmueble.
_Avoid_: Corretaje, intermediación — esos nombran solo la venta inicial, no la relación
sostenida en el tiempo.

**Captación**:
El acto por el cual un empleado incorpora un inmueble al portafolio de la inmobiliaria.
El empleado que lo hace queda registrado como su captador.
_Avoid_: Publicación, alta.

### Las partes

**Propietario**:
La persona dueña del inmueble, que delega su administración a la inmobiliaria.
_Avoid_: Dueño, arrendador — el arrendador contractual es la inmobiliaria, no el propietario.

**Cliente**:
La contraparte del contrato: quien arrienda o quien compra. Es cliente desde antes de
firmar. Su rol —arrendatario o comprador— **se deriva de sus contratos**, no se declara
sobre el cliente: un mismo cliente puede arrendar un inmueble y comprar otro.
_Avoid_: Inquilino, arrendatario, comprador — designan roles que el cliente adquiere al
firmar un contrato de un tipo u otro, no una entidad distinta.

**Empleado**:
Persona que trabaja para la inmobiliaria. Su función la determina su rol, no una tabla
aparte por oficio.
_Avoid_: Asesor, agente — nombran un rol posible, no la entidad.

### Los hechos

**Inmueble**:
La unidad física administrada: apartamento, casa o local.
_Avoid_: Propiedad, predio.

**Contrato**:
El acuerdo entre un cliente y la inmobiliaria sobre un inmueble, de arriendo o de venta,
con una vigencia definida.

**Pago**:
Una entrega de dinero imputada a un contrato. Un pago siempre corresponde a un **periodo**
del contrato.
_Avoid_: Abono, cuota, recaudo.

**Periodo**:
El lapso del contrato que un pago cubre — típicamente un mes de arriendo. Es lo que
permite decir si un contrato está al día o en mora; la fecha en que se recibió el dinero,
por sí sola, no lo dice.

**Pago parcial**:
Uno de varios pagos que cubren el mismo periodo. Es un caso normal del negocio, no una
anomalía: un cliente puede abonar el canon en dos entregas dentro del mismo mes.

**Mora**:
La condición de un contrato que tiene periodos vencidos sin cubrir en su totalidad.

**Solicitud de mantenimiento**:
El reporte de un daño o necesidad sobre un inmueble, atendido por un empleado.
_Avoid_: Ticket, incidencia, reclamo.
