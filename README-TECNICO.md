# BilleScore para técnicos

Cómo está hecha la app, cómo protege los datos y cómo se calcula cada nota. Si solo querés usarla, andá al [README principal](README.md).

## Resumen

| Parte | Tecnología |
|---|---|
| App | PWA estática en JavaScript, sin framework |
| Alojamiento | GitHub Pages |
| Android | Trusted Web Activity (`com.billescore.app`), en preparación para Google Play |
| Inicio de sesión | Firebase Authentication, solo con Google |
| Datos del usuario | Cloud Firestore (Santiago de Chile), cifrados en el dispositivo |
| Noticias y alertas | GitHub Actions, cada 6 horas |
| PDF | jsPDF, generado en el dispositivo |
| Estadísticas | GoatCounter |

No hay servidor propio: todo corre en el dispositivo, salvo el inicio de sesión, la base de datos, las estadísticas y el robot de noticias.

```mermaid
flowchart LR
  G[Google Noticias] --> R[Robot en GitHub Actions]
  R --> N[news.json]
  D[data.json: notas y fuentes] --> A[App en el dispositivo]
  N --> A
  A -->|inicio de sesión| F[Firebase Auth]
  A -->|datos ya cifrados| B[(Firestore)]
```

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La app completa |
| `data.json` | Billeteras, puntajes, motivos, fuentes e historial de cambios |
| `news.json` | Noticias y alertas. Lo escribe el robot |
| `boveda.js` | Cifrado y sincronización |
| `nube.js` | Conexión con Firebase |
| `sw.js` | Funcionamiento sin conexión y avisos |
| `scripts/noticias.mjs` | Robot de noticias, sin dependencias |
| `version.json` | Versión publicada, para que la app se actualice sola |

El código publicado está compactado.

## Cómo se calcula la nota

La nota es el promedio ponderado de seis categorías, de 0 a 100:

| Categoría | Peso | Cómo se mide |
|---|---|---|
| Acceso y autenticación | 25 % | Segundo factor, biometría y recuperación, según documentación pública |
| Historial de incidentes | 20 % | Incidentes publicados y respuesta de la empresa |
| Regulación | 15 % | Licencia y protección de los fondos |
| Privacidad de la app | 15 % | Rastreadores y permisos de la app de Android, según Exodus Privacy |
| Recuperación y soporte | 15 % | Canales oficiales, bloqueo y reclamos |
| Seguridad web | 10 % | Puntaje de Mozilla Observatory |

**Privacidad de la app** parte de 100:

- −4 por cada rastreador.
- −5 por cada permiso sensible: contactos, micrófono, ubicación precisa o número de teléfono.
- −15 si puede dibujar sobre otras apps (`SYSTEM_ALERT_WINDOW`).
- −10 si puede ver todas las apps instaladas.
- +5 si usa `HIDE_OVERLAY_WINDOWS`.

**Si falta un dato**, la categoría no suma ni resta y la app avisa que falta un dato. Con menos del 70 %, la billetera va al final del ranking.

**Límites:** solo usamos información pública. No escaneamos servidores, no interceptamos tráfico ni probamos accesos. Las categorías sin fórmula tienen un componente de criterio, explicado en cada ficha.

## Cifrado de los datos

Los datos se cifran en el dispositivo con **AES-256-GCM** (Web Crypto) antes de enviarse. Cada cifrado usa un IV aleatorio y queda ligado al usuario.

| | Solo Google (inicial) | Con clave personal (opcional) |
|---|---|---|
| Dónde está la llave | En Firestore, separada de los datos. Las reglas la entregan solo a su dueño | Solo existe envuelta con la clave del usuario y con su código de recuperación |
| Derivación | No aplica | PBKDF2-SHA-256, 600.000 iteraciones |
| ¿BilleScore podría abrir los datos? | **Técnicamente sí**, porque administra la base | **No** |
| Si se olvida la clave | No aplica | Se entra con el código de recuperación (140 bits). Sin ninguno de los dos, los datos se pierden |

- Al poner una clave personal se genera una llave nueva, se cifra todo otra vez y se borra la anterior.
- En el dispositivo, la llave se guarda como `CryptoKey` no exportable en IndexedDB.
- Las reglas de Firestore validan dueño, formato, tamaño y número de revisión en cada escritura.
- Entre dispositivos, gana el cambio más reciente de cada sección.
- **Las capturas de pantalla de un reclamo nunca se suben.**

## Verificador de mensajes

Funciona con reglas locales: pedidos de claves, apps de acceso remoto, urgencia, transferencias y enlaces sospechosos. El texto no sale del dispositivo. Un resultado de riesgo bajo no garantiza que el mensaje sea seguro.

## Robot de noticias

1. Lee Google Noticias por billetera y país.
2. Filtra por riesgo y descarta promociones y notas repetidas.
3. Crea una alerta cuando al menos **3 medios distintos** informan el mismo tipo de problema en una billetera en 7 días.

Las alertas automáticas no cambian la nota y se marcan como no verificadas.

## Seguridad de la app

- Content Security Policy con lista de orígenes permitidos. Todavía admite scripts en línea (`unsafe-inline`), porque la app es un solo archivo.
- Las claves de Firebase que aparecen en el código son **públicas por diseño**: identifican el proyecto, no dan acceso. El acceso lo controlan las reglas.
- La rama principal está protegida contra borrado y reescritura.

## ¿Encontraste una falla?

Escribí a **soportebillescore@gmail.com** con los pasos para reproducirla. No la publiques antes de que podamos corregirla y no uses datos de otras personas.

¿Una nota te parece equivocada? Mandanos la fuente pública y la revisamos.

---

© 2026 BilleScore. Todos los derechos reservados. Este código no es libre: ver [LICENSE.md](LICENSE.md).
