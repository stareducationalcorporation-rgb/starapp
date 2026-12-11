# StarApp – Colegio Star

Menú de las web apps de Colegio Star. Página estática (Render) que lee la lista de apps desde Supabase.

- Acceso: "Ingresar con Google" con cuenta @star.edu.pe autorizada.
- Lista de apps: tabla `apps` en Supabase (orden, nombre, descripcion, enlace, activo).
- Quién entra: tabla `acceso_reglas` (grupos o usuarios). Un Apps Script la sincroniza cada hora.
- Cada push a la rama principal actualiza la página en Render.
