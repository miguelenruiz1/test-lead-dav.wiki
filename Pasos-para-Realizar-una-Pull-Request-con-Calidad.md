Este documento describe los pasos formales para crear, revisar y aprobar
una **Pull Request (PR)** asegurando la calidad del código dentro del
flujo GitFlow utilizado en el proyecto.

------------------------------------------------------------------------

## 1. Crear la rama adecuada

Según el tipo de cambio:

### **Para funcionalidades nuevas**

    feature/nombre-claro

Rama base: `develop`

### **Para correcciones en staging**

    bugfix/nombre-del-bug

Rama base: `staging`

### **Para correcciones urgentes en producción**

    hotfix/issue-critico

Rama base: `main`

------------------------------------------------------------------------

## 2. Asegurar calidad antes de abrir la PR

Antes de crear la pull request, el desarrollador debe:

-   [ ] Ejecutar las pruebas unitarias\
-   [ ] Asegurarse que el código pasa eslint (si existe)\
-   [ ] Actualizar documentación si aplica\
-   [ ] Confirmar que no hay conflictos con la rama destino\
-   [ ] Hacer rebase para mantener el historial limpio (si corresponde)\
-   [ ] Validar naming de commits\
-   [ ] Probar manualmente la función desarrollada

------------------------------------------------------------------------

## 3. Crear la Pull Request

Al crear la PR, incluir:

### ✔ Título claro

Ejemplo:\
**"Feature: cálculo de descuentos con validación de montos"**

### ✔ Descripción completa

Debe incluir: - Objetivo del cambio\
- HU relacionada\
- Qué se modificó\
- Riesgos\
- Evidencia de pruebas (capturas o comandos ejecutados)

### ✔ Rama destino correcta según GitFlow

  Tipo de rama   Target
  -------------- ----------------------------------
  feature        develop
  bugfix         staging
  hotfix         main (y luego staging y develop)

------------------------------------------------------------------------

## 4. Revisión por pares (Code Review)

El revisor debe verificar:

-   [ ] Código entendible, legible y sin complejidad innecesaria\
-   [ ] Nombres claros de funciones y variables\
-   [ ] Arquitectura respetada\
-   [ ] Sin código muerto ni console.log\
-   [ ] Test unitarios incluidos y pasando\
-   [ ] No rompe integraciones existentes\
-   [ ] Cumple estándares del proyecto

Si algo debe corregirse → marcar "Request changes".

------------------------------------------------------------------------

## 5. Validación técnica por parte del equipo

Antes de aprobar y mergear:

-   [ ] El pipeline CI debe pasar correctamente\
-   [ ] El PR no debe introducir vulnerabilidades\
-   [ ] No debe romper ninguna rama del flujo\
-   [ ] La rama esté actualizada con `develop`, `staging` o `main` según
    corresponda

------------------------------------------------------------------------

## 6. Merge según nuestro GitFlow

### **feature → develop**

Cuando la funcionalidad está lista.

### **bugfix → staging**

Corrección validada en entorno previo a producción.

### **hotfix → main**

El fix se fusiona inmediatamente a producción.

Luego GitFlow exige retropropagación:

-   hotfix → staging\
-   hotfix → develop

------------------------------------------------------------------------

## 7. Post‑Merge

Luego de hacer merge:

-   [ ] Borrar la rama en remoto\
-   [ ] Crear tag si era hotfix\
-   [ ] Avisar al equipo\
-   [ ] Desplegar si corresponde

------------------------------------------------------------------------

## 8. Resultado Esperado

Un PR siguiendo estos pasos garantiza:

-   Código limpio y testeado\
-   Flujo de cambios ordenado\
-   Trazabilidad\
-   Cero conflictos entre ramas\
-   Integraciones seguras\
-   Equipo coordinado

Este es el proceso oficial de Pull Requests dentro del GitFlow definido
para el proyecto.
