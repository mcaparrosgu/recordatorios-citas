---
type: Checklist
title: Tareas pendientes — Puesta en producción
description: Todo lo que falta para que la automatización funcione en la cuenta de la clienta
tags: [checklist, pendiente, despliegue]
generated:
  by: opencode
  at: 2026-08-25
status: pending
---

# Tareas pendientes — Puesta en producción

> Documento vivo. Se actualiza a medida que se completen las tareas.

> **Estado (06/09):** toda la parte técnica está resuelta en la cuenta de pruebas ✅. Script, tests, hojas plantilla, triggers, deduplicación por ID de evento y alertas de error — todo validado. **Descubrimiento importante:** La clienta usa agenda física, no Google Calendar. El script lee las citas de Calendar (`CalendarApp.getDefaultCalendar().getEventsForDay()`, línea 131 de `recordatorios.js`). La clienta tiene que meter las citas en Google Calendar para que el sistema funcione. Ver [`docs/GUIA-CUENTA-GOOGLE-CLIENTA.md`](GUIA-CUENTA-GOOGLE-CLIENTA.md) para la guía completa.

> **Documentos de referencia para la reunión con la clienta:**
> - [`docs/PREPARAR-REUNION-CLIENTA.md`](PREPARAR-REUNION-CLIENTA.md) — tu chuleta: preparación, guion y configuración completa de la reunión
> - [`docs/GUIA-CUENTA-GOOGLE-CLIENTA.md`](GUIA-CUENTA-GOOGLE-CLIENTA.md) — guía completa para crear su cuenta y configurar todo (desde cero, para principiante)
> - [`docs/HOJA-RUTA-CLIENTA.md`](HOJA-RUTA-CLIENTA.md) — hoja de ruta completa: qué hacer sola, qué necesitas de ella, y la reunión paso a paso
> - [`docs/HOJA-CLIENTA-1PAGINA.md`](HOJA-CLIENTA-1PAGINA.md) — resumen de 1 página para que la clienta entienda el sistema
> - Google Docs formateados:
>   - Hoja ruta: [documento privado]
>   - Plan trabajo: [documento privado]
>   - 1 página: [documento privado]

> **Leyenda de estados:**
> - ✅ Hecho = completado y validado en la cuenta de pruebas.
> - ✅ Listo = preparado para usar (pendiente de replicar en la clienta).
> - ⏳ la clienta = necesita los datos o la cuenta de la clienta (no se puede hacer todavía).

---

## 1. Datos que faltan de la clienta

| Dato | Estado | Notas |
|---|---|---|
| Email de la clienta (para `EMAIL_RESUMEN` y `EMAIL_ALERTA_CLIENTA`) | ⏳ la clienta | Su mismo email vale para el resumen diario y para los avisos simples de error |
| Lista de clientas con datos reales | ⏳ la clienta | Nombre del perro, nombre del tutor, email del tutor, teléfono (opcional), notas (opcional) |
| ¿La clienta usa Gmail o Workspace? | ⏳ la clienta | Afecta límites de envío (Gmail: 500/día, Workspace: mayor) |

---

## 2. Base de datos en Google Sheets

| # | Tarea | Estado | Notas |
|---|---|---|---|
| A1 | Crear hoja de cálculo en sheets.google.com | ✅ Hecho | Hoja de prueba creada. En la clienta: crear "Recordatorios de citas" |
| A2 | Crear pestaña "Clientes" con cabeceras | ✅ Hecho | Cabeceras fila 1: `Perro/a \| Tutor/a \| Nombre de pila (saludo) \| Email \| Teléfono \| Notas` |
| A3 | Rellenar datos reales de clientas | ⏳ la clienta | **Puntos críticos:** (1) el nombre del perro en la hoja DEBE coincidir con cómo lo escribe la clienta en Calendar; (2) rellena "Nombre de pila (saludo)" para que el saludo del email sea correcto (es la palabra con la que quieres que empiece: "María José", "Laura"…) o se cortará |
| A4 | Crear pestaña "Log" con cabeceras | ✅ Hecho | Cabeceras fila 1: `Fecha \| Perro \| Tutor \| Email \| Estado \| Hora cita \| Ejecutado \| Id Evento` (la última la rellena el script) |
| A5 | Compartir la hoja contigo (gestor) | ⏳ la clienta | Permisos de "Editor" para que puedas pegar el script. En pruebas no aplica (es tu propia cuenta) |

### Convención de nombres de perros

El nombre del perro es la **clave de búsqueda**. Para que funcione:
- La clienta escribe "Toby" en Calendar → en la hoja debe poner "Toby" (columna A)
- Si la clienta escribe "Toby (post-op)" en Calendar, el script busca "toby (post-op)" y no encontraría "toby". **Acordad una regla clara.**
- El script tiene tolerancia a errores de escritura (un solo fallo de teclado), pero no a diferencias de formato.
- **Caso nombre duplicado (3 perros se llaman igual):** La clienta distingue por el tutor/a. El script **ya lo soporta** (ver tarea G5 abajo): evento en Calendar como `Luna María` (perro + nombre corto del tutor). El separador da igual — espacio, coma, guion o guion bajo (`Luna María`, `Luna, María`, `Luna-María`, `Luna_María` se entienden igual). Falta confirmar la convención con la clienta y anotarla en su guía.
- **Compatibilidad runtime (fix crítico):** El script usa `HYPERLINK` (no `setRichTextValues`) y `DataValidation` (no `setCheckboxes`) para funcionar en **cualquier runtime** de Apps Script, incluido V8 antiguo.

---

## 3. Cuenta de Google de la clienta

| # | Tarea | Estado | Notas |
|---|---|---|---|
| B1 | Subir `logo.png` a Drive de la clienta | ⏳ la clienta | Copiar el ID de la URL del archivo subido |
| B2 | Enviar el `LOGO_DRIVE_ID` nuevo | ⏳ la clienta | Yo actualizo el script con el nuevo ID |
| B3 | Dar permisos de acceso al gestor | ⏳ la clienta | Compartir hoja y/o Calendar con la cuenta que gestiona el sistema |

---

## 4. Instalación del script

| # | Tarea | Estado | Notas |
|---|---|---|---|
| C1 | Abrir la hoja → Extensiones → Apps Script | ✅ Hecho | **Tiene** que abrirse desde la hoja, no desde script.google.com |
| C2 | Borrar código por defecto → pegar `recordatorios.js` | ✅ Hecho | Última versión pegada (con CONFIG, dedup por ID de evento, alerta dual y `mensajeSimpleError`) |
| C3 | Cambiar `EMAIL_RESUMEN` al email de la clienta | ⏳ la clienta | En pruebas se usa el email de la alumna. En la clienta: en `CONFIG` o vía Script properties |
| C4 | Cambiar `LOGO_DRIVE_ID` al ID de Drive de la clienta | ✅ Listo | En pruebas usa el ID de tu Drive. En la clienta: ID del Paso B1 |
| C5 | (Opcional) Definir Script properties | ⏳ la clienta | ⚙️ Project Settings → Script properties. Para desplegar en la clienta sin tocar código: `EMAIL_RESUMEN`, `EMAIL_ALERTA_CLIENTA`, `LOGO_DRIVE_ID`, `TZ`, `HOJA_CLIENTES`, `HOJA_LOG`, `SPREADSHEET_ID`. Ver tarea G2 con instrucciones detalladas |
| C6 | Guardar → Ejecutar ▶️ | ✅ Hecho | En pruebas ya ejecutado y con permisos concedidos. En la clienta: pedirá permisos ("Avanzado" → "Ir a..." → "Permitir") |
| C7 | Verificar que llega email-resumen a la clienta | ✅ Hecho | Llegó en las pruebas. En la clienta: confirmar que llega a su email |

---

## 5. Triggers automáticos

| # | Tarea | Estado | Notas |
|---|---|---|---|
| D1 | Crear trigger: 10:00 diario | ✅ Hecho | Creado y **confirmado el 27/08**: se ejecutó solo a las 10:00 y llegó el resumen automático. Función: `enviarRecordatorios`, Tipo: Diario, Hora: 10:00, TZ: Europe/Madrid |
| D2 | Crear trigger: 22:00 diario | ✅ Listo | **NUEVA función: `enviarRecordatoriosRefuerzo`**. Tipo: Diario, Hora: 22:00, TZ: Europe/Madrid. Refresca pestaña WhatsApp conservando ✅ y envía emails de refuerzo. |

---

## 6. Pruebas con datos reales

| # | Tarea | Estado | Notas |
|---|---|---|---|
| E1 | Crear 2-3 eventos de prueba en Calendar | ✅ Hecho | Eventos de prueba creados y procesados |
| E2 | Ejecutar script manualmente (▶️) | ✅ Hecho | Ejecutado; los recordatorios llegaron |
| E3 | Revisar hoja Log | ✅ Hecho | El Log registró los envíos |
| E4 | Verificar email-resumen | ✅ Hecho | Llegó el resumen con el conteo |
| E5 | Probar caso de error (perro no existente) | ⏳ Pendiente | No confirmado todavía. Crear evento con un perro NO existente → comprobar "Sin ficha" en Log |
| E6 | Probar dos citas del mismo perro mismo día | ✅ Hecho | Confirmado: llegaron los DOS recordatorios (dedup por ID de evento funciona) |
| E7 | Probar la alerta de fallo | ✅ Hecho | Confirmado: llegaron los 2 emails (técnico al gestor + simple con pasos, simulando a la clienta con `EMAIL_ALERTA_CLIENTA`). Renombró "Clientes" a "ClientesX" y restauró después |

---

## 7. Puesta en producción

| # | Tarea | Estado | Notas |
|---|---|---|---|
| F1 | Borrar Log de pruebas | ✅ Hecho | Borrado al actualizar a la nueva versión (necesario: la nueva dedup usa el ID del evento) |
| F2 | Dejar solo datos reales en "Clientes" | ⏳ la clienta | Quitar los registros ficticios y meter los reales de la clienta |
| F3 | Confirmar que los triggers están activos | ✅ Hecho | Los dos triggers aparecen en Apps Script → Triggers |

---

## 8. Riesgos conocidos

| Riesgo | Probabilidad | Mitigación |
|---|---|---|
| La clienta no usa Google Calendar → el script no tiene fuente de datos | **Confirmada** | El script lee de `CalendarApp.getDefaultCalendar().getEventsForDay()` (línea 131). La clienta tiene que meter las citas en Google Calendar. Ver `docs/GUIA-CUENTA-GOOGLE-CLIENTA.md` (Parte 5) |
| La clienta escribe mal el nombre del perro | Media | El script tiene fuzzy matching (un solo error de teclado) |
| La clienta tiene dos citas del mismo perro el mismo día | Media | La deduplicación ahora es por ID de evento de Calendar, no por nombre: cada cita es independiente |
| La clienta usa un formato distinto en Calendar ("Toby post-op" vs "Toby") | Alta | Acordar convención de nombres antes de empezar |
| Gmail bloquea envíos por spam | Baja | 500 emails/día, bien para un negocio pequeño |
| Google revoca permisos del script | Muy baja | Volver a autorizar en Apps Script |
| La clienta no acepta los permisos la primera vez | Media | Guiarla paso a paso: "Avanzado" → "Ir a... (no seguro)" → "Permitir" |
| El script falla (falta una pestaña, ID de logo mal) | Media | Ahora hay try/catch global: el gestor recibe un email de alerta con el error en vez de silencio |
| Logo no carga (ID incorrecto o archivo borrado) | Baja | El script envía sin logo (no rompe) y el resumen avisa con un ⚠️ para que se corrija el ID |
| Nombres compuestos mal saludados (María José) | Media | Nueva columna "Nombre de pila (saludo)" (C); si se rellena, el saludo es correcto |

---

## 11. Próximos pasos (despliegue en la cuenta de la clienta)

| # | Paso | Qué hacer | Dónde |
|---|---|---|---|
| H1 | Abrir hoja de la clienta | Ir a sheets.google.com con la cuenta de la clienta → abrir su hoja "Recordatorios de citas" | Cuenta de la clienta |
| H2 | Pegar script | Extensiones → Apps Script → borrar código por defecto → pegar `scripts/recordatorios.js` | Apps Script (desde la hoja) |
| H3 | Configurar propiedades | ⚙️ Project Settings → Script properties → añadir `EMAIL_RESUMEN`, `EMAIL_ALERTA_CLIENTA`, `LOGO_DRIVE_ID` | Apps Script |
| H4 | Crear triggers | ⏰ Triggers → + Agregar trigger → `enviarRecordatorios` (10:00) y `enviarRecordatoriosRefuerzo` (22:00) | Apps Script |
| H5 | Rellenar "Clientes" | Poner datos reales en pestaña Clientes: Perro/a, Tutor/a, Nombre de pila, Email, **Teléfono**, Notas | Hoja de la clienta |
| H6 | Probar end-to-end | Crear evento en Calendar para mañana con un perro de la hoja → ejecutar ▶️ `enviarRecordatorios` → comprobar pestaña "WhatsApp" → tocar nombre → WhatsApp abre con mensaje → enviar → marcar ✅ | Apps Script + hoja + Calendar |

---

## 9. Archivos del proyecto

| Archivo | Qué es | Estado |
|---|---|---|
| `scripts/recordatorios.js` | Script con CONFIG, dedup por ID de evento, alerta de errores, resumen siempre | ✅ Actualizado |
| `tests/test-recordatorios.js` | Pruebas de funciones puras (97 tests, ejecutables con `node`) | ✅ Actualizado |
| `docs/INSTALACION.md` | Guía paso a paso de instalación | ✅ Actualizada |
| `docs/GUIA-CUENTA-GOOGLE-CLIENTA.md` | Guía completa para crear cuenta de Google de la clienta y configurar el sistema (para principiante) | ✅ Creada |
| `docs/MEMORIA.md` | Síntesis del proyecto en lenguaje claro | ✅ Creada |
| `docs/TAREAS-PENDIENTES.md` | Este documento | ✅ Actualizado |
| `docs/PREPARAR-REUNION-CLIENTA.md` | Chuleta de la gestora: checklist previo, guion y configuración completa de la reunión | ✅ Creada |
| `docs/HOJA-RUTA-CLIENTA.md` | Hoja de ruta completa: qué hacer sola, qué necesitas de ella, y la reunión paso a paso | ✅ Fusionada |
| `docs/PLAN-TRABAJO-AUTONOMO.md` | Fusionado en `HOJA-RUTA-CLIENTA.md` | 🔀 Fusionado |
| `docs/HOJA-CLIENTA-1PAGINA.md` | Resumen de 1 página para que la clienta entienda el sistema | ✅ Creada |
| `docs/okf/` | Documentación técnica del proyecto | ✅ Completa |
| `logo.png` | Logo para el email | ✅ Listo |
| `logo_original.jpeg` | Logo original | ✅ Archivo histórico |

---

## 10. Mejoras para cuando esté la cuenta de la clienta

| # | Mejora | Estado | Notas |
|---|---|---|---|
| G1 | El email de "⚠️ Error" también a la clienta | 🔨 Parcial | **Validado en pruebas** (llegaron los 2 correos: técnico al gestor + simple con pasos a "la clienta"). La parte del mensaje está terminada: `mensajeSimpleError()` da pasos concretos para los errores que ella puede arreglar (hoja "Clientes"/"Log" renombrada) y deriva al gestor solo para los que no. **Solo falta el email de la clienta** para activarlo en producción: basta con rellenar `EMAIL_ALERTA_CLIENTA` (en `CONFIG` o por Script properties, ver G2). |
| G2 | Configurar email de la clienta por Script properties (opción B) | ⏳ la clienta | Para desplegar en la cuenta de la clienta **sin tocar el código**. Pasos: (1) En Apps Script, clic en ⚙️ **Project Settings** (barra izquierda). (2) Busca la sección **"Script properties"** → botón **"Edit script properties"** (o **"Add property"**). (3) Añade una fila por cada propiedad: nombre `EMAIL_RESUMEN` + valor = email de la clienta; otra `EMAIL_ALERTA_CLIENTA` + valor = email de la clienta; otra `LOGO_DRIVE_ID` + valor = ID del logo en el Drive de la clienta. (4) Guarda. El script las leerá automáticamente (`obtenerConfig()`) y ya no hace falta editar el `CONFIG`. Así el mismo `.js` sirve para cualquier cuenta sin modificarse. |
| G3 | Documentación de la reunión con la clienta | ✅ Hecho | Hoja de ruta unificada (`HOJA-RUTA-CLIENTA.md`), resumen 1 página (`HOJA-CLIENTA-1PAGINA.md`). Todo en Google Docs formateados para la reunión. |
| G4 | **Recordatorios por WhatsApp** (enlaces `wa.me` + email de seguridad) | ✅ **Completado** | Plan cerrado en `docs/PLAN-WHATSAPP.md`. Implementado: `normalizarTelefono`, `textoWhatsApp`, `buildWaLink`, pestaña "WhatsApp" auto-creada con **enlaces HYPERLINK** (compatible runtime antiguo) y **casillas DataValidation** (compatible runtime antiguo), trigger 10:00 (preparación + email a sin teléfono), trigger 22:00 (refuerzo conservando ✅ + email a sin marcar). Tests: 78/78 pasando. Validado en cuenta de pruebas real. |
| G5 | **Perros con nombre duplicado** (3 perros se llaman igual) | 🔨 Código listo | **Opción A ya implementada** en el script (`construirIndiceClientes`): en Calendar se escribe `Luna María` (perro + nombre corto del tutor) y el script lo encuentra por esa clave compuesta. El separador es flexible: espacio, coma, guion o guion bajo dan igual. Si un perro se repite en la hoja, se retira la clave simple: una cita que solo diga "Luna" da **"Sin ficha"** en vez de enviarse a la clienta equivocada. 19 tests nuevos (97 en total). **Falta solo decidir con la clienta** y anotar la convención en su guía. No bloquea G4. |
