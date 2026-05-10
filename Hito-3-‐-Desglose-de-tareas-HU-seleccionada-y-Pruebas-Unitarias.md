# Desglose de tareas para la implementación de la HU_12: Firma Digital
Se expresará a continuación el desglose de tareas que fue utilizado para la implementación de la HU_12:

- Agregar a la base de datos una columna para la autentificación de PIN.

- El modelo tiene que poder:

   - Registrar un PIN autentificador para cada usuario de la página que lo necesite.

   - Comprobar si se ingresó el PIN correcto creado y perteneciente del usuario.

- Tener un front donde se pueda ingresar el código autenticador (PIN) por primera vez para convertirlo en PIN personal.

- Poder recuperar desde el front el PIN y guardarlo en el modelo.

- Implementar el uso del autenticador de PIN donde sea necesario corroborando con el modelo si el PIN ingresado es correcto.

Todas estas tareas se realizaron en orden de arriba hacia abajo, concluyendo con la historia de usuario terminada y funcional.

# Pruebas Unitarias

Para las siguientes pruebas unitarias consideraremos las siguientes dos historias de usuario para los endpoints funcionalmente activos:

- **HU_9:** Carga de documentos personales.

- **HU_12:** Firma Digital.

Con estas dos historias de usuario se desglosarán los siguientes casos de prueba:

- Casos 1 y 2, pertenecientes a la historia de usuario HU_9:

   - **1) Caso de éxito:** Enviar el ID del documento y el PIN correcto (4 dígitos). Esperamos un código 200 (OK).

   - **2) Caso de error:** Enviar el ID del documento y un PIN incorrecto. Esperamos que el sistema retorne un error (probablemente un 400 o 401) con la advertencia de PIN erróneo.

- Casos 3 y 4, pertenecientes a la historia de usuario HU_12: 

   - **3) Caso de éxito:** Enviar el formulario con todos los documentos obligatorios (Cédula, liquidaciones). Esperamos un 200 o 201.

   - **4) Caso de error:** Intentar enviar la solicitud omitiendo un documento crítico (ej. sin la cédula). Esperamos un rechazo (código 400) indicando qué documento falta.

## Resultados de las pruebas
A continuación se demostrarán los resultados de los casos de prueba 
