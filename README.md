<p align="center">
  <img src="img/sarachi-logo-fundo-claro.svg" alt="Sarachi Solutions" height="56">
</p>

<p align="center">
  <strong>Consultoria & Governança de TI para pequenas e médias empresas de Jacarezinho (PR) e região.</strong><br>
  <em>Organizar para crescer.</em>
</p>

<p align="center">
  <a href="https://sarachisolutions.netlify.app">🌐 Site</a> ·
  <a href="https://sarachisolutions.netlify.app/links/">🔗 Links</a> ·
  <a href="https://www.instagram.com/sarachisolutions/">Instagram</a> ·
  <a href="https://www.linkedin.com/in/aline-toneti-goncalves/">LinkedIn</a>
</p>

---

## Sobre

Este repositório contém o site institucional da **Sarachi Solutions**, consultoria que ajuda pequenas e médias empresas a organizar processos, pessoas e sistemas, para que a empresa funcione sem depender de tudo passar pelo dono.

O site é estático (HTML + CSS puros, sem JavaScript e sem etapa de build) e é publicado no **Netlify**.

## Páginas

| Caminho | Descrição |
| --- | --- |
| `/` | Landing page: apresentação, sinais de desorganização, como funciona, formatos de trabalho, nossa história e dúvidas comuns |
| `/links/` | Página de links para a bio do Instagram (WhatsApp, agenda, e-mail, LinkedIn e site) |

### Seções da landing page

- **Início**: "Sua empresa cresceu. E os processos?", com a ilustração *Hoje × Organizado*
- **Sinais**: dez sintomas comuns de empresas que cresceram mais rápido que a organização
- **Como funciona**: Diagnóstico → Recomendações → Implementação e treinamento → Acompanhamento
- **Formatos**: consultoria por projeto, consultoria mensal, treinamentos sob demanda, workshops e palestras
- **Nossa história**: a origem do nome Sarachi e os valores da empresa
- **Dúvidas**: perguntas frequentes

## Estrutura

```
.
├── index.html          # Landing page
├── links/
│   └── index.html      # Página de links (bio)
└── img/
    ├── sarachi-logo-fundo-claro.svg
    ├── sarachi-logo-fundo-escuro.svg
    ├── sarachi-logo-branco.svg
    ├── sarachi-logo-slogan-branco.svg
    ├── sarachi-icone-petroleo.svg   # Favicon
    ├── aline.jpg
    └── avo.jpg
```

## Identidade visual

| Cor | Claro | Escuro | Uso |
| --- | --- | --- | --- |
| Areia | `#F4F2EC` | — | Fundo |
| Petróleo | `#0E4D5C` | `#9EC4CB` | Cor principal, botões e faixas |
| Grafite | `#2B3135` | `#EEF0EA` | Texto |
| Oliva | `#7A8B3C` | `#A9B95E` | Destaque (o pingo do "i") |

**Tipografia:** [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) nos títulos e [Inter](https://fonts.google.com/specimen/Inter) no texto, via Google Fonts.

Os dois arquivos suportam **modo claro e escuro** automaticamente (`prefers-color-scheme` + `light-dark()`), trocando também a versão do logo.

## Rodando localmente

Não há dependências. Basta abrir o `index.html` no navegador ou servir a pasta:

```bash
# Python
python3 -m http.server 8000

# ou Node
npx serve .
```

Depois acesse <http://localhost:8000>.

## Deploy

O deploy é feito pelo **Netlify**, conectado a este repositório. Cada push na branch principal publica uma nova versão automaticamente em <https://sarachisolutions.netlify.app>.

## Contato

- **WhatsApp:** [(43) 92001-5275](https://wa.me/5543920015275)
- **E-mail:** [sarachisolutions.ti@gmail.com](mailto:sarachisolutions.ti@gmail.com)
- **Agendar conversa:** [Google Agenda](https://calendar.app.google/5xNHXVnyY47nmnZ88)

---

<p align="center">Feito com cuidado por <a href="https://www.linkedin.com/in/aline-toneti-goncalves/">Aline Gonçalves</a> · Sarachi Solutions</p>
