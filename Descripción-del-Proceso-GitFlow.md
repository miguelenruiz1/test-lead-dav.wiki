Este documento describe el flujo de trabajo GitFlow utilizado en el
proyecto, basado en el diagrama proporcionado y en la metodología formal
de GitFlow adaptada al flujo solicitado.

------------------------------------------------------------------------

## 1. Ramas Principales

### **main**

-   Contiene el código que está actualmente en producción.
-   Solo recibe cambios provenientes de:
    -   `staging` (versiones listas para producción)
    -   `hotfix/*` (correcciones urgentes)

### **develop**

-   Rama donde se integra el trabajo que está en desarrollo activo.
-   Recibe cambios desde:
    -   `feature/*`
    -   `bugfix/*`
    -   `hotfix/*` (retropropagación después de corregir producción)
    -   `release/*` 

------------------------------------------------------------------------

## 2. Ramas Secundarias

### **feature/**\*

-   Se crean desde `develop`.
-   Aquí se desarrollan funcionalidades nuevas.
-   Al finalizar, se hace *merge* a `develop`.

------------------------------------------------------------------------

### **staging**

-   Rama intermedia que actúa como entorno previo a producción.
-   Recibe cambios desde:
    -   `develop`
    -   `bugfix/*`
    -   `hotfix/*`
-   Desde esta rama, cuando todo está validado, se hace *merge* hacia
    `main`.

------------------------------------------------------------------------

### **bugfix/**\*

-   Se crean desde `staging`.
-   Se utilizan para corregir errores encontrados durante pruebas
    previas a producción.
-   Una vez corregido:
    -   Se integran nuevamente a `staging`.
    -   También se retropropagan a `develop`.

------------------------------------------------------------------------

### **hotfix/**\*

-   Se crean desde la rama `main`.
-   Se utilizan únicamente para corregir errores críticos en producción.
-   Cuando termina el fix:
    1.  Se mezcla con `main` para corregir producción.
    2.  Se mezcla con `staging` para mantener el entorno consistente.
    3.  Se mezcla con `develop` para retropropagar los cambios al
        desarrollo.

------------------------------------------------------------------------

## 3. Flujo Completo Resumido

1.  **feature → develop**\
    Para nuevas funcionalidades.

2.  **develop → staging**\
    Para pruebas en entorno previo a producción.

3.  **staging → main**\
    Para liberar una versión estable.

4.  **bugfix → staging → develop**\
    Correcciones en entorno de pruebas.

5.  **hotfix → main → staging → develop**\
    Corrección urgente en producción con retropropagación total.

------------------------------------------------------------------------

## 4. Beneficios del Flujo

-   Claridad absoluta sobre en qué estado se encuentra cada cambio.
-   Separación total entre desarrollo, pruebas y producción.
-   Retropropagación evita inconsistencias entre ramas.
-   Manejo ordenado de funcionalidades, bugs y emergencias.

------------------------------------------------------------------------




flujo:

-   **Feature → Develop → Staging → Main**\
-   **Bugfix desde Staging → Staging + Develop**\
-   **Hotfix desde Main → Main + Staging + Develop**

Esto permite visualizar claramente cómo se mueve el código entre
entornos y ramas.



<img width="361" height="261" alt="Diagrama sin título drawio (1)" src="https://github.com/user-attachments/assets/354d6268-1d54-48cb-a135-37d2db1c17e4" />
