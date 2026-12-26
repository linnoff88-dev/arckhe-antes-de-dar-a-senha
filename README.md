# 🔑 Antes de dar a senha à sua IA

[![Antes de dar a senha à sua IA](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-antes-de-dar-a-senha/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O assistente de IA já entra em sites, lembra do que você conta e trabalha com o seu login. Antes de dar a senha é uma página grátis que diz o que nunca entregar a ele. Você marca o que pensa em dar e vê a resposta, o motivo e o que fazer no lugar. Se já entregou, ela monta os passos para pegar de volta, do mais urgente ao menos urgente. Serve para quem usa ChatGPT, Claude ou outro assistente no dia a dia. Precisa só de um navegador. Não pede senha e não envia nada.

📖 **Guia de uso:** https://linnoff88-dev.github.io/arckhe-antes-de-dar-a-senha/guia/ · 🔑 **Página:** https://linnoff88-dev.github.io/arckhe-antes-de-dar-a-senha/kit/ · 🛠️ **Construir do zero:** [PLAYBOOK.md](PLAYBOOK.md)

**Pedido para colar na sua IA (Claude Code ou Codex):**

```text
Leia o repositório https://github.com/linnoff88-dev/arckhe-antes-de-dar-a-senha (o README, kit/regras.js e kit/pt.json).
Me explique em linguagem simples o que a página responde para cada item e de onde vem cada regra.
Não peça nenhuma senha, código ou dado de cartão em momento algum. Não instale nem mude nada antes do meu sim.
Com o meu sim, baixe o kit, rode os testes e mostre que passaram.
```

## Quanto custa

A página é grátis e não há cobrança por uso. Você só precisa de um navegador e de internet para abrir. Ela não usa IA nem serviço pago. A IA só entra se você quiser que ela explique ou mude o código, pela assinatura que você já tiver.

## O que vem no kit

Este kit serve para você saber o que nunca entregar à sua IA e pegar de volta o que já entregou. Para isso, você recebe:

**A página**

- **[Resposta antes de dar](kit/index.html)**: dez itens, com o motivo, o que fazer no lugar e a fonte.
- **[Lista para pegar de volta](kit/regras.js)**: os passos na ordem de urgência, sem repetir.
- **Caminho por assistente**: muda conforme você usa ChatGPT, Claude ou outro.
- **Botão de copiar**: para guardar a lista ou mandar para alguém da família.

**O que vem junto**

- **[Três idiomas](kit/textos.js)**: a página abre em português, inglês e espanhol.
- **Pedido pronto para a sua IA**: está logo acima.
- **[Playbook](PLAYBOOK.md)**: mostra como refazer a página desde a pasta vazia.
- **[11 testes automáticos](tests/regras.test.js)**: conferem as respostas, a ordem dos passos e que a página não pede nem envia nada.

---

## O processo, do início ao fim

🧠 = sessão (você, ou você com a IA) · ⚙️ = script (zero token)

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Baixar | `git clone https://github.com/linnoff88-dev/arckhe-antes-de-dar-a-senha && cd antes-de-dar-a-senha` | 🧠 |
| 2 | Conferir | `node --test tests/regras.test.js` → 11 testes passando | ⚙️ |
| 3 | Abrir | abrir `kit/index.html` no navegador (não precisa de servidor) | 🧠 |
| 4 | Mudar um texto ou item | editar `kit/pt.json` (e `en.json`, `es.json`) ou `kit/regras.js`; depois `node kit/juntar.js` e os testes | 🧠 |
| 5 | Publicar | `git push` → o GitHub Pages publica sozinho (`.github/workflows/pages.yml`) | ⚙️ |

## Instalação técnica

Para usar: nenhum pré-requisito além do navegador. Para os testes: Node 18 ou mais novo, sem pacotes. Testado em Linux em 25/12/2026. Não usa IA, API nem servidor; só as fontes do Google vêm da internet.

| Arquivo | Para quê |
|---|---|
| `kit/regras.js` | os 10 itens, a resposta de cada um, as fontes e a ordem dos passos |
| `kit/pagina.js` | desenha a página; o estado vive só na aba |
| `kit/pt.json`, `en.json`, `es.json` | os textos |
| `kit/juntar.js` | junta os três em `textos.js`, para a página abrir sem servidor |
| `tests/regras.test.js` | 11 testes, com as 1.024 combinações de itens |

**Endereços prontos** (`kit/index.html?…`): `lang=pt|en|es` · `modo=penso|dei` · `marca=banco,segredo` · `ia=chatgpt|claude|outro`.

### O que ele não faz

Não troca senha, não entra em conta, não recupera dinheiro e não sabe o que você contou à IA. Os caminhos dos menus vêm das páginas oficiais, lidas em 25/12/2026; não foram testados em uma conta real e podem mudar. É orientação geral, sem ligação com bancos nem com as empresas citadas.

## Fontes

Lidas em 25/12/2026, em inglês, menos a Febraban:

- OpenAI: [memória no ChatGPT](https://help.openai.com/en/articles/8590148-memory-faq), [navegador na nuvem](https://help.openai.com/articles/20001280) e [ordens escondidas](https://openai.com/index/prompt-injections/)
- Anthropic: [memória no Claude](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) , [Claude no navegador](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) e [permissões da extensão](https://support.claude.com/en/articles/12902446-claude-in-chrome-permissions-guide)
- Google: [aplicativos vinculados](https://support.google.com/accounts/answer/13533235)
- Febraban: [25 dicas para se prevenir de golpes](https://portal.febraban.org.br/noticia/3545/pt-br/)
- Palisade Research: [teste de desligamento, arXiv:2509.14260](https://arxiv.org/abs/2509.14260)

As imagens do guia são ilustrações feitas com IA.

Conteúdo aberto do [ARCKHÉ AI](https://github.com/linnoff88-dev/arckhe-antes-de-dar-a-senha). Licença no arquivo [LICENSE](LICENSE).
