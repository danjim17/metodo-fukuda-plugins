---
type: Reference
title: Herramientas y protocolo de la investigación profunda
description: Qué herramienta usar en cada fuente, cuánto cuesta y qué hacer si el alumno no la tiene
timestamp: 2026-12-14
---

# Investigación profunda de los subnichos elegidos

Se ejecuta **solo con permiso del alumno** y sobre los subnichos que eligió (máximo 10). Las fuentes y la regla de lectura están en `02-proceso-de-investigacion.md`; aquí está **con qué herramienta** se hace cada paso y cuánto gasta.

## Herramientas del plugin

| Herramienta | Para qué | Cuenta | Costo verificado (14/12/2026) |
|---|---|---|---|
| **vidIQ** (conector MCP, `https://mcp.vidiq.com/mcp`) | Volumen de búsqueda en YouTube, palabras relacionadas, videos y canales que destacan | Cuenta vidIQ, se conecta con su login (OAuth) | Conectar es gratis en todos los planes. Las herramientas de investigación cuestan 5 créditos por llamada y salen de los créditos del plan. El plan Free solo trae herramientas de 0 créditos, así que **para investigar hace falta plan de pago** (Boost o Max; precio en vidiq.com/plans). |
| **Apify** (conector MCP, `https://mcp.apify.com`) | Instagram, TikTok, Biblioteca de anuncios de Meta y Google Trends mediante «actors» | Cuenta Apify, se conecta con su login (OAuth) | Plan Free: **US$5 de uso al mes, sin tarjeta**; al agotarse se bloquea hasta el mes siguiente. Starter: US$19/mes. |

Actors de Apify y precio por resultado (plan Free):

| Fuente | Actor | Precio |
|---|---|---|
| Instagram (cuentas y posts) | `apify/instagram-scraper` (oficial de Apify) | US$2,70 por 1.000 resultados |
| TikTok (cuentas y videos) | `clockworks/tiktok-scraper` | desde US$1,70 por 1.000 resultados |
| Biblioteca de anuncios de Meta | `apify/facebook-ads-scraper` (oficial de Apify) | US$5,80 por 1.000 anuncios |
| Google Trends | por definir en la prueba: los actors disponibles son de terceros con pocos usuarios | desde ~US$0,35 por 1.000 resultados |

**Por verificar en la prueba piloto:** que `apify/facebook-ads-scraper` acepte una URL de búsqueda por palabra clave de la Biblioteca de anuncios, qué actor de Google Trends funciona bien, y que el conector de Apify con actors preseleccionados cargue en Claude y en ChatGPT.

## Presupuesto por investigación (estimado, no medido)

Para no pasar los US$5 del plan Free de Apify con 10 subnichos:
- **Instagram:** 3 cuentas top por subnicho × 12 posts = ~360 resultados ≈ US$1.
- **TikTok:** 3 cuentas top × 12 videos = ~360 resultados ≈ US$0,60.
- **Meta Ads:** 5 frases por subnicho × 10 anuncios = ~500 anuncios ≈ US$2,90.
- **Google Trends:** 10 subnichos con relacionadas ≈ céntimos.
- **Total ≈ US$4,50.** Antes de ejecutar, dile al alumno el estimado y pregúntale. Si tiene plan de pago, puede subir límites (p. ej. 10 frases por subnicho en Meta).

En vidIQ: ~2 llamadas por subnicho (volumen + relacionadas) = ~20 llamadas = ~100 créditos.

## Protocolo por subnicho

1. **Frases.** Arma de 5 a 10 frases de búsqueda en español por subnicho: el tema, «curso de…», «cómo…», el problema en palabras del avatar («me duele la espalda al despertar») y el resultado deseado. Usa el autocompletado de Google y YouTube si puedes.
2. **YouTube (vidIQ).** Volumen mensual y palabras relacionadas de las 2 mejores frases. Sin tildes si vidIQ devuelve 0 con tilde (lección del ranking del 14/12).
3. **Google Trends (Apify).** Últimos 12 meses y 5 años, países hispanohablantes: ¿sube, baja, es estacional?
4. **Benchmarking (Apify).** Las **3 cuentas más virales** del subnicho en Instagram y en TikTok: seguidores, vistas y comentarios de sus mejores videos, qué venden, si están activas. Es el benchmarking del curso (sección 6 de `criterios-del-curso.md`).
5. **Meta Ads (Apify).** Cada frase en la Biblioteca de anuncios, anuncios activos, países hispanohablantes. Anota anunciantes de **infoproductos** con anuncios activos hace semanas y qué prometen. Recuerda: Meta no busca por frase exacta.
6. **Hotmart.** Sigue siendo la señal de compra más fuerte y no hay conector: se revisa en el paso de elección de producto.

Entrega una tabla por subnicho: cada fuente, dato, fecha y enlace, o **N/V** si no se pudo. Aplica la regla de lectura de `02-proceso-de-investigacion.md` (señal de compra + señal de interés).

## Si el alumno no tiene las herramientas

- **Sin Apify ni vidIQ:** usa búsqueda web y, si hay navegador, abre tú Google Trends, la Biblioteca de anuncios de Meta y los perfiles públicos. Si tampoco hay navegador, dale al alumno la lista exacta de frases y qué anotar en cada sitio, y que te pegue los resultados.
- **Solo con una de las dos:** usa la que tenga y completa lo demás como arriba.
- Nunca inventes cifras ni digas que consultaste algo que no abriste.
