# Evolui Fit — versão para hospedar na Vercel

Este pacote é o **Evolui Fit** em formato de site estático, pronto para publicar na
[Vercel](https://vercel.com) e usar fora do app Muse, em qualquer navegador.
O endereço final fica parecido com `evolui-fit.vercel.app`.

## O que tem neste pacote

- `index.html` — o app completo (treinos, alimentação, água, semana, evolução e histórico)
- `manifest.webmanifest` — permite adicionar o app à tela inicial do celular
- `icon.svg` — ícone do halter azul
- `vercel.json` — configuração simples de hospedagem na Vercel
- `README.md` — este guia

Não há dependências externas: nenhum CDN, nenhuma biblioteca baixada da internet.
Os registros de cada pessoa (nome, treinos, refeições, água, peso) ficam salvos
**só no aparelho dela** (localStorage do navegador). Não há login nem banco de dados:
se a pessoa trocar de celular ou limpar os dados do navegador, os registros somem.

## Limitações honestas desta versão

- **Foto do prato por IA não funciona** nesta versão (precisaria de um serviço de IA
  com chave própria). O lançamento de alimentos é manual, por busca de alimentos
  brasileiros em gramas ou lançamento livre.
- **Importação de treino** aceita PDF (com texto selecionável), texto, CSV e JSON,
  lidos no aparelho. PDFs escaneados / foto da ficha não são lidos (sem OCR).
  A leitura de PDF usa o [pdf.js](https://mozilla.github.io/pdf.js/) da Mozilla,
  incluído localmente em `vendor/pdfjs/` (sem CDN).
- Sem sincronização entre aparelhos: cada navegador tem seus próprios dados.

## Como publicar na Vercel

### Opção 1 — Pelo GitHub (recomendada)

1. Crie uma conta gratuita em [vercel.com](https://vercel.com) (dá para entrar com
   GitHub, Google ou e-mail).
2. Crie um repositório novo no [GitHub](https://github.com) chamado, por exemplo,
   `evolui-fit`.
3. Envie os arquivos deste pacote para o repositório (o `index.html` precisa ficar
   na raiz do repositório). No GitHub: **Add file → Upload files**, arraste os
   arquivos e confirme com **Commit changes**.
4. Na Vercel, clique em **Add New → Project**, escolha o repositório `evolui-fit`
   e clique em **Import**.
5. Não precisa mudar nenhuma configuração (é um site estático, sem comando de build).
   Clique em **Deploy**.
6. Ao final, a Vercel mostra o link público, algo como `evolui-fit.vercel.app`.
   É esse link que você compartilha.

Para atualizar o app depois: basta enviar a nova versão dos arquivos para o GitHub;
a Vercel republica automaticamente.

### Opção 2 — Pela linha de comando (Vercel CLI)

Requer um computador com Node.js instalado.

1. Descompacte o zip numa pasta.
2. Instale a CLI da Vercel: `npm install -g vercel`
3. Dentro da pasta do projeto, rode: `vercel`
4. Faça login quando a CLI pedir e confirme as opções padrão
   (nome do projeto, pasta atual). Ao final ela mostra o link de prévia.
5. Para publicar a versão final de produção: `vercel --prod`

### Domínio próprio (opcional)

Com o projeto publicado, na Vercel vá em **Project → Settings → Domains** e
adicione seu domínio (por exemplo `evoluifit.com.br`). A Vercel mostra os
registros DNS que você precisa criar onde comprou o domínio.

## Testar no seu computador antes de publicar

Na pasta do projeto, rode um servidor local simples:

```bash
python3 -m http.server 8000
```

Depois abra `http://localhost:8000` no navegador.
