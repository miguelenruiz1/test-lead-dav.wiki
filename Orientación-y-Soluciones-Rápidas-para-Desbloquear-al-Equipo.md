## a) Pruebas de integración fallan al aplicar descuentos en carritos grandes

###  Posibles causas

-   Cálculo del descuento toma demasiado tiempo (ineficiencia en
    algoritmo).
-   Consultas a la base de datos no optimizadas.
-   Tiempo de respuesta del servicio excede el límite configurado en las
    pruebas.
-   Uso excesivo de loops o cálculos repetitivos.

###  Soluciones rápidas

1.  **Optimizar el cálculo del descuento**
    -   Verificar si la función recalcula montos dentro de loops.
    -   Evitar operaciones innecesarias y reducir cálculos repetitivos.
2.  **Implementar paginación o chunking en pruebas**
    -   Si el carrito tiene cientos de productos, dividirlos en bloques
        razonables.
3.  **Revisar índices en PostgreSQL**
    -   Asegurar que `cart_id` y campos usados en búsquedas tengan
        índices.
4.  **Incrementar temporalmente el timeout de integración**
    -   Para validar si el problema es performance o error funcional.
5.  **Activar logs detallados solo en modo test**
    -   Para identificar exactamente dónde se degrada el rendimiento.
6.  **Ejecutar pruebas con profiler**
    -   Identificar puntos calientes del código.

------------------------------------------------------------------------

## b) DevOps reporta latencia inesperada tras despliegue en Kubernetes

###  Posibles causas

-   Falta de recursos en el pod (CPU/Memoria).
-   Configuración insuficiente de HPA (Horizontal Pod Autoscaler).
-   Pod en un nodo saturado.
-   Problemas con el readiness/liveness probe.
-   Latencia por networking interno.
-   Contenedor arrancando en modo debug o con logs excesivos.

### Soluciones rápidas

1.  **Aumentar recursos solicitados**
    -   Ajustar `resources.requests` y `resources.limits`.
2.  **Activar autoscaling**
    -   Configurar el HPA según métricas de CPU o requests/seg.
3.  **Revisar probes**
    -   Asegurar que readiness y liveness no estén rechazando tráfico
        continuamente.
4.  **Verificar logs del pod**
    -   Identificar errores silenciosos o timeouts internos.
5.  **Forzar reschedule**
    -   Mover los pods a nodos con menor uso mediante:

        ``` bash
        kubectl drain <node> --ignore-daemonsets
        ```
6.  **Revisar la imagen del contenedor**
    -   Ver si el build fue creado con parámetros innecesarios (por
        ejemplo, modo dev).
7.  **Probar localmente con k8s port-forward**
    -   Para descartar latencia de networking interno.
8.  **Implementar métricas**
    -   Agregar Prometheus/Grafana o logs estructurados para visualizar
        picos de latencia.

------------------------------------------------------------------------

## Resultado

Estas acciones proporcionan una guía rápida y efectiva para desbloquear
al equipo de desarrollo y DevOps, garantizando continuidad en el avance
del proyecto sin comprometer la calidad técnica.
