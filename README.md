# TP12 – Cambio parcial y eliminación de reservas

## 1. Descripción del proyecto

El proyecto consiste en ampliar la aplicación de reservas de salas mediante la incorporación de dos funcionalidades web:

- **Cambio parcial de estado:** permite modificar únicamente el estado de una reserva existente, sin alterar sus otros campos.
- **Eliminación con confirmación:** permite solicitar la eliminación de una reserva mediante una pantalla de confirmación antes de realizar la operación.

El cambio parcial de estado utiliza el servicio existente de actualización, compartido con la operación PATCH de la API.

La eliminación desde la web reutiliza el servicio existente de eliminación, compartido con la operación DELETE de la API.

Se conserva el funcionamiento heredado del TP11, TP10 y TP09, incluyendo la creación, consulta, edición completa, filtros, ordenamiento, paginación y operaciones de la API.

La aplicación utiliza Node.js, Express, MongoDB Atlas y Mongoose. El sitio web y la API trabajan sobre la misma base de datos.

**Nombre del proyecto:** `tp-12-salas-crud-web-mongodb`

## 2. Versiones utilizadas

| Tecnología | Versión |
|---|---:|
| Node.js | 24.19.0 |
| npm | 11.17.0 |
| Express | 5.2.1 |
| Mongoose | 9.11.2 |
| EJS | 6.0.1 |
| express-ejs-layouts | 2.5.1 |
| Morgan | 1.12.1 |
| ESLint | 10.12.0 |
| @eslint/js | 10.0.1 |
| Prettier | 3.9.10 |

Se conserva el uso de módulos CommonJS. Las versiones de las dependencias se comprobaron con `npm ls --depth=0`.

## 3. MongoDB Atlas y configuración DNS

- **Proveedor:** MongoDB Atlas, nivel Free.
- **Base de datos:** `reservas_salas_u12`.
- **Colección:** `reservas`.
- **Configuración privada:** archivo `.env`.
- **Plantilla de configuración:** `.env.example`.

La conexión se realiza mediante variables de entorno. El archivo `.env` contiene los datos privados de conexión y no debe subirse al repositorio.

Se utiliza una base de datos independiente para el TP12, conservando la configuración de conexión y resolución DNS del proyecto.

La configuración DNS se encuentra en `src/config/base-datos.js`.

No se incluyen en este README contraseñas ni cadenas de conexión privadas.

## 4. Instalación y ejecución

### Instalación

Clonar el repositorio y abrir una terminal dentro de la carpeta del proyecto.

Instalar las dependencias:

```bash
npm ci
```

### Configuración del entorno

Crear un archivo `.env` tomando como referencia `.env.example`.

Completar las siguientes variables:

- `PORT=3000`
- `NODE_ENV=development`
- `MONGODB_URI`: cadena de conexión de MongoDB Atlas correspondiente a la base de datos `reservas_salas_u12`.

El archivo `.env` contiene información privada y no debe subirse al repositorio. Se incluye `.env.example` como plantilla, sin credenciales reales.

### Comprobación y ejecución

Verificar el formato y la calidad del código:

```bash
npm run check
```

Comprobar la conexión con MongoDB Atlas:

```bash
node --env-file=.env scripts/comprobar-conexion.js
```

Iniciar la aplicación:

```bash
node --env-file=.env src/index.js
```

Una vez iniciado el servidor, acceder desde el navegador a:

`http://localhost:3000`

## 5. Capas del proyecto

- **Modelo:** `src/modelos/reserva.js`. Define el esquema de reservas y las reglas del modelo.
- **Servicio:** `src/servicios/reservas.js`. Realiza las operaciones asíncronas sobre MongoDB.
- **Controladores:** `src/controladores/`. Procesan las solicitudes y preparan las respuestas.
- **Middleware:** `src/middleware/`. Valida las solicitudes y gestiona los errores.
- **Rutas:** `src/rutas/`. Define las rutas del sitio y de la API.
- **Aplicación:** `src/app.js`. Configura Express, las vistas, los middlewares y las rutas.
- **Inicio:** `src/index.js`. Establece la conexión con MongoDB e inicia el servidor.

El sitio y la API utilizan la misma base de datos y el mismo servicio asíncrono de reservas.

Los controladores web no realizan operaciones directas sobre MongoDB: reutilizan los métodos existentes del servicio de reservas.

## 6. Campos y reglas de validación

| Campo | Regla |
|---|---|
| `estudiante` | Texto obligatorio y con `trim`. |
| `email` | Texto obligatorio, con `trim` y presencia de `@`. |
| `sala` | `Sala Norte`, `Sala Sur` o `Sala Multimedia`. |
| `fecha` | Texto obligatorio y con `trim`. |
| `turno` | `Mañana`, `Tarde` o `Noche`. |
| `personas` | Número entero entre 1 y 6. |
| `estado` | `pendiente` o `confirmada`; valor predeterminado `pendiente` al crear. |

### Reglas de las solicitudes

- **POST de creación:** recibe los seis campos originales. El cliente no asigna `estado` ni `_id`; la reserva se crea con estado `pendiente`.
- **PUT:** exige los siete campos editables, incluido `estado`. Si falta un campo obligatorio, responde `400`.
- **PATCH:** admite únicamente `personas` y `estado`, y requiere que se envíe al menos uno de ellos. Los campos omitidos conservan su valor.
- **POST de cambio de estado desde la web:** admite exclusivamente un campo `estado`, con valor `pendiente` o `confirmada`.
- **POST de eliminación desde la web:** admite exclusivamente el campo `confirmar`, cuyo valor debe ser `si`.

En las solicitudes de escritura se rechazan los campos desconocidos, `_id`, operadores enviados por el cliente, cuerpos ausentes o de tipo incorrecto y valores no permitidos.

En PUT y PATCH se mantienen las validaciones heredadas de los trabajos anteriores.

En el cambio parcial de estado desde la web se rechazan:

- Estados vacíos o no permitidos.
- Campos adicionales.
- Campos repetidos.
- Cuerpos vacíos.
- Valores que no sean texto.

En la eliminación desde la web se rechazan:

- Confirmaciones ausentes.
- Valores de confirmación distintos de `si`.
- Campos adicionales.
- Campos repetidos.

## 7. Contratos HTTP

Base de la API:

```text
http://localhost:3000/api/reservas
```

### Operaciones de la API

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/reservas` | Listado de reservas. |
| GET | `/api/reservas/:id` | Consulta individual. |
| POST | `/api/reservas` | Creación de una reserva. |
| PUT | `/api/reservas/:id` | Reemplazo completo. |
| PATCH | `/api/reservas/:id` | Actualización parcial. |
| DELETE | `/api/reservas/:id` | Eliminación física. |

Se conservan los contratos y validaciones heredados de los trabajos anteriores.

### Actualización parcial mediante la API

**PATCH /api/reservas/:id**

Permite modificar `personas` o `estado`.

Ejemplo de actualización del estado:

```json
{
  "estado": "confirmada"
}
```

Responde `200 OK` con el recurso actualizado.

Se mantienen las validaciones anteriores para los campos permitidos.

### Eliminación mediante la API

**DELETE /api/reservas/:id**

Realiza la eliminación física de la reserva.

- `204 No Content`: eliminación correcta.
- `400 Bad Request`: identificador inválido.
- `404 Not Found`: reserva inexistente.

### Cambio parcial de estado desde la web

La aplicación permite cambiar únicamente el estado de una reserva existente mediante un formulario.

- **GET `/reservas/:id/estado`**: busca la reserva y muestra el formulario con el estado actual seleccionado.
- **POST `/reservas/:id/estado`**: recibe exclusivamente el campo `estado`, valida el valor y llama al método `actualizar` del servicio existente.

El formulario permite seleccionar:

- `pendiente`
- `confirmada`

La operación modifica solamente el estado y conserva los otros seis campos de la reserva y su identificador.

Si la actualización es correcta, responde con una redirección **303 See Other** hacia `/reservas/:id`.

Si los datos son inválidos, responde con HTML **400 Bad Request**, mostrando el formulario y el mensaje de error.

El contexto del formulario se conserva para poder mostrar nuevamente el identificador y los valores correspondientes ante errores de validación.

La opción **Cancelar** vuelve al detalle sin guardar modificaciones.

### Eliminación con confirmación desde la web

La aplicación incorpora una pantalla de confirmación antes de eliminar una reserva.

- **GET `/reservas/:id/eliminar`**: busca la reserva y muestra una pantalla con sus datos y una advertencia sobre la eliminación permanente.
- **POST `/reservas/:id/eliminar`**: requiere exclusivamente el campo `confirmar` con valor `si` y llama al método `eliminar` del servicio existente.

La pantalla de confirmación muestra:

- Identificador de la reserva.
- Estudiante.
- Sala.
- Fecha.
- Turno.
- Advertencia de que la eliminación es permanente.

La opción **Cancelar** vuelve al detalle de la reserva sin modificar los datos.

Si la eliminación es correcta, responde con una redirección **303 See Other** hacia `/reservas`.

Si la reserva no existe, responde **404 Not Found**.

Si la confirmación está ausente, es incorrecta o contiene campos adicionales, responde **400 Bad Request** y conserva la reserva.

La operación realiza una eliminación física y no utiliza eliminación lógica.

### Respuestas de error

- `400`: parámetros, identificadores o datos inválidos.
- `404`: reserva inexistente.
- `500`: error inesperado con un mensaje seguro.

## 8. Solicitudes y pruebas realizadas

Se realizaron pruebas desde el navegador y Postman para verificar las nuevas funcionalidades y conservar el funcionamiento heredado.

### Pruebas de cambio parcial de estado desde la web

- Se comprobó que el formulario muestra el estado actual de la reserva.
- Se realizó un cambio válido de estado y se obtuvo una redirección `303`.
- Se verificó mediante GET de la API que el nuevo estado quedó almacenado.
- Se enviaron estados inválidos y se obtuvo `400`.
- Se enviaron formularios vacíos y se obtuvo `400`.
- Se enviaron campos adicionales y se obtuvo `400`.
- Se enviaron campos repetidos y se obtuvo `400`.
- Se verificó mediante GET que los intentos inválidos no modificaron la reserva.
- Se comprobó que la opción Cancelar no guarda cambios.

### Pruebas de eliminación con confirmación desde la web

- Se abrió la pantalla de confirmación y se verificó que mostrara los datos de la reserva.
- Se comprobó que la opción Cancelar no eliminara la reserva.
- Se enviaron solicitudes sin confirmación y se obtuvo `400`.
- Se enviaron confirmaciones incorrectas y se obtuvo `400`.
- Se enviaron campos adicionales y se obtuvo `400`.
- Se verificó que los intentos rechazados no eliminaran la reserva.
- Se realizó una eliminación válida y se obtuvo `303`.
- Se comprobó mediante GET que la reserva eliminada respondiera `404`.
- Se intentó eliminar nuevamente la misma reserva y se obtuvo `404`.

### Pruebas de eliminación mediante la API

- Se eliminó una reserva mediante DELETE y se obtuvo `204 No Content`.
- Se repitió la solicitud y se obtuvo `404 Not Found`.

### Pruebas de identificadores

- Se consultó una ruta con un identificador inválido y se obtuvo `400`.
- Se consultó una ruta con un identificador válido, pero inexistente, y se obtuvo `404`.

### Prueba de formulario de confirmación abierto

- Se abrió la pantalla de confirmación de una reserva.
- Se eliminó esa misma reserva mediante DELETE desde la API.
- Se envió el formulario de confirmación que había quedado abierto.
- La aplicación respondió `404 Not Found`.
- Se comprobó que la reserva no se recreó.

### Verificación del funcionamiento heredado

- Se comprobó que el listado mostrara las reservas existentes y no incluyera las eliminadas.
- Se verificó que el formulario de edición completa continuara precargando los siete campos.
- Se modificó la cantidad de personas mediante la edición completa y se comprobó que los otros campos permanecieran intactos.
- Se reinició el servidor y se verificó que los datos persistieran en MongoDB Atlas.
- Se ejecutó `npm run check` y se comprobó que Prettier y ESLint finalizaran sin errores.

Las pruebas se documentaron mediante capturas de pantalla almacenadas en la carpeta `evidencias`.

## 9. Persistencia de datos

La aplicación utiliza MongoDB Atlas para almacenar las reservas de manera persistente.

Se realizaron las siguientes comprobaciones:

- Creación de reservas desde el formulario web.
- Actualización parcial del estado desde la web.
- Eliminación desde la web y desde la API.
- Verificación de que las reservas eliminadas no vuelven a aparecer.
- Comprobación de que los cambios permanecen almacenados después de reiniciar el servidor.

Las pruebas confirmaron que la información permanece almacenada en MongoDB Atlas después de reiniciar la aplicación.

## 10. Evidencias

En la carpeta `evidencias` se incluyen capturas de pantalla que documentan las pruebas realizadas durante el desarrollo del TP12.

Las evidencias muestran:

- Cambio de estado correcto desde la web.
- Actualización del estado verificada mediante GET de la API.
- Rechazo de estados inválidos.
- Rechazo de formularios vacíos, campos adicionales y campos repetidos.
- Cancelación del cambio de estado sin modificar la reserva.
- Pantalla de confirmación de eliminación.
- Cancelación de la eliminación sin borrar la reserva.
- Rechazo de confirmaciones ausentes e incorrectas.
- Rechazo de campos adicionales al eliminar.
- Redirección `303` después de una eliminación válida.
- Respuesta `404` al consultar o eliminar nuevamente una reserva inexistente.
- Eliminación mediante DELETE de la API con respuesta `204`.
- Comprobación de que un formulario abierto no permite eliminar una reserva ya eliminada.
- Verificación de la persistencia después de reiniciar el servidor.
- Funcionamiento de la edición completa heredada del TP11.
- Ejecución de `npm run check` sin errores.