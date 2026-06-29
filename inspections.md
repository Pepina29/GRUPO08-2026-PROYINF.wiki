# Inspección de Código con SonarQube

## Descripción general

Para la inspección de código se utilizó **SonarQube/SonarCloud** sobre una sección relevante del proyecto. Entre los resultados obtenidos se seleccionaron dos *quality issues* considerados importantes, ya que ambos afectan aspectos relevantes del sistema: el primero se relaciona con la **confiabilidad y rendimiento** del código, mientras que el segundo está asociado a la **seguridad** en el manejo de datos ingresados por el usuario.

Si bien SonarQube detectó otros problemas menores relacionados con tipos de datos, retornos de funciones o estilo de código, se decidió priorizar estos dos issues porque tienen un impacto más directo sobre la calidad general del software.

---

## Quality Issue 1: Expresión regular con posible bajo rendimiento

### Screenshot del issue

> Insertar aquí el screenshot correspondiente al issue de la expresión regular.
![Issue expresión regular](./issue-regex-backtracking.png)
<img width="1600" height="945" alt="Imagen pegada" src="https://github.com/user-attachments/assets/76b72596-ea72-4a35-afde-3c1511195226" />
### Descripción del problema

El primer issue detectado corresponde a la regla **typescript:S8786**, donde SonarQube recomienda simplificar una expresión regular para reducir su tiempo de ejecución, ya que puede presentar un comportamiento **super-lineal debido a backtracking**.

Este problema aparece en la línea donde se formatea el RUT del usuario:

```ts
const numeroFormateado = numero.replace(/\B(?=(\d{3})+(?!\d))/g, '.');
```

Esta expresión regular se utiliza para insertar puntos cada tres dígitos en el número del RUT. Aunque funcionalmente cumple su objetivo, SonarQube advierte que algunas expresiones regulares pueden provocar un tiempo de ejecución no lineal cuando el motor intenta múltiples caminos posibles para encontrar coincidencias. Esto puede afectar el rendimiento si se procesan entradas grandes o inesperadas.

Aunque el RUT normalmente tiene una longitud limitada, se considera un issue relevante porque afecta una función relacionada con el procesamiento de datos del usuario. Además, al estar clasificado como **Major**, conviene corregirlo para evitar mantener una expresión regular potencialmente ineficiente.

### Severidad

SonarQube clasifica este issue como:

| Categoría | Valor |
|---|---|
| Tipo | Code Smell |
| Severidad | Major |
| Calidad afectada | Reliability |
| Impacto | Medium |
| Esfuerzo estimado | 20 minutos |
| Regla | typescript:S8786 |

### Recomendación de SonarQube

SonarQube recomienda reducir el backtracking de la expresión regular. Entre las estrategias sugeridas se encuentran:

- Limitar repeticiones dentro del patrón.
- Evitar ambigüedades en las expresiones regulares.
- Usar expresiones más acotadas.
- Reemplazar la lógica por una implementación que no dependa de una expresión regular compleja.

### Cómo será abordado

Esta recomendación será considerada. Para corregir el problema, se reemplazará la expresión regular por una lógica más explícita y controlada para formatear el RUT. En vez de usar un patrón con *lookahead* y repetición, se puede separar el número del RUT desde derecha a izquierda en grupos de tres dígitos y luego unirlos con puntos.

De esta forma, se mantiene el mismo resultado visual, pero se evita el posible problema de rendimiento indicado por SonarQube.

Una posible solución sería:

```ts
const formatearNumeroRut = (numero: string) => {
  const partes = [];

  for (let i = numero.length; i > 0; i -= 3) {
    const inicio = Math.max(i - 3, 0);
    partes.unshift(numero.slice(inicio, i));
  }

  return partes.join('.');
};
```

Luego, el código quedaría de forma más simple:

```ts
const numeroFormateado = formatearNumeroRut(numero);
return `${numeroFormateado}-${dv}`;
```

Con esta modificación se aborda directamente la recomendación de SonarQube, ya que se elimina la expresión regular que podía generar backtracking innecesario.

---

## Quality Issue 2: Registro de datos controlados por el usuario

### Screenshot del issue

> Insertar aquí el screenshot correspondiente al issue de los logs con datos del usuario.

![Issue logging datos usuario](./issue-user-controlled-logging.png)

### Descripción del problema

El segundo issue detectado corresponde a la regla **jssecurity:S5145**, donde SonarQube advierte que no se deben registrar directamente datos controlados por el usuario en los logs del sistema.

El problema aparece en el archivo `AuthCodeController.js`, específicamente en la línea:

```js
console.log("BODY RECIBIDO:", req.body);
```

Este código imprime el contenido completo de `req.body`, el cual puede contener datos enviados por el usuario. En el contexto del proyecto, este controlador está relacionado con la autenticación mediante código, por lo que podría exponer información sensible, como códigos de verificación, RUT u otros datos personales.

SonarQube indica que registrar directamente datos controlados por el usuario puede generar riesgos de seguridad, como **log injection**. Esto ocurre cuando un atacante logra insertar contenido malicioso o manipulado en los logs, dificultando el seguimiento real de eventos del sistema o generando registros falsos.

Aunque la severidad indicada por SonarQube es baja, se considera un issue importante porque está asociado a seguridad y aparece en una sección sensible del sistema. Por esta razón, fue priorizado sobre otros problemas menores detectados por SonarQube.

### Severidad

SonarQube clasifica este issue como:

| Categoría | Valor |
|---|---|
| Tipo | Vulnerability |
| Severidad | Minor |
| Calidad afectada | Security |
| Impacto | Low |
| Esfuerzo estimado | 30 minutos |
| Regla | jssecurity:S5145 |

### Recomendación de SonarQube

SonarQube recomienda evitar construir logs usando directamente datos no confiables o controlados por el usuario. Para JavaScript, la herramienta propone registrar objetos estructurados en vez de concatenar strings, o bien sanitizar los datos eliminando caracteres problemáticos como saltos de línea.

También sugiere que, cuando sea posible, se restrinja el contenido que se registra, evitando guardar información sensible o innecesaria.

### Cómo será abordado

Esta recomendación será considerada. En este caso, la mejor solución para el proyecto es **eliminar el log completo de `req.body`**, ya que fue utilizado principalmente para depuración durante el desarrollo y no es necesario para el funcionamiento final del sistema.

El código actual:

```js
console.log("BODY RECIBIDO:", req.body);
```

será eliminado o reemplazado por un mensaje más general que no exponga datos sensibles:

```js
console.log("Solicitud de verificación recibida");
```

En caso de que sea necesario mantener información para depuración, se registrarán solo datos controlados y no sensibles. Por ejemplo:

```js
console.log({
  message: "Solicitud de verificación recibida",
  hasCode: Boolean(req.body?.code),
  time: new Date()
});
```

De esta forma, se sigue la recomendación de SonarQube de usar logs más estructurados y evitar exponer directamente contenido enviado por el usuario. Además, se reduce el riesgo de que datos sensibles terminen almacenados en los registros del sistema.

---

## Recomendaciones consideradas y no consideradas

Las recomendaciones de SonarQube asociadas a estos dos issues serán consideradas en la mejora del código, ya que ambas apuntan a problemas relevantes del sistema.

En el primer caso, se considerará la recomendación de simplificar la expresión regular. La solución será reemplazar el uso de la expresión regular por una función manual de formateo del RUT. Esto permite mantener la funcionalidad actual, pero con una implementación más segura en términos de rendimiento.

En el segundo caso, también se considerará la recomendación de evitar logs con datos controlados por el usuario. La solución será eliminar el `console.log` que imprime el cuerpo completo de la solicitud y, si se requiere mantener trazabilidad, registrar únicamente mensajes generales o datos no sensibles mediante objetos estructurados.

Por otro lado, algunos issues menores detectados por SonarQube, como advertencias de tipos de datos, retornos de funciones o recomendaciones de estilo, no serán abordados de forma prioritaria en esta etapa. Estos no se descartan completamente, pero se consideran mejoras secundarias, ya que no afectan directamente la seguridad ni el rendimiento del sistema.

En resumen, se decidió priorizar las recomendaciones que tienen mayor impacto en la calidad del proyecto. La primera mejora apunta a aumentar la confiabilidad del código evitando expresiones regulares potencialmente ineficientes, mientras que la segunda busca mejorar la seguridad eliminando el registro de información enviada por el usuario.

---

## Conclusión

La inspección realizada con SonarQube permitió identificar problemas relevantes dentro del proyecto. Los dos issues seleccionados fueron considerados importantes porque se relacionan con aspectos críticos de calidad: rendimiento, confiabilidad y seguridad.

El primer issue será corregido reemplazando una expresión regular potencialmente ineficiente por una función manual de formateo del RUT. El segundo issue será corregido eliminando o restringiendo los logs que imprimen información enviada por el usuario.

Estas mejoras permiten reducir riesgos en el sistema, mejorar la calidad del código y dejar registro de decisiones técnicas tomadas a partir de las recomendaciones entregadas por SonarQube.