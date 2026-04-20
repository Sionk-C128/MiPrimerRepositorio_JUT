# 7. Investigación sobre colaboración en equipo con Git y GitHub

## ¿Qué es un repositorio remoto y en qué se diferencia de uno local?

El repositorio local está en el propio ordenador, y es donde se hacen cambios, commits, pruebas, etc.  

El repositorio remoto está alojado en internet (GitHub), sirviendo para compartir el código con otras personas y mantener una copia centralizada.  

La diferencia clave es que el local es privado y de trabajo individual; el remoto permite colaboración y sincronización.

---

## ¿Qué es un "fork" en GitHub y cómo se usa en proyectos colaborativos?

Un fork es una copia de un repositorio de otra persona en tu propia cuenta de GitHub.  

Sirve en proyectos colaborativos para modificar el proyecto sin afectar el original y luego proponer tus cambios al repositorio original.

---

## ¿Qué es un "pull request" (PR) y cuál es su propósito?

Un Pull Request es una solicitud para que tus cambios se integren en otro repositorio o rama.  

Su propósito es revisar código, discutir cambios y comprobarlos antes de integrarlos.

### Flujo típico:
- Creas una rama  
- Haces commits  
- Subes la rama al repositorio remoto  
- Abres un PR  
- Otros revisan el código  
- Se hacen cambios si es necesario  
- Se aprueba y se hace merge  

---

## ¿Qué son los "issues" y los "proyectos" en GitHub?

**Issues:**  
Son tareas, errores o ideas. Sirven para reportar errores, proponer mejoras y organizar el trabajo.  

**Projects:**  
Son tableros para organizar issues. Sirven para gestionar el progreso del proyecto (pendiente, en proceso, terminado).

---

## Importancia de las ramas en un entorno colaborativo

Las ramas permiten trabajar en paralelo sin romper el código principal.  

Son importantes porque:
- Permiten desarrollo simultáneo  
- Facilitan pruebas antes de integrar  

### Organización típica en proyectos grandes:
- **main:** código estable listo para producción  
- **dev:** integración de nuevas funcionalidades  
- **feature/***: ramas para desarrollar una funcionalidad específica  
- **hotfix/***: arreglos urgentes sobre producción  