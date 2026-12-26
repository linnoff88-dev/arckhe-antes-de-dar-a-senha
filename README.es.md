# 🔑 Antes de darle la contraseña a tu IA

[![Antes de darle la contraseña a tu IA](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-antes-de-dar-a-senha/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

El asistente de IA ya entra en sitios web, recuerda lo que le cuentas y trabaja con tu inicio de sesión. Antes de darle la contraseña es una página gratis que te dice qué no entregarle nunca. Marcas lo que piensas darle y ves la respuesta, el motivo y qué hacer en su lugar. Si ya lo entregaste, la página arma los pasos para recuperarlo, del más urgente al menos urgente. Sirve para quien usa ChatGPT, Claude u otro asistente en el día a día. Solo necesitas un navegador. No pide contraseña y no envía nada.

📖 **Guía de uso:** https://linnoff88-dev.github.io/arckhe-antes-de-dar-a-senha/guia/es/ · 🔑 **Página:** https://linnoff88-dev.github.io/arckhe-antes-de-dar-a-senha/kit/?lang=es · 🛠️ **Construir desde cero:** [PLAYBOOK.es.md](PLAYBOOK.es.md)

**Pedido para pegar en tu IA (Claude Code o Codex):**

```text
Lee el repositorio https://github.com/linnoff88-dev/arckhe-antes-de-dar-a-senha (el README.es.md, kit/regras.js y kit/es.json).
Explícame en lenguaje simple qué responde la página para cada ítem y de dónde viene cada regla.
No pidas ninguna contraseña, código ni dato de tarjeta en ningún momento. No instales ni cambies nada antes de que yo diga que sí.
Cuando diga que sí, descarga el kit, ejecuta las pruebas y muestra que pasaron.
```

## Cuánto cuesta

La página es gratis y no se cobra por usarla. Solo necesitas un navegador e internet para abrirla. No usa IA ni ningún servicio de pago. La IA solo entra si quieres que te explique o cambie el código, con la suscripción que ya tengas.

## Qué incluye el kit

Este kit sirve para que sepas qué no entregarle nunca a tu IA y para recuperar lo que ya le entregaste. Para eso, recibes:

**La página**

- **[Respuesta antes de dar](kit/index.html)**: diez ítems, con el motivo, qué hacer en su lugar y la fuente.
- **[Lista para recuperar](kit/regras.js)**: los pasos en orden de urgencia, sin repetir.
- **Camino por asistente**: cambia según uses ChatGPT, Claude u otro.
- **Botón de copiar**: para guardar la lista o enviarla a alguien de la familia.

**Lo que viene junto**

- **[Tres idiomas](kit/textos.js)**: la página se abre en portugués, inglés y español.
- **Pedido listo para tu IA**: está justo arriba.
- **[Playbook](PLAYBOOK.es.md)**: muestra cómo rehacer la página desde la carpeta vacía.
- **[11 pruebas automáticas](tests/regras.test.js)**: revisan las respuestas, el orden de los pasos y que la página no pide ni envía nada.

---

## El proceso, de principio a fin

🧠 = sesión (tú, o tú con la IA) · ⚙️ = script (cero tokens)

| # | Paso | Comando / qué pasa | Quién |
|---|---|---|---|
| 1 | Descargar | `git clone https://github.com/linnoff88-dev/arckhe-antes-de-dar-a-senha && cd antes-de-dar-a-senha` | 🧠 |
| 2 | Revisar | `node --test tests/regras.test.js` → 11 pruebas pasando | ⚙️ |
| 3 | Abrir | abrir `kit/index.html?lang=es` en el navegador (no necesita servidor) | 🧠 |
| 4 | Cambiar un texto o ítem | editar `kit/pt.json` (y `en.json`, `es.json`) o `kit/regras.js`; después `node kit/juntar.js` y las pruebas | 🧠 |
| 5 | Publicar | `git push` → GitHub Pages publica solo (`.github/workflows/pages.yml`) | ⚙️ |

## Instalación técnica

Para usar: ningún requisito además del navegador. Para las pruebas: Node 18 o más nuevo, sin paquetes. Probado en Linux el 25/12/2026. No usa IA, API ni servidor; solo las fuentes de Google vienen de internet.

| Archivo | Para qué |
|---|---|
| `kit/regras.js` | los 10 ítems, la respuesta de cada uno, las fuentes y el orden de los pasos |
| `kit/pagina.js` | dibuja la página; el estado vive solo en la pestaña |
| `kit/pt.json`, `en.json`, `es.json` | los textos |
| `kit/juntar.js` | junta los tres en `textos.js`, para que la página se abra sin servidor |
| `tests/regras.test.js` | 11 pruebas, con las 1.024 combinaciones de ítems |

**Direcciones listas** (`kit/index.html?…`): `lang=pt|en|es` · `modo=penso|dei` · `marca=banco,segredo` · `ia=chatgpt|claude|outro`.

### Lo que no hace

No cambia contraseñas, no entra en cuentas, no recupera dinero y no sabe lo que le contaste a la IA. Los caminos de los menús vienen de las páginas oficiales, leídas el 25/12/2026; no se probaron en una cuenta real y pueden cambiar. Es orientación general, sin relación con bancos ni con las empresas mencionadas.

## Fuentes

Leídas el 25/12/2026, en inglés, menos la de Febraban:

- OpenAI: [memoria en ChatGPT](https://help.openai.com/en/articles/8590148-memory-faq), [navegador en la nube](https://help.openai.com/articles/20001280) y [órdenes ocultas](https://openai.com/index/prompt-injections/)
- Anthropic: [memoria en Claude](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context), [Claude en el navegador](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) y [permisos de la extensión](https://support.claude.com/en/articles/12902446-claude-in-chrome-permissions-guide)
- Google: [aplicaciones vinculadas](https://support.google.com/accounts/answer/13533235)
- Febraban: [25 consejos para prevenir estafas](https://portal.febraban.org.br/noticia/3545/pt-br/)
- Palisade Research: [prueba de apagado, arXiv:2509.14260](https://arxiv.org/abs/2509.14260)

Las imágenes de la guía son ilustraciones hechas con IA.

Contenido abierto de [ARCKHÉ AI](https://arckhe). Licencia en el archivo [LICENSE](LICENSE).
