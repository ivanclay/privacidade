# privacidade

Políticas de privacidade dos aplicativos publicados por Ivan Moura, num repositório só.

**No ar em:** https://ivanclay.github.io/privacidade/

| Página | Endereço |
|---|---|
| Índice | `https://ivanclay.github.io/privacidade/` |
| Caderno | `https://ivanclay.github.io/privacidade/caderno/` |
| S-Auto | `https://ivanclay.github.io/privacidade/sauto/` |
| S-Card | `https://ivanclay.github.io/privacidade/scard/` |
| S-Checker | `https://ivanclay.github.io/privacidade/schecker/` |
| S-Cobrança | `https://ivanclay.github.io/privacidade/scobranca/` |
| S-Orça | `https://ivanclay.github.io/privacidade/sorca/` |
| S-Anotei | `https://ivanclay.github.io/privacidade/sanotei/` |
| S-Consulta | `https://ivanclay.github.io/privacidade/sconsulta/` |
| S-Rota | `https://ivanclay.github.io/privacidade/srota/` |
| S-Stream | `https://ivanclay.github.io/privacidade/sstream/` |
| SMarket | `https://ivanclay.github.io/privacidade/smarket/` |
| SPharmacy | `https://ivanclay.github.io/privacidade/spharmacy/` |

**No Google Play Console, cada app recebe o endereço da PASTA DELE** — nunca o do índice e nunca o
de outro app. O campo se chama *"Política de Privacidade"* e fica na configuração do app.

> ⚠ Apontar o Console de um app para a página de outro não dá erro em lugar nenhum: a página abre,
> o campo aceita, e a revisão pode passar. O que fica publicado é uma **declaração formal sobre
> práticas que não são as daquele app** — e quem lê uma política não tem como conferir.

---

## Por que um repositório só

Cada app precisa de uma URL pública de política de privacidade para ser publicado na loja. Um
repositório por app significa um GitHub Pages por app, um domínio por app e um lugar a mais para
esquecer de atualizar.

Aqui, **uma pasta por app** resolve. O índice na raiz aponta para todas.

## Como ligar o GitHub Pages (uma vez só)

1. No repositório, **Settings → Pages**.
2. Em *Build and deployment*, **Source: Deploy from a branch**.
3. Branch **`main`**, pasta **`/ (root)`**. Salvar.
4. Esperar um ou dois minutos e abrir `https://ivanclay.github.io/privacidade/`.

O arquivo `.nojekyll` na raiz desliga o processamento do Jekyll — não há nada para processar, e sem
ele qualquer pasta ou arquivo começando com `_` seria ignorado silenciosamente.

## Como acrescentar o próximo app

```
mkdir app2
cp caderno/index.html app2/index.html
# editar app2/index.html
# acrescentar o app na lista do index.html da raiz
```

O `estilo.css` é compartilhado e fica na raiz. As páginas das pastas o referenciam por
`../estilo.css`.

**Duas coisas que não podem faltar em cada página nova:**

1. **A data de atualização no topo**, e ela muda junto com o que a página diz. Política com data
   velha e conteúdo novo é pior que não ter data.
2. **Um endereço de contato.** A Google Play exige, e a recusa por causa disso acontece na revisão,
   depois de tudo pronto.

## O que estas páginas descrevem

O que o app **guarda**, **onde** isso fica e **o que sai do aparelho** — sempre nessa ordem. Quando a
resposta da terceira for "nada", a página diz **como isso é garantido**, e não só que é verdade.

## Pendências

- [x] ~~Preencher o e-mail de contato em `caderno/index.html`~~ · feito em 2026-09-02.
- [x] ~~Ligar o GitHub Pages~~ · feito em 2026-09-02.
- [ ] Conferir a página no celular antes de colar o endereço no Play Console.
- [x] SMarket: data, versão e e-mail conferidos, e a página passou a descrever Outros aplicativos, a compra
      sem nota e o link do Preço da Hora (2026-12-26). Permissões conferidas contra o manifesto do build Release.
- [ ] **SMarket: conferir a página contra o manifesto do `.aab`** e rever o Data safety antes do próximo envio.
- [ ] **SPharmacy: apontar o Play Console para `.../privacidade/spharmacy/`.** O aplicativo
      ainda não foi submetido, e a página é **exigida** pela loja — sem ela a distribuição não
      anda.
- [ ] **SPharmacy: a página promete mudar antes da próxima saída de rede.** Ela descreve o
      Bulário da ANVISA e a consulta à SEFAZ; a foto da receita no Google Drive **ainda não foi
      decidida**, e se for, é conteúdo do usuário amarrado a uma conta — outra natureza.
- [ ] **S-Auto: apontar o Play Console para `.../privacidade/sauto/`.** O app está no teste interno
      (0.25.0); a página é exigida antes da produção. A pasta continua `sauto/` — o endereço não muda
      com o nome.
- [x] **S-Auto: a cópia de segurança e a assinatura chegaram, e a página mudou antes da loja**
      (versão 0.25.0, 2026-09-17), junto com o nome novo, **S-Auto**.
- [x] **S-Auto: não há EULA, e a tela "Sobre" não o linka.** A Google Play exige só a política de
      privacidade.
- [ ] **S-Card: a página é prévia** (2026-09-21, fundação do app). Ela descreve o app como vai ser
      publicado — câmera para ler o QR, S-Card Pro pela Google Play, sem internet, sem backup
      automático — e **tem de ser conferida frase a frase contra o manifesto do `.aab`** antes do
      primeiro envio. A decisão do leitor de QR (ML Kit × ZXing) ainda está aberta e pode mudar a
      frase sobre as bibliotecas do Google.
- [ ] **S-Card: apontar o Play Console para `.../privacidade/scard/`** no primeiro envio.
- [ ] **S-Card: a página guarda dado de terceiros** (os cartões recebidos). Cada saída nova que os
      leve — link, aproximação, planilha — muda a seção "Os cartões recebidos são dados de outras
      pessoas" antes da versão.

- [ ] **S-Checker: a página é prévia** (2026-09-28, antes da F7). Conferida contra o manifesto
      mesclado da compilação de depuração; **tem de ser conferida de novo frase a frase contra o
      manifesto do `.aab`** antes do primeiro envio. A tabela "promessa → o que a sustenta" fica no
      repositório do app, em `docs/loja/politica-de-privacidade.md`.
- [ ] **S-Checker: apontar o Play Console para `.../privacidade/schecker/`** no primeiro envio. O
      link dentro do app (Ajustes › Sobre) já é esse endereço.
- [ ] **S-Checker: a página guarda dado de terceiros** (participantes dos bolões e membros dos
      grupos, e as fotos dos comprovantes, que valem dinheiro). Cada saída nova que os leve muda a
      página antes da versão.

- [x] **S-Orça: a página conferida contra o `.aab` 0.13.0 (1)** (2026-10-29, `sorca#290`): permissões
      mescladas Câmera, Internet, Vibração e compras da Play, mais a verificação de licença que a proteção
      automática acrescenta; sem `AD_ID`; `allowBackup="false"`. A tabela "promessa → o que a sustenta"
      fica no repositório do app, em `docs/loja/politica-de-privacidade.md`.
- [x] **S-Orça: as duas decisões abertas** viraram texto: a `INTERNET` só para Outros aplicativos (L-40) e
      a cópia automática desligada (L-18).
- [ ] **S-Orça: apontar o Play Console para `.../privacidade/sorca/`** no primeiro envio.
- [ ] **S-Orça: a página guarda dado de terceiros** (os clientes). Cada saída nova que os leve muda a
      página antes da versão.

- [ ] **S-Cobrança: apontar o Play Console para `.../privacidade/scobranca/`** no primeiro envio. O link
      dentro do app (Ajustes › Sobre) já é esse endereço.
- [ ] **S-Cobrança: conferir a página frase a frase contra o manifesto do `.aab` final.** O APK de
      2026-11-01 pede Internet, compras da Play, vibração e biometria; sem `AD_ID`;
      `allowBackup="false"`.
- [ ] **S-Cobrança: a página guarda dado de terceiros** (clientes e fiado). Cada saída nova que os leve
      muda a página antes da versão.

- [ ] **S-Anotei: a página é prévia** (2026-11-18, app em teste). Conferida contra o manifesto do
      repositório do app (`INTERNET`, `RECORD_AUDIO`, `VIBRATE`; Auto Backup com regras), não contra o
      `.aab`; **tem de ser conferida frase a frase contra o manifesto do `.aab`** antes do primeiro
      envio. O widget e o bloco das Configurações Rápidas ainda não estão no código: a página os trata
      como chegando.
- [ ] **S-Anotei: apontar o Play Console para `.../privacidade/sanotei/`** no primeiro envio.
- [ ] **S-Anotei: a página guarda dado de terceiros** (o texto dos tópicos). Cada saída nova que o leve
      (e a compra "S-Anotei completo", quando existir) muda a página antes da versão.

- [ ] **S-Stream: a página é prévia** (2026-11-21, F0.7). Conferida contra o manifesto do repositório do app
      (`INTERNET`, `ACCESS_NETWORK_STATE`, `<queries>` do TTS; `allowBackup="false"`; sem `AD_ID`); **tem de ser
      conferida frase a frase contra o manifesto do `.aab`** antes do primeiro envio. A internet leva o texto da busca
      e o número do filme ao TMDB e ao Watchmode, e lê páginas públicas da Google Play em Outros aplicativos.
- [ ] **S-Stream: apontar o Play Console para `.../privacidade/sstream/`** no primeiro envio. O link dentro do app
      (Ajustes › Sobre) já é esse endereço.

- [ ] **S-Rota: a página é prévia** (2026-12-25, versão 0.1.0). Conferida contra o manifesto do APK de Release
      (sem `INTERNET` e sem `AD_ID`; localização só em uso; `allowBackup="true"`, só com o banco); **tem de ser
      conferida frase a frase contra o manifesto do `.aab`** antes do primeiro envio. Se a proteção automática da
      Play acrescentar a verificação de licença, ela entra na tabela de permissões.
- [ ] **S-Rota: apontar o Play Console para `.../privacidade/srota/`** no primeiro envio. O link dentro do app
      (Ajustes › Sobre e tela do Premium) já é esse endereço.

## Manutenção

**Se um app passar a guardar algo diferente, a página muda antes da versão que fizer isso chegar à
loja.** No caso do Caderno, a lista do que ele guarda cresce a cada fatia — horas, estudos,
participação, e depois nomes e endereços de terceiros. Cada uma dessas entradas é uma alteração aqui.
