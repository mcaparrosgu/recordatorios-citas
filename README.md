# Recordatorios de citas

> **Nota sobre esta versión.** Este repositorio es la versión pública de un producto real, desarrollado para una clínica de fisioterapia canina y hoy en entorno de pruebas. Para poder publicarlo se ha creado una copia que no incluye el nombre ni los datos personales de la persona para la que se hizo el programa: sin nombres, cuentas de correo, enlaces a documentos privados ni identificadores de su cuenta de Google. El código y las pruebas son los del proyecto original, salvo esas sustituciones, y el historial de cambios se ha reiniciado.

Sistema de recordatorios automáticos para clientas de fisioterapia canina (WhatsApp con email de seguridad). Funciona con Google Calendar + Sheets + Gmail + Drive, sin servidores externos ni coste.

## Estado

**Funcionando en entorno de pruebas (27/08: ejecución automática confirmada).** Los triggers disparan solos a las 10:00 y 22:00 y el resumen diario llega sin intervención manual. A las 10:00 se prepara la pestaña "WhatsApp" (enlaces `wa.me`) y a las 22:00 se refresca y se envía email de refuerzo a quien no se avisó. Los correos se envían en HTML con el logo de Clínica Canina incrustado. **Descubrimiento:** La clienta usa agenda física, no Google Calendar. El script lee las citas de Calendar. La clienta tiene que meter las citas en Google Calendar. Ver [`docs/GUIA-CUENTA-GOOGLE-CLIENTA.md`](docs/GUIA-CUENTA-GOOGLE-CLIENTA.md).

**Documentos de referencia:**
- [`docs/PREPARAR-REUNION-CLIENTA.md`](docs/PREPARAR-REUNION-CLIENTA.md) — chuleta de la gestora: preparación, guion y configuración completa para la reunión
- [`docs/GUIA-CUENTA-GOOGLE-CLIENTA.md`](docs/GUIA-CUENTA-GOOGLE-CLIENTA.md) — guía completa para crear cuenta de Google de la clienta y configurar todo
- [`docs/HOJA-RUTA-CLIENTA.md`](docs/HOJA-RUTA-CLIENTA.md) — hoja de ruta completa: qué hacer sola, qué necesitas de ella, y la reunión paso a paso
- [`docs/HOJA-CLIENTA-1PAGINA.md`](docs/HOJA-CLIENTA-1PAGINA.md) — resumen de 1 página para que la clienta entienda el sistema

## Qué hace

1. La clienta crea una cita en Google Calendar con el nombre del perro como título (después de anotarla en su agenda física)
2. El script busca al tutor en Google Sheets y prepara la pestaña "WhatsApp" con un enlace `wa.me` por cita (y envía email a las clientas sin teléfono)
3. La clienta toca el nombre del perro → WhatsApp se abre con el mensaje → envía → marca ✅
4. A las 22:00 hace una segunda pasada: refresca la pestaña (respetando ✅), avisa por email a quien no se marcó, y el gestor recibe el resumen

## Características

- Email en **HTML** con logo incrustado (sin emojis con interrogantes)
- Mensaje personalizado: "Hola {nombre}, {perro} tiene cita mañana {dd/mm/aa} a las {hh:mm}h"
- Columna **"Nombre de pila (saludo)"** para saludar bien a nombres compuestos (María José, Juan Carlos…)
- Deduplicación por **ID de evento de Calendar**: dos citas del mismo perro a distintas horas no se anulan
- Log con todos los envíos y errores en la hoja "Log"
- Logo con fondo transparente procesado y subido a Google Drive
- Email de **alerta automática** si el script falla (no hay errores mudos). Si se configura el email de la clienta (`EMAIL_ALERTA_CLIENTA`), ella también recibe un aviso **simple y con pasos** para arreglar lo que dependa de ella
- Resumen diario **siempre** (incluso si no hay citas, para saber que el script vive)
- Configuración centralizada en un bloque `CONFIG` (o Propiedades del script)

## Archivos clave

| Archivo | Qué es |
|---|---|
| `scripts/recordatorios.js` | El script completo (pegar en Apps Script desde la hoja) |
| `scripts/diseno-visual.js` | Formato visual de la hoja (colores pastel, tipografía, bandas por fila). Se pega como segundo archivo en el mismo proyecto de Apps Script y se ejecuta una vez a mano (`aplicarDisenoVisual()`) |
| `tests/test-recordatorios.js` | Pruebas de las funciones puras (ejecutar con `node`) |
| `logo.png` | Logo con fondo transparente para el email |
| `docs/GUIA-CUENTA-GOOGLE-CLIENTA.md` | Guía completa para crear cuenta de Google de la clienta (para principiante) |
| `docs/INSTALACION.md` | Guía paso a paso para instalar |
| `docs/HOJA-RUTA-CLIENTA.md` | Hoja de ruta completa: qué hacer sola, qué necesitas de ella, y la reunión paso a paso |
| `docs/HOJA-CLIENTA-1PAGINA.md` | Resumen de 1 página para que la clienta entienda el sistema |
| `docs/MEMORIA.md` | Síntesis del proyecto en lenguaje claro (qué, por qué y qué se arregló) |
| `docs/TAREAS-PENDIENTES.md` | Checklist completa del proyecto |
| `docs/okf/index.md` | Documentación técnica del proyecto (OKF) |
| `AGENTS.md` | Guía para agentes de código |

## Para empezar

Lee [`docs/INSTALACION.md`](docs/INSTALACION.md) — te lleva de la mano desde cero hasta tener los triggers funcionando.

## Tests

Las funciones puras (normalización, búsqueda de clientes, distancia de edición) tienen pruebas automáticas ejecutables con Node.js, sin necesidad de Apps Script:

```bash
node tests/test-recordatorios.js
```

## Contexto

- **La clienta**: fisioterapeuta canina. Agenda citas en su agenda física y en Google Calendar (para que el sistema las lea).
- **Gestor**: persona que instala y mantiene el sistema. Recibe los resúmenes.
