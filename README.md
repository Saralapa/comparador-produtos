# Comparador de Produtos

![CI](https://github.com/Saralapa/comparador-produtos/actions/workflows/ci.yml/badge.svg)
![CodeQL](https://github.com/Saralapa/comparador-produtos/actions/workflows/codeql.yml/badge.svg)
![Deploy](https://github.com/Saralapa/comparador-produtos/actions/workflows/deploy.yml/badge.svg)
![Monitor](https://github.com/Saralapa/comparador-produtos/actions/workflows/monitor.yml/badge.svg)
![Docker](https://github.com/Saralapa/comparador-produtos/actions/workflows/docker.yml/badge.svg)

Trabalho final da disciplina de Integração Contínua da UTFPR.

**Aluno:** Gabriel Schmitt Teixeira - RA 2580527

Site publicado em https://saralapa.github.io/comparador-produtos/

## 1. Sobre o projeto

É uma SPA em React para ver celulares e notebooks e comparar até 3 produtos lado a lado. Peguei modelos reais de lojas e coloquei preços aproximados à mão em um arquivo JSON. Tudo roda no navegador.

O foco do trabalho foi montar o CI, os testes, as verificações de qualidade e segurança, o build, o deploy e o monitoramento.

## 2. Serviço proposto

A ideia é juntar preços e configurações numa página só para quem está pesquisando antes de comprar e tem pouca familiaridade com as especificações. A tabela já destaca o produto mais barato.

Hoje tem um bloco escrito “Anúncio” no fim da página. Dá para usar esse espaço para publicidade, ganhar comissão com links de afiliado ou cobrar das lojas para destacar produtos.

## 3. Funcionalidades

- Lista de celulares e notebooks com preço, tela, memória, armazenamento, processador e nota.
- Busca pelo nome, com mensagem quando nenhum produto é encontrado.
- Filtro por categoria (todos, celulares ou notebooks) e ordenação por menor ou maior preço.
- Tabela com até 3 produtos, destaque para o mais barato e aviso ao tentar selecionar o quarto.
- Botão para limpar a comparação.
- Preço com separador de milhar, como R$ 1.299,90.
- Espaço para anúncio.

## 4. Tecnologias utilizadas

- React 19 e Vite 8.
- Vitest, Testing Library e coverage v8 para os testes.
- ESLint e Prettier.
- CodeQL, Dependabot, npm audit, gitleaks e SonarCloud para qualidade e segurança.
- GitHub Actions para CI, deploy, monitoramento e Docker. O site fica no GitHub Pages.
- Docker com nginx e GitHub Container Registry.

## 5. Arquitetura da aplicação

O React importa o JSON direto no código. Os dados vão junto no build.

```
src/
  App.jsx                 estado da tela (busca, categoria, ordem e selecionados)
  components/
    ListaProdutos.jsx     lista de cards
    CardProduto.jsx       um produto
    TabelaComparacao.jsx  tabela dos selecionados
    Anuncio.jsx           espaço de anúncio
  data/produtos.json      os produtos
  formatarPreco.js        formata o preço em reais
```

O `App.jsx` passa os produtos filtrados para a lista e os selecionados para a tabela.

## 6. Estratégia de branches e versionamento

Usei um Git Flow simples. A `main` tem o código publicado e só recebe PRs da `develop`. As branches `feature/...`, `fix/...`, `ci/...` e `docs/...` saem da `develop`, uma para cada mudança, e voltam para ela por PR. Os PRs do Dependabot também entram pela `develop`.

A `main` e a `develop` são protegidas contra push direto. Até o dono do repositório precisa abrir PR e passar pelos checks `build`, `gitleaks`, `analise (javascript-typescript)`, `CodeQL` e SonarCloud. Os dois checks do CodeQL são o da análise e o que mostra os alertas.

As versões recebem tags no formato `vX.Y.Z` na `main`. A `v0.1.0` foi o primeiro deploy no GitHub Pages.

## 7. Pipeline CI/CD

Os workflows do GitHub Actions ficam em `.github/workflows`.

- `ci.yml` é o principal. Roda em todo push e PR na `main` e na `develop`.
- `codeql.yml` analisa a segurança nos mesmos eventos do CI e toda segunda de manhã.
- `deploy.yml` publica o site quando tem push na `main`.
- `monitor.yml` verifica se o site está no ar (seção 13).
- `docker.yml` monta a imagem Docker (seção 14).

```mermaid
flowchart LR
  A[push / PR] --> B[npm ci] --> C[npm audit] --> D[lint e prettier] --> E[testes e cobertura] --> F[build]
  A --> S[gitleaks]
  A --> Q[CodeQL]
  M[push na main] --> V[validar e gitleaks] --> BD[build] --> G[deploy no Pages] --> H[monitor]
```

O `ci.yml` baixa o código, instala o Node 24 e roda `npm ci`. Depois roda `npm audit` para pegar falhas altas ou críticas nas dependências. Em seguida vêm o lint, a conferência de formatação com Prettier, os testes com cobertura e o build. No fim, o CI guarda o `dist` e o relatório de cobertura como artefatos. O job `gitleaks` roda em paralelo (seção 10).

Se algum passo falhar, o job para e fica vermelho. Os checks obrigatórios bloqueiam o merge na `main` e na `develop`. Testei isso no PR #9 com um teste errado de propósito. A execução falhou e o botão de merge ficou bloqueado.

Na aba Actions, dá para escolher o workflow, abrir uma execução e ver o log de cada passo. Os checks também aparecem embaixo no PR, com links para as execuções.

## 8. Testes automatizados

São 31 testes em 7 arquivos. Usei Vitest e Testing Library com jsdom para simular o navegador.

Os testes cobrem a busca, a mensagem quando não tem resultado, o filtro e a ordem por preço. Também conferem a seleção de produtos, o limite de 3, o botão para limpar, o destaque do mais barato e a formatação do preço. No JSON, verificam itens como IDs diferentes e preços maiores que zero.

O coverage v8 mede a cobertura, que está em 100%. O `vite.config.js` exige pelo menos 90% em linhas, funções, branches e statements. Abaixo disso, `npm run test:coverage` falha e o CI para.

```bash
npm test
npm run test:coverage
```

O relatório HTML fica no artefato `cobertura` de cada execução do CI.

## 9. Qualidade de código

O ESLint usa as regras recomendadas e as de React Hooks. O script `lint` roda com `--max-warnings 0`, então um aviso já faz o CI falhar. O Prettier mantém a formatação igual nos arquivos e o CI confere isso com `format:check`.

O SonarCloud faz análise estática na `main` e em cada PR para achar bugs, code smells e problemas de segurança. O quality gate é obrigatório na `main` e na `develop`. Já tive que corrigir uma action sem versão fixa e o nginx rodando como root antes de mesclar PRs.

A análise automática é configurada no site do SonarCloud e funciona sem token no repositório. O Vitest mede e cobra a cobertura no CI, fora do painel do SonarCloud.

```bash
npm run lint
npm run format:check
```

## 10. Segurança

Para SAST, usei o CodeQL (`codeql.yml`) porque é do GitHub, é gratuito em repositórios públicos e mostra os alertas na aba Security. Ele analisa o JavaScript e os workflows. Os checks `analise (javascript-typescript)` e `CodeQL` são obrigatórios para mesclar. O SonarCloud também aponta problemas de segurança (seção 9).

No CI e no deploy, `npm audit --audit-level=high` para o pipeline se achar uma vulnerabilidade alta ou crítica nas dependências. O Dependabot (`.github/dependabot.yml`) abre PRs toda semana na `develop` para atualizar pacotes do npm e versões das actions. Os alertas e as atualizações de segurança do Dependabot estão ligados. Os PRs #25 e #26 são exemplos de atualizações que já foram mescladas.

O gitleaks 8.30.1 procura senhas e tokens no histórico inteiro de commits, no CI e no deploy. Comecei usando a action, que só verificava os commits novos e chegou a verificar 0 commits no merge da `develop` para a `main`. Passei a baixar o gitleaks e rodar direto no histórico. Ele aparece como check no PR. Também liguei o secret scanning do GitHub com push protection, que bloqueia o push quando encontra um token conhecido.

Na cadeia de suprimentos, `npm ci` instala as versões exatas do `package-lock.json`. O `--ignore-scripts` desativa os scripts de instalação dos pacotes, seguindo um alerta do SonarCloud. As actions de terceiros usadas no Docker ficam fixadas pelo SHA do commit, já que o dono da action pode mudar uma tag. O Dependabot atualiza os SHAs. Os workflows começam com `permissions: contents: read` e as permissões extras ficam só nos jobs que precisam delas, no CodeQL, deploy, monitor e Docker.

O código fica sem senhas e tokens. O Actions cria o `GITHUB_TOKEN` a cada execução. O monitor usa esse token para abrir issue e o Docker usa para publicar no ghcr. O endereço do site fica em `vars.SITE_URL`, em Settings > Secrets and variables > Actions, e é usado pelo monitor. A análise automática do SonarCloud funciona sem `SONAR_TOKEN`. Se passar a rodar pelo CI, o token vai ficar nos secrets do repositório.

## 11. Build e artefatos

O Vite roda com `npm run build` e junta o React, os componentes e o JSON em arquivos na pasta `dist`.

- `index.html`
- `assets/index-<hash>.js`, com o código e os produtos
- `assets/index-<hash>.css`
- `favicon.svg`

O hash muda quando o conteúdo muda. Isso ajuda o navegador a carregar a versão nova.

O build é a última etapa do `ci.yml` e depende do audit, do lint, da formatação e dos testes. O `dist` e o relatório de cobertura ficam em Artifacts na página da execução. O artefato do build se chama `dist`.

O `deploy.yml` roda em um workflow separado do CI e gera o build de novo com o código da `main`. O `actions/upload-pages-artifact` envia o `dist` como `github-pages`, e o `actions/deploy-pages` publica esse artefato.

```bash
npm run build
npm run preview
```

## 12. Deploy

O site fica no GitHub Pages em https://saralapa.github.io/comparador-produtos/

O `deploy.yml` roda a cada push na `main`, quando um PR da `develop` é mesclado. O job `validar` roda audit, lint, formatação e testes com cobertura. O `gitleaks` verifica se tem algum segredo. O `build` depende dos dois passarem, e o job `deploy` publica no Pages.

O `vite.config.js` usa `base: '/comparador-produtos/'` porque o site fica no caminho com o nome do repositório.

## 13. Monitoramento e observabilidade

O `monitor.yml` acompanha o site publicado mesmo quando ninguém mexe no código. Ele roda a cada 6 horas pelo cron, depois de um Deploy bem-sucedido ou pelo botão Run workflow. Na prática, o GitHub às vezes atrasa ou pula o horário do cron, então ele costuma rodar de 2 a 4 vezes por dia.

O monitor faz um `curl` no endereço de `SITE_URL`. A resposta precisa ser HTTP 200 e ter o texto “Comparador de Produtos”. Cada tentativa espera até 30 segundos. Se falhar, o monitor espera 20 segundos antes de tentar de novo. São até 3 tentativas.

Se as 3 falharem, o job fica vermelho e abre uma issue “Site fora do ar” com o link da execução. Se já tiver uma issue aberta, ele comenta nela. O status de cada tentativa fica no log do workflow Monitor, na aba Actions.

## 14. Docker (opcional)

O `Dockerfile` tem duas etapas. A primeira usa `node:24-alpine` para instalar as dependências e gerar o build. A segunda copia só o `dist` para a imagem `nginx-unprivileged`. Usei essa imagem depois que o SonarCloud apontou o nginx rodando como root. Ela roda sem root na porta 8080.

O `docker.yml` testa antes de montar a imagem. Em PR, só monta para conferir se o Dockerfile funciona. Na `main`, publica `ghcr.io/saralapa/comparador-produtos:latest`. Em tags `v*`, também publica com o número da versão.

A imagem é pública. Só o job de publicação recebe `packages: write` no `GITHUB_TOKEN`.

```bash
docker run -p 8080:8080 ghcr.io/saralapa/comparador-produtos:latest
```

Depois, abra http://localhost:8080

## 15. Evidências

Os badges no topo mostram o status atual dos workflows. Aqui estão algumas execuções do Actions e PRs do projeto.

CI

- Teste errado de propósito no PR #9, com merge bloqueado. https://github.com/Saralapa/comparador-produtos/actions/runs/43678801909
- CI passando na `main` depois do merge da versão 1.0.1. https://github.com/Saralapa/comparador-produtos/actions/runs/47261935866

Qualidade e segurança

- CodeQL na `main`. https://github.com/Saralapa/comparador-produtos/actions/runs/47261935883
- O SonarCloud reprovou o PR #22 duas vezes, por causa de uma action sem SHA e do nginx como root. O PR passou depois das correções. https://github.com/Saralapa/comparador-produtos/pull/22
- Painel do SonarCloud. https://sonarcloud.io/project/overview?id=Saralapa_comparador-produtos
- PRs do Dependabot mesclados. https://github.com/Saralapa/comparador-produtos/pull/25 e https://github.com/Saralapa/comparador-produtos/pull/26

Deploy e monitor

- Deploy da versão 1.0.1 no Pages. https://github.com/Saralapa/comparador-produtos/actions/runs/47261935855
- Monitor rodando automaticamente depois desse deploy. https://github.com/Saralapa/comparador-produtos/actions/runs/47262041466
- Monitor rodado manualmente. https://github.com/Saralapa/comparador-produtos/actions/runs/46569208402

Docker e versão

- Imagem publicada com a tag 1.0.1. https://github.com/Saralapa/comparador-produtos/actions/runs/47262449687
- Pacote no ghcr. https://github.com/Saralapa/comparador-produtos/pkgs/container/comparador-produtos
- Release. https://github.com/Saralapa/comparador-produtos/releases/tag/v1.0.1

## Como rodar na máquina

Precisa do Node 24.

```bash
npm install
npm run dev
```
