# Laboratório de Influencers IA — Página de Vendas

## Arquivos

| Arquivo | Descrição |
|---|---|
| `index.html` | Página de vendas principal (VSL + back direct) |
| `pagina2.html` | Página de oferta especial (back direct — segunda camada) |

## Antes de subir

Substitua os placeholders nos dois arquivos:

- `index.html` → linha do popup: `href="SEU_LINK_CHECKOUT_DESCONTO"`
- `pagina2.html` → linha do botão: `href="SEU_LINK_CHECKOUT_DESCONTO"`

Ambos devem apontar para o link do Ticto com o produto a R$147.

---

## Deploy no EasyPanel via GitHub

1. Suba esse repositório no GitHub (pode ser privado)
2. No EasyPanel, crie um novo **App**
3. Selecione **GitHub** como fonte
4. Escolha o repositório e a branch `main`
5. Em **Build**, selecione **Dockerfile**
6. Em **Ports**, mapeie a porta `80`
7. Clique em **Deploy**

Pronto. A página principal fica em `/` e a segunda em `/pagina2.html`.
