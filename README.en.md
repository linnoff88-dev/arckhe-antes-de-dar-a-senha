# 🔑 Before you give your AI your password

[![Before you give your AI your password](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-antes-de-dar-a-senha/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Your AI assistant already goes into websites, remembers what you tell it and works with your login. Before you give your AI your password is a free page that tells you what you should never hand over to it. You check what you are thinking of giving and see the answer, the reason and what to do instead. If you have already handed something over, it builds the steps to take it back, from most urgent to least urgent. It is for anyone who uses ChatGPT, Claude or another assistant day to day. All you need is a browser. It does not ask for a password and does not send anything.

📖 **User guide:** https://linnoff88-dev.github.io/arckhe-antes-de-dar-a-senha/guia/en/ · 🔑 **Page:** https://linnoff88-dev.github.io/arckhe-antes-de-dar-a-senha/kit/?lang=en · 🛠️ **Build from scratch:** [PLAYBOOK.en.md](PLAYBOOK.en.md)

**Prompt to paste into your AI (Claude Code or Codex):**

```text
Read the repository https://github.com/linnoff88-dev/arckhe-antes-de-dar-a-senha (the README.en.md, kit/regras.js and kit/en.json).
Explain to me in plain language what the page answers for each item and where each rule comes from.
Do not ask for any password, code or card details at any point. Do not install or change anything before I say yes.
Once I say yes, download the kit, run the tests and show that they passed.
```

## How much it costs

The page is free and there is no charge for using it. You only need a browser and an internet connection to open it. It does not use AI or any paid service. AI only comes in if you want it to explain or change the code, through the subscription you already have.

## What's in the kit

This kit is for you to know what you should never hand over to your AI and to take back what you have already handed over. For that, you get:

**The page**

- **[Answer before you give](kit/index.html)**: ten items, with the reason, what to do instead and the source.
- **[List to take it back](kit/regras.js)**: the steps in order of urgency, with no repeats.
- **Path by assistant**: changes depending on whether you use ChatGPT, Claude or another one.
- **Copy button**: to save the list or send it to someone in your family.

**What comes with it**

- **[Three languages](kit/textos.js)**: the page opens in Portuguese, English and Spanish.
- **Ready-made prompt for your AI**: it is right above.
- **[Playbook](PLAYBOOK.en.md)**: shows how to rebuild the page starting from an empty folder.
- **[11 automated tests](tests/regras.test.js)**: they check the answers, the order of the steps and that the page does not ask for or send anything.

---

## The process, from start to finish

🧠 = session (you, or you with the AI) · ⚙️ = script (zero tokens)

| # | Step | Command / what happens | Who |
|---|---|---|---|
| 1 | Download | `git clone https://github.com/linnoff88-dev/arckhe-antes-de-dar-a-senha && cd antes-de-dar-a-senha` | 🧠 |
| 2 | Check | `node --test tests/regras.test.js` → 11 tests passing | ⚙️ |
| 3 | Open | open `kit/index.html?lang=en` in the browser (no server needed) | 🧠 |
| 4 | Change a text or item | edit `kit/pt.json` (and `en.json`, `es.json`) or `kit/regras.js`; then `node kit/juntar.js` and the tests | 🧠 |
| 5 | Publish | `git push` → GitHub Pages publishes on its own (`.github/workflows/pages.yml`) | ⚙️ |

## Technical setup

To use it: no requirements other than a browser. For the tests: Node 18 or newer, with no packages. Tested on Linux on December 25, 2026. It does not use AI, an API or a server; only the Google fonts come from the internet.

| File | What it is for |
|---|---|
| `kit/regras.js` | the 10 items, the answer for each one, the sources and the order of the steps |
| `kit/pagina.js` | draws the page; the state lives only in the tab |
| `kit/pt.json`, `en.json`, `es.json` | the texts |
| `kit/juntar.js` | joins the three into `textos.js`, so the page opens without a server |
| `tests/regras.test.js` | 11 tests, with the 1,024 combinations of items |

**Ready-made addresses** (`kit/index.html?…`): `lang=pt|en|es` · `modo=penso|dei` · `marca=banco,segredo` · `ia=chatgpt|claude|outro`.

### What it does not do

It does not change passwords, does not log into accounts, does not recover money and does not know what you told your AI. The menu paths come from the official pages, read on December 25, 2026; they were not tested on a real account and may change. It is general guidance, with no connection to banks or to the companies mentioned.

## Sources

Read on December 25, 2026, in English, except Febraban:

- OpenAI: [memory in ChatGPT](https://help.openai.com/en/articles/8590148-memory-faq), [cloud browser](https://help.openai.com/articles/20001280) and [hidden instructions](https://openai.com/index/prompt-injections/)
- Anthropic: [memory in Claude](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context), [Claude in the browser](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) and [extension permissions](https://support.claude.com/en/articles/12902446-claude-in-chrome-permissions-guide)
- Google: [linked apps](https://support.google.com/accounts/answer/13533235)
- Febraban: [25 tips to protect yourself from scams](https://portal.febraban.org.br/noticia/3545/pt-br/)
- Palisade Research: [shutdown test, arXiv:2509.14260](https://arxiv.org/abs/2509.14260)

The images in the guide are illustrations made with AI.

Open content from [ARCKHÉ AI](https://arckhe). License in the [LICENSE](LICENSE) file.
