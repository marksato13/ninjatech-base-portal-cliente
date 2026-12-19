# Tipo C · Portal de cliente y autoservicio

Repositorio **base** de NinjaTech. Se clona para arrancar un proyecto de cliente
de este tipo, en vez de empezar de cero.

**Finalidad:** Usuarios externos autenticados que consultan lo suyo, descargan documentos o pagan. Soporte, banca, educacion, comercio.

---

## Cuando NO usar esto

Si nadie inicia sesion es tipo A o B. Si quien entra es personal interno de UNA empresa, es tipo D y conviene conectarlo al directorio corporativo.

El arbol de decision completo, para clasificar lo que pide un cliente en treinta
segundos:
https://github.com/marksato13/ninjatech-arquitectura/blob/main/02-ARQUITECTURAS/README.md

---

## Arquitectura

Monolito modular + API + BFF. Un solo despliegue, dividido por dominios dentro. El backend para el frontend arma lo que cada pantalla necesita, en vez de que el navegador haga seis llamadas.

| | |
|---|---|
| **Stack** | FastAPI modular (núcleo de Ninja Tech, decisión T-11 del 19 dic 2026). Next.js. JWT de vida corta con refresco. |
| **Base de datos** | PostgreSQL con seguridad a nivel de fila. |

Detalle completo del tipo C:
https://github.com/marksato13/ninjatech-arquitectura/blob/main/02-ARQUITECTURAS/

---

## Reglas de oro

- Lo que decide si esto funciona es el AISLAMIENTO entre clientes. Todo lo demas es secundario.
- Datos de otro cliente devuelven 404, no 403. Un 403 confirma que ese registro existe.
- Sin capacitacion previa: un cliente externo no recibe formacion. Si hay que explicarlo por telefono, esta mal disenado.

---

## Extras propios de este tipo

| Extra | Por que |
|---|---|
| **Seguridad a nivel de fila** | Para que un error de codigo no se convierta en fuga de datos entre clientes. |
| **Flujos paso a paso** | Asistentes guiados. Un cliente externo no recibe capacitacion. |
| **Auditoria de mutaciones** | Quien hizo que y cuando. Es lo que permite reconstruir que paso. |

---

## Estructura

Cada carpeta lleva su propio `LEEME.md` explicando que va dentro.

```
features/auth                Inicio de sesion, recuperacion de clave, sesion y refresco.
features/perfil              Datos del cliente y sus contactos.
features/documentos          Descarga con enlaces firmados y temporales. Nunca una URL publica adivinable.
features/pagos               Estado de pagos y comprobantes.
features/tickets             Solicitudes de soporte y su seguimiento.
middleware                   rbac.ts: rol Y pertenencia en una sola puerta. Toda ruta protegida pasa por aqui.
services/api                 Capa de API aislada. Un archivo por dominio. Nunca una llamada HTTP dentro de un boton.
schemas                      Validacion compartida. En el frontend por experiencia, en el backend por seguridad. Las dos, siempre.
store                        Usuario conectado y su rol. Los datos del servidor van a la capa de consultas, no aqui.
componentes/ui               Atomos y moleculas, con estados explicitos: pagado, pendiente, enviado, rechazado. Con color Y con texto.
utils                        Moneda en enteros de centimos, fechas en UTC, validacion de RUC y DNI.

docs/                        Arquitectura, base de datos e instalacion
tests/                       Unitarias, integracion y extremo a extremo
.github/workflows/           CI
```

---

## Lo que lleva esto sin excepcion

Sea cual sea el tipo, aplican las capas base y la ingenieria transversal:

| | |
|---|---|
| Capas base | https://github.com/marksato13/ninjatech-arquitectura/blob/main/03-CAPAS-BASE.md |
| Ingenieria transversal | https://github.com/marksato13/ninjatech-arquitectura/blob/main/04-INGENIERIA-TRANSVERSAL.md |
| Estandares y sus fuentes | https://github.com/marksato13/ninjatech-arquitectura/blob/main/01-ESTANDARES.md |

Tres que se olvidan siempre y cuestan caro:

- **Estados vacio, cargando y error** en toda vista que muestre datos. Disenar
  solo el caso ideal lleno de datos produce una pantalla que se ve bien en
  captura y falla el primer dia real.
- **El dinero nunca en coma flotante.** DECIMAL exacto o centimos enteros.
- **Las fechas en UTC** en la base, convertidas a America/Lima solo al mostrar.

---

## Estado

**Base recien creada.** Estructura y documentacion, sin codigo todavia.

El sistema de diseno compartido (tokens y componentes) vive en la Forja:
https://github.com/marksato13/ninjatech-forja