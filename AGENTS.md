# portfolio-platform

## Contexto de trabajo

Si existe un workspace con AGENTS.md en los directorios padre, leerlo explícitamente antes de editar y seguir sus referencias. Una raíz Git anidada puede impedir la herencia automática. Fuera de ese entorno, este archivo y el README deben ser suficientes para trabajar.

## Alcance y fuentes

- Repositorio de documentación de arquitectura; no contiene el runtime del producto.
- README presenta el producto, sus funcionalidades y los repositorios; docs/architecture desarrolla componentes, flujos e infraestructura.
- diagrams/ contiene las fuentes JSON de Archify (una por idioma) y sus SVG claro y oscuro en diagrams/rendered/.
- Confirmar contratos en los repositorios de implementación antes de cambiar relaciones.
- Conservar nombres de componentes y límites de ownership coherentes con código.

## Edición y verificación

- Mantener alineadas las versiones inglés/español de documentación técnica.
- Verificar enlaces Markdown locales después de mover o renombrar archivos.
- Mantener alineadas las dos fuentes JSON y regenerar los cuatro SVG con Archify cuando cambie un componente o una relación (comandos en diagrams/README).
- No regenerar diagramas por una edición de texto que no modifica su contenido.
- No hay build/test de aplicación: verificar enlaces y el render de los SVG en GitHub.

## Restricciones

- No añadir handlers, servicios, infraestructura desplegable ni copias de código de otros repos.
- Referenciar fuentes técnicas actuales sin duplicar sus README.
- Distinguir componentes lógicos e implementaciones intercambiables de una misma API.
- No inferir despliegues o comportamiento productivo a partir de un diagrama.
- Mantener el repo utilizable sin acceso a documentación de un workspace personal.
