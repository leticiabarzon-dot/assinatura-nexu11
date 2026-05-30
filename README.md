# Assinatura Nexu — Assets

Repositório de imagens (assets) da assinatura de e-mail padrão da **Nexu Consultoria**.
As imagens aqui são servidas via **GitHub Pages** e consumidas pelo script do Gmail
(Google Apps Script) que aplica a assinatura de cada colaborador.

---

## ⚠️ Importante

- **Não renomeie nem apague** os arquivos da pasta `assets/`. Os nomes são usados
  exatamente como estão pelo `Code.gs` no Apps Script. Apagar ou renomear um arquivo
  **quebra a assinatura de todos os colaboradores**.
- Este repositório precisa estar **público** e com o **GitHub Pages ativado**
  (Settings → Pages → Deploy from a branch → `main` / `root`).

---

## URL pública dos assets

```
https://leticiabarzon-dot.github.io/assinatura-nexu11/assets/
```

Teste rápido (deve abrir o N dourado):
```
https://leticiabarzon-dot.github.io/assinatura-nexu11/assets/nexu-n-panel.png
```

---

## Conteúdo da pasta `assets/`

| Arquivo             | Uso na assinatura            |
|---------------------|------------------------------|
| `nexu-n-panel.png`  | Símbolo "N" (painel esquerdo)|
| `nexu-wordmark.png` | Logotipo "NEXU CONSULTORIA"  |
| `divider.png`       | Barra divisória (degradê)    |
| `phone.png`         | Ícone de telefone / WhatsApp |
| `site.png`          | Ícone do site (globo)        |
| `location.png`      | Ícone de endereço (pin)      |
| `linkedin.png`      | Rede social — LinkedIn       |
| `instagram.png`     | Rede social — Instagram      |
| `facebook.png`      | Rede social — Facebook       |

---

## Como a assinatura é aplicada

1. Os dados de cada pessoa (nome, função, telefone) ficam numa **planilha** da equipe.
2. Um script no **Google Apps Script** (`Code.gs`) lê a planilha, monta o HTML da
   assinatura usando as imagens deste repositório e aplica no Gmail da pessoa.
3. Cada colaborador executa a função `aplicarMinhaAssinatura` logado no e-mail Nexu.

> O `Code.gs` e o `appsscript.json` **não ficam neste repositório** — eles vivem no
> projeto do Apps Script.

---

## Manutenção

- **Trocar uma imagem:** suba o novo arquivo com **o mesmo nome** (substituindo o antigo).
  A mudança reflete automaticamente em novas assinaturas aplicadas.
- **Novo colaborador:** não mexe aqui. Basta adicionar uma linha na planilha e a pessoa
  executar o script.

---

_Nexu Consultoria — uso interno._
