# Cambios realizados en el proyecto "Sign up"

## Problema detectado
El formulario de "Crear una cuenta" en `Sign up.html` causaba un error HTTP 405 porque intentaba enviar datos a `crear.html`, pero los archivos HTML estáticos no pueden recibir datos de formularios (esto requiere un backend).

## Solución aplicada
- Se eliminó el formulario que enviaba datos a `crear.html`.
- Se dejó solo el enlace `<a href="crear.html" class="btn-crear-cuenta">Crear una cuenta</a>` para navegar correctamente a la página de creación de cuenta sin errores.
- Se recomendó que, si se desea procesar datos de formularios, se debe implementar un backend (por ejemplo, PHP, Node.js, etc.).

## Archivos modificados
- `Sign up.html`:  
  - Se eliminó el formulario que usaba `method="get"` y `action="crear.html"`.
  - Se mantuvo el enlace para navegar a la página de creación de cuenta.

## Archivos sugeridos
- `crear.html`:  
  - Se recomienda crear un formulario similar al de inicio de sesión para registrar nuevos usuarios, pero este formulario no funcionará sin un backend.

## Notas adicionales
- Si solo se necesita navegar entre páginas, usar enlaces `<a>` es suficiente.
- Para funcionalidad de registro/inicio de sesión real, se requiere programación del lado del servidor.

