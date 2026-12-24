# Site oficial — Wolf Target Studios

Site estático (HTML puro, sem build) para hospedagem gratuita no GitHub Pages.
Domínio principal: **wolftarget.com.br** · Redirecionamento: **wolftargetstudios.com**

## Arquivos
- `index.html` — página oficial (estúdio, MERGE PHYSICS, testadores, projetos futuros)
- `privacidade.html` — política de privacidade do MERGE PHYSICS (URL para a Google Play:
  `https://wolftarget.com.br/privacidade.html`)
- `CNAME` — contém `wolftarget.com.br` (o GitHub Pages usa para o domínio customizado)
- `assets/` — logo, artes oficiais com marca d'água e prints reais otimizados

## Publicar no GitHub Pages (quando Gabriel autorizar)
1. Criar repositório público (ex.: `wolftargetcomp-maker/wolftarget-site`) e enviar estes arquivos para a branch `main`.
2. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch → main / (root)**.
3. Em **Settings → Pages → Custom domain**, digitar `wolftarget.com.br` e salvar
   (o arquivo `CNAME` já vai no repositório).
4. Aguardar o DNS propagar e marcar **Enforce HTTPS** quando ficar disponível.

## DNS — wolftarget.com.br (Registro.br)
No painel do Registro.br: **Meus domínios → wolftarget.com.br → DNS → Editar zona**
(ativar o modo avançado de DNS, se pedir). Remover registros A/AAAA/CNAME conflitantes
do domínio raiz e do `www`, e criar exatamente:

| Tipo  | Nome (host) | Valor / destino              | TTL    |
|-------|-------------|------------------------------|--------|
| A     | (vazio/@)   | 185.199.108.153              | padrão |
| A     | (vazio/@)   | 185.199.109.153              | padrão |
| A     | (vazio/@)   | 185.199.110.153              | padrão |
| A     | (vazio/@)   | 185.199.111.153              | padrão |
| AAAA  | (vazio/@)   | 2606:50c0:8000::153          | padrão |
| AAAA  | (vazio/@)   | 2606:50c0:8001::153          | padrão |
| AAAA  | (vazio/@)   | 2606:50c0:8002::153          | padrão |
| AAAA  | (vazio/@)   | 2606:50c0:8003::153          | padrão |
| CNAME | www         | wolftargetcomp-maker.github.io | padrão |

Os 4 endereços A (e AAAA) são os oficiais do GitHub Pages para domínio raiz (apex).
O `www` aponta por CNAME para a conta do GitHub; o Pages redireciona www ↔ raiz
conforme o domínio customizado configurado (`wolftarget.com.br`).

## DNS — wolftargetstudios.com (Porkbun) → redirecionar para wolftarget.com.br
O GitHub Pages aceita um único domínio customizado por site, então o `.com`
redireciona pela Porkbun:
1. Porkbun → **Account → Domain Management → wolftargetstudios.com → Details**.
2. Em **URL Forwarding** (ou "Forwarding"), criar:
   - Host: (vazio) → destino `https://wolftarget.com.br` — tipo **301 Permanent**, com ou sem "include path" (recomendado incluir).
   - Host: `www` → destino `https://wolftarget.com.br` — tipo **301 Permanent**.
3. Não adicionar hospedagem/e-mail pagos; o redirecionamento é gratuito.
   (A Porkbun cria os registros DNS necessários automaticamente ao ativar o forwarding.)

## Depois de publicar
- Testar `https://wolftarget.com.br`, `https://www.wolftarget.com.br` e
  `https://wolftargetstudios.com` (deve cair no principal).
- Usar `https://wolftarget.com.br/privacidade.html` na ficha da Google Play.
- Atualizar bio do Instagram/Facebook para `wolftarget.com.br`.
- Renovar os dois domínios antes do vencimento (registrados por 1 ano em dez/2026;
  renovar com a receita do jogo, conforme decisão de Gabriel).

## Tema oficial (música)

- **Decisão de Gabriel (24/12/2026):** tema oficial da Wolf Target Studios é a
  opção 2 da versão sutil do Suno, **3:56** —
  https://suno.com/song/7b180539-bd9f-4251-ad53-d83d18cbbacb
- Registro completo: `~/workspace/wolf-target/musica-tema/TEMA-OFICIAL.md`.
- O site tem botão **“▶ Ouvir tema oficial”** (hero e seção “O estúdio”), sem
  autoplay: a música só começa por ação do visitante.
- Ainda **não há arquivo de áudio local licenciado** para embutir; por isso o
  botão abre a faixa no Suno. Baixar do Suno para embutir depende do plano e
  dos direitos de uso comercial da conta — não baixar por vias não autorizadas.
- Quando Gabriel entregar o arquivo baixado pela própria conta (se o plano
  permitir uso comercial), salvar como `assets/tema-wolf-target.mp3`,
  preencher `data-theme-src="assets/tema-wolf-target.mp3"` no botão
  `#wolf-theme-button` e o `<audio id="wolf-theme-audio">` passa a tocar dentro
  do site, sob controle do visitante.

## Microsons de interface

- Sons originais sintetizados com Web Audio no próprio navegador, sem arquivos
  de áudio e sem custo: hover/toque em botões, abertura de slides/detalhes e
  confirmação ou erro no envio dos formulários.
- Volume baixo, sem autoplay: o áudio só é liberado após uma ação do visitante.
- Botão **🔊 Sons / 🔇 Sons** no topo liga e desliga; a escolha fica salva no
  navegador do visitante.
- Com `prefers-reduced-motion`, os sons começam desligados e hover/whoosh são
  suprimidos mesmo se o visitante ligar os sons manualmente.

© 2026 Wolf Target Studios. Todos os direitos reservados.
