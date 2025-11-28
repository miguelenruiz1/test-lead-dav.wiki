# Proceso de Desarrollo

## TDD
1. Se escribe la prueba.
2. Se ejecuta y falla.
3. Se implementa la función.
4. La prueba pasa.
5. Se refactoriza.

## GitFlow utilizado
- feature/* → develop
- develop → staging
- staging → main
- bugfix/* → staging → develop
- hotfix/* → main → staging → develop

Cada merge se realiza mediante Pull Request usando el template documentado.
