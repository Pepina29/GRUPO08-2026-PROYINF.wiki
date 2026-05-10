# Tareas para la implementación de la HU_12: Firma Digital
- Agregar a la base de datos una columna para la autentificación de PIN.
- El modelo tiene que poder:
   - Registrar un PIN autentificador para cada usuario de la página que lo necesite.
   - Comprobar si se ingresó el PIN correcto creado y perteneciente del usuario.
- Tener un front donde se pueda ingresar el código autenticador (PIN) por primera vez para convertirlo en PIN personal.
- Poder recuperar desde el front el PIN y guardarlo en el modelo.
- Implementar el uso del autenticador de PIN donde sea necesario corroborando con el modelo si el PIN ingresado es correcto.

# Pruebas Unitarias

Para las siguientes pruebas unitarias consideraremos las historias de usuario para los endpoints funcionalmente activos:
- HU_9: Carga de documentos personales.
- HU_12: Firma Digital.
