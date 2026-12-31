# SBR Consult — site institucional

Site estático (HTML + CSS + um pouco de JavaScript), sem etapa de build. Basta publicar a pasta como está.

## Arquivos

- `index.html` — a página inteira (estilos e script estão dentro dela)
- `assets/constrools-logo.png` — logo do Constrools (versão para fundo escuro)
- `assets/soubarbeiro-simbolo.png` — símbolo do SouBarbeiro
- `assets/samuel-ramos.jpg` — foto do fundador (seção "Quem está por trás")
- `assets/favicon.svg` — ícone da aba do navegador
- `vercel.json` — URLs limpas e cache das imagens

## Como subir na Vercel

**Opção 1 — arrastar (mais rápida):** abra https://vercel.com/drop e arraste esta pasta (ou o .zip). Como o `index.html` está na raiz, ele vira a página inicial.

**Opção 2 — linha de comando:**

```bash
npm i -g vercel
cd pasta-do-site    # a pasta onde você descompactou o zip
vercel          # cria o projeto e publica uma prévia
vercel --prod   # publica em produção
```

**Opção 3 — Git:** suba esta pasta para um repositório (GitHub, GitLab ou Bitbucket) e importe em https://vercel.com/new. Em "Framework Preset" deixe "Other"; não há comando de build nem pasta de saída.

Depois de publicar, o domínio próprio é configurado em Project → Settings → Domains.

## O que ainda falta antes de divulgar

1. **Formulário de contato:** já envia as mensagens por e-mail pelo Web3Forms, com a chave configurada no `index.html` (variável `CHAVE_WEB3FORMS`, no fim do arquivo). Depois de publicar, envie uma mensagem de teste pelo site; se não chegar, confira a caixa de spam. Para mudar o e-mail de destino, gere outra chave em https://web3forms.com e troque o valor da variável. O endereço de e-mail não aparece no site.
2. **Telas dos sistemas:** as duas telas na seção "Nossos sistemas" são ilustrações. Vale trocar por capturas reais do Constrools e do SouBarbeiro.
3. **Logos:** as imagens foram capturadas dos sites em resolução de tela. Se houver os originais em vetor (SVG), substitua os arquivos em `assets/`.
4. **Imagem de compartilhamento:** não há `og:image`. Para o link aparecer com imagem no WhatsApp e no LinkedIn, adicione uma imagem de 1200×630 e a tag correspondente no `<head>`.

## Animações

- Abertura: o título entra em sequência e a palavra "privilégio" é riscada.
- Rolagem: os blocos aparecem conforme entram na tela.
- Seções: cada uma abre com o colchete da marca e o número do capítulo (01 a 05).
- Faixa: depois dos sistemas, as palavras do manifesto passam em uma faixa; ela pausa quando o mouse está em cima.
- Sistemas: as telas inclinam em 3D com a rolagem e acompanham o mouse no computador.

Tudo fica no fim do `<style>` (bloco "Movimento") e no fim do `<script>` do `index.html`. Para quem ativou "reduzir movimento" no sistema, ou sem JavaScript, o site aparece estático e completo.

## Fontes

Plus Jakarta Sans, DM Sans e Montserrat são carregadas do Google Fonts.
