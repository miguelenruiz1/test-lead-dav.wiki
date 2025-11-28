La priorización se realizó considerando:

-   Valor de negocio
-   Impacto directo en el cliente
-   Dependencias técnicas entre las HU
-   Riesgos de implementación
-   Necesidad de mantener flujo continuo entre equipos

------------------------------------------------------------------------

## Prioridad 1 -- HU C: Aplicar descuento en tiempo real

### 🔧 Justificación técnica

Es el núcleo del sistema.
Todas las demás funcionalidades dependen del cálculo de descuentos.

### Justificación de negocio

Impacta directamente el flujo de compra y la conversión del cliente.
Sin este cálculo, el checkout no es funcional.

------------------------------------------------------------------------

##  Prioridad 2 -- HU A: Ver el resumen del descuento

###  Justificación técnica

Se soporta sobre el motor de descuentos de la HU C.
No se puede mostrar un resumen si no existe un cálculo previo.

###  Justificación de negocio

Brinda claridad al cliente antes de confirmar su compra.
Reduce dudas y mejora la transparencia del proceso de pago.

------------------------------------------------------------------------

## Prioridad 3 -- HU B: Auditoría de transacciones

###  Justificación técnica

Depende de la existencia de las otras dos historias:
- El cálculo (HU C)
- El resumen (HU A)

###  Justificación de negocio

Es importante para administración, monitoreo y trazabilidad,
pero no afecta directamente la experiencia del comprador.

------------------------------------------------------------------------

# Orden Final Aplicado en los Sprints

##  Sprint 1

Incluyó:
- **HU C** -- Motor de descuento
- **HU A** -- Resumen del descuento

Ambas necesarias para liberar un incremento funcional completo centrado
en el cliente.

------------------------------------------------------------------------

##  Sprint 2

Incluyó:
- **HU B** -- Auditoría de descuentos

Implementada después, ya que depende del flujo final y no bloquea el
funcionamiento principal del checkout.

------------------------------------------------------------------------

#  Conclusión

La priorización garantiza:
- Desarrollo incremental
- Máximo valor desde el Sprint 1
- Eliminación de dependencias técnicas
- Flujo de trabajo estable entre equipos
- Entrega continua sin bloqueos
