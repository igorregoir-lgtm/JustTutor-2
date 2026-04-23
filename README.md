# JusTutor — Roadmap Integrado v2.0

Roadmap consolidado do JusTutor, plataforma de tutoria jurídica B2B com IA da [allla.ai](https://allla.ai).

## Deploy no GitHub Pages

1. Crie um repositório no GitHub (ex: `jusTutor-roadmap`)
2. Faça push dos arquivos deste diretório para o repositório
3. Vá em **Settings → Pages**
4. Em **Source**, selecione `Deploy from a branch`
5. Selecione a branch `main` e pasta `/ (root)`
6. Clique em **Save**

A página ficará disponível em: `https://<seu-usuario>.github.io/jusTutor-roadmap/`

## Estrutura

```
index.html    ← Apresentação completa (single-file, sem dependências externas)
README.md     ← Este arquivo
.nojekyll     ← Desabilita processamento Jekyll do GitHub
```

## Notas técnicas

- Arquivo single-file: CSS e JS embutidos, sem assets externos (exceto Google Fonts)
- Responsivo: otimizado para desktop, tablet e mobile (breakpoints 900px e 600px)
- Sem framework ou build step: HTML estático, serve direto

---

*Uso interno · allla.ai · Abril 2026*
