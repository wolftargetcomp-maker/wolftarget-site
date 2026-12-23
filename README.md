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

© 2026 Wolf Target Studios. Todos os direitos reservados.
