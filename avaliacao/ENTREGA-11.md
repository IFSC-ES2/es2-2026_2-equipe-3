# Entrega 11 — Defesa Técnica — Equipe 3

## Identificação

- Equipe: es2-2026_2-equipe-3
- Projeto: SIGTCC — Sistema de Gestão Centralizada de TCC
- Integrantes: Damares do Socorro Gonçalves Gaia, Eduardo Cardoso Oliveira, Marcus Jhuan Epifanio Lima, Talles Souza da Cruz, Willian Ferreira dos Santos
- Data da defesa: 26/11/2026

## Perguntas individuais

### Damares do Socorro Gonçalves Gaia

**DA1. Arquitetura e modularização (4.3) — implementação própria.**

*Objetivo da pergunta:* verificar se entende a renovação de token que implementou no frontend: o critério de renovação, onde os tokens ficam guardados (`sessionStorage`) e o caso de concorrência de várias requisições recebendo 401 ao mesmo tempo, que separa uma implementação robusta de uma ingênua.

No commit `a3d573c` você alterou a forma como o frontend lida com o token de acesso. Explique quando e como o token é renovado, onde os tokens ficam guardados e que risco essa escolha traz. O que acontece se várias requisições falharem por autenticação ao mesmo tempo?

- **Resposta esperada:** antes de enviar, se não há *access token* válido mas há *refresh token*, chama `renovarToken`; se a resposta for 401, renova e repete a requisição uma vez; se a renovação falhar, faz `logout` e redireciona para `/login`. Os tokens ficam no `sessionStorage`, acessível a scripts da página (risco de XSS, registrado na ADR-0014). Com três 401 simultâneos, cada chamada dispara sua própria renovação; se o Keycloak rotacionar o *refresh token*, as renovações concorrentes podem invalidar umas às outras. Solução: compartilhar uma única promessa de renovação em andamento.

- **Nota:** 0

**DA2. Análise e gestão de riscos (3.3) — geral, situação hipotética.**

*Objetivo da pergunta:* avaliar se, como autora da ADR-0013, sabe analisar as consequências da própria decisão (links externos no lugar de upload): classificar o risco de alteração ou perda do conteúdo entregue e propor mitigações sem reverter a decisão.

Você escreveu a ADR-0013, que trocou o upload por links externos. Suponha que um aluno entregue o link de um documento no Google Drive dentro do prazo e o altere depois, ou que o link deixe de funcionar antes da banca. O sistema detecta isso? Classifique o risco e proponha mitigações que não reintroduzam o upload.

- **Resposta esperada:** não detecta: o sistema guarda só a URL e a data de envio (`enviadoEm`); a validação exige HTTPS, mas não verifica conteúdo nem disponibilidade. Riscos: integridade (conteúdo alterado depois do prazo) e disponibilidade (link quebrado ou com permissão errada), com impacto alto na avaliação. Mitigações: exigir link de versão fixa (por exemplo, *release* ou *commit* em repositório, ou link de revisão do documento), registrar um *hash* ou cópia do PDF informado pelo orientador no parecer, verificação periódica de disponibilidade, regra institucional de não alteração após o prazo e registro do risco com responsável e gatilho.

- **Nota:** 3

### Eduardo Cardoso Oliveira

**ED1. Reengenharia (7.3) — implementação própria.**

*Objetivo da pergunta:* verificar se, como autor da REF-1, sabe provar que a reengenharia preservou o comportamento. As cópias de `normalizarErro` divergiam, então a unificação obrigou a escolher uma política; a pergunta verifica se percebe isso e se a escolha foi consciente e testada.

No commit `1ca665b` (REF-1) você extraiu um módulo comum de tratamento de erros da API no frontend. Que problema de design motivou a extração? Mostre o antes e o depois. As cópias que você unificou se comportavam da mesma forma? Como provou que o comportamento visível ao usuário foi preservado?

- **Resposta esperada:** antes, `lerErro`, `garantirResposta` e `normalizarErro` estavam em `orientadorService.ts` e `solicitacaoService.ts`, e `ApiError` vivia no serviço de orientadores (outros módulos o importavam de lá). A cópia de orientadores substituía qualquer 409 por "Este e-mail já está cadastrado" e qualquer 404 por "Orientador não encontrado"; a de solicitações não substituía nada. Depois, `apiErro.ts` (97 linhas) concentra o tratamento, e os serviços só associam a mensagem do domínio. Preservação: `apiErro.test.ts` e os testes dos serviços e páginas antes e depois; métricas de duplicação (140 -> 0 linhas) e cobertura de `src/utils/` (6,14% -> 25,84%). Deve dizer qual política ficou para 404 e 409 e reconhecer que unificar mudou o comportamento de um dos lados.

- **Nota:** 3

**ED2. Implantação (6.3) — geral, situação hipotética.**

*Objetivo da pergunta:* avaliar se, como responsável pelo tailnet e pelo domínio do staging, reconhece a dependência do ambiente de contas pessoais (A6 da Entrega 9) e sabe estimar o tempo de recuperação. Verificar também se separa o que está versionado do que depende só dele, isto é, o *bus factor* da infraestrutura.

Você configurou o staging (commits `44348f7`, `dd1ad8e`) e é responsável por parte da infraestrutura em que ele roda. Suponha que, na véspera da banca, uma conta pessoal da qual o staging depende seja desativada ou os créditos da nuvem acabem. Quanto tempo a equipe levaria para restabelecer o staging em outra máquina? O que está versionado e o que depende só de você?

- **Resposta esperada:** Versionados: `docker-compose.prod.yml`, Dockerfiles, `realm-import.json`, `.env.example`, migrações Flyway, `docs/DEPLOY.md` e `docs/staging.md`; as imagens vão para o GHCR. Fora do repositório: contas pessoais (Azure for Students, tailnet), domínio do Funnel, `.env` da VM e regras do NSG. Mudar o domínio exige atualizar `VITE_API_URL` (no build do frontend), `KEYCLOAK_PUBLIC_URL`, `issuer-uri` e os `webOrigins` e `redirectUris` do realm; sem isso, o `iss` do token não confere e o login falha. Os dados do MySQL se perdem sem backup. Mitigação: conta institucional ou compartilhada, segredos documentados num cofre da equipe, roteiro de recriação testado e backup do banco.

- **Nota:** 7

### Marcus Jhuan Epifanio Lima

**MA1. Testes automatizados e manutenção (5.3) — implementação própria.**

*Objetivo da pergunta:* verificar se domina os testes das telas que implementou (o que é simulado, o que é verificado, que defeito pegariam) e se reconhece a lacuna de cobertura dos serviços de `utils/`, que continuam com 0%.

Você criou as telas de submissão e avaliação de entregas e seus testes (commits `e376b06`, `0073deb`). Abra um desses testes: o que é simulado, o que é verificado e que defeito ele pegaria? Qual é a cobertura dos serviços de acesso à API que você escreveu, e por quê?

- **Resposta esperada:** o teste renderiza a página com Testing Library, substitui o serviço de entregas por `vi.mock` e verifica campos, mensagens de erro e validação do link HTTPS, envio e exibição do parecer. Pegaria, por exemplo, um link `http://` aceito ou uma mensagem de erro não exibida. Como os testes substituem o módulo de serviço inteiro, o código dos serviços nunca é executado; daí a cobertura zero de `utils/orientadorService.ts` e `utils/solicitacaoService.ts`, que a REF-1 começou a corrigir com testes do `apiErro.ts`. Solução: testar os serviços com `fetch` simulado (ou MSW) em vez de simular o módulo.

- **Nota:** 0

**MA2. Qualidade como critérios verificáveis (5.1) — geral, situação hipotética.**

*Objetivo da pergunta:* avaliar se sabe transformar um problema de prazo e fuso horário num critério de qualidade verificável. Verificar se identifica a fonte de verdade (o backend, no fuso da instituição, e não o relógio do navegador) e como testar a regra sem depender do relógio da máquina (`Clock` injetado).

Você corrigiu a data do prazo inicial no `GestaoCalendario` (commit `4d5b93c`). Suponha que um aluno em fuso UTC (ou com o relógio do computador errado) veja a contagem regressiva indicar que ainda há prazo, envie às 22h de Brasília do último dia e o sistema registre a entrega como atrasada. Quem está certo? Formule um critério verificável para prazos e diga como testá-lo.

- **Resposta esperada:** a fonte de verdade é o backend: `dataLimite` é `LocalDate` e o atraso é calculado com `LocalDate.now(clock)` no fuso da instituição (`ClockConfig.FUSO_INSTITUICAO = America/Sao_Paulo`); 22h de Brasília ainda é o último dia, então o backend não marcaria atraso, mas o painel do frontend usa o relógio e o fuso do navegador e pode divergir (além de `new Date("AAAA-MM-DD")` ser interpretado em UTC). Critério: "uma entrega até 23h59min59s do dia-limite no horário de Brasília nunca é marcada como atrasada, independentemente do fuso do cliente". Teste: no backend, `Clock` fixo nos limites (23h59 e 00h00); no frontend, `vi.setSystemTime` e fuso diferente, calculando a contagem a partir da data do servidor.

- **Nota:** 3

### Talles Souza da Cruz

**TA1. Testes automatizados e manutenção (5.3) — implementação própria.**

*Objetivo da pergunta:* verificar se entende como o próprio teste de integração produz e verifica a concorrência e se o lock otimista (`@Version`) resolve o caso. Verificar também se reconhece o cenário residual que o registro de riscos ainda aponta (R07), evitando declarar o risco resolvido.

No commit `e9a0fa6` você corrigiu uma condição de corrida no controle de vagas e, no `7875cec`, criou um teste de integração de concorrência. Qual era a corrida e como a correção a impede? Como o teste produz a concorrência e o que verifica? Resta algum cenário concorrente sem proteção?

- **Resposta esperada:** dois aceites simultâneos podiam ler a mesma quantidade de vagas e consumir a mesma vaga duas vezes (R07). A correção adiciona `@Version` em `PerfilOrientador` (migração V8): lock otimista. O teste dispara dois aceites em *threads* (`ExecutorService`) e usa um ouvinte de teste com `CyclicBarrier(2)` para segurar as duas transações até que ambas tenham lido o perfil, forçando a intercalação; cobre uma vaga para duas solicitações e a mesma solicitação aceita duas vezes, e verifica que as vagas não ficam negativas e que um dos aceites falha com conflito de versão, mapeado pelo `GlobalExceptionHandler`. O lock otimista faz o segundo `UPDATE` encontrar versão diferente e lançar `OptimisticLockingFailureException`. Residual (`docs/riscos.md`): `SolicitacaoOrientacao` não tem `@Version`, então aceitar e recusar a mesma solicitação ao mesmo tempo pode deixá-la `RECUSADA` com a vaga consumida. Correção: `@Version` também na solicitação (nova migração) e teste do cenário.

- **Nota:** 7

**TA2. Plano de evolução (7.4) — geral, situação hipotética.**

*Objetivo da pergunta:* avaliar se sabe planejar a evolução de uma decisão de segurança assumida como dívida (ROPC, ADR-0014) para o fluxo recomendado (Authorization Code com PKCE), identificando o que muda em cada componente e ordenando a migração sem interromper os usuários.

A ADR-0014 adotou o Direct Access Grant (ROPC), desaconselhado pelo OAuth 2.1. Suponha que a coordenação exija, antes de usar o SIGTCC com alunos reais, a troca para Authorization Code com PKCE. O que muda no frontend, no realm do Keycloak e no backend? Em que ordem você faria a migração sem interromper os usuários?

- **Resposta esperada:** frontend: a tela de login própria dá lugar ao redirecionamento ao Keycloak, com geração de `code_verifier` e `code_challenge`, rota de *callback* e troca do código por tokens (de preferência com biblioteca OIDC); o app deixa de manipular a senha. Realm: client público com `standardFlowEnabled`, PKCE obrigatório (S256), `redirectUris` e `webOrigins` corretos, `directAccessGrantsEnabled` desligado ao fim. Backend: praticamente nada, porque já valida JWT como Resource Server (ADR-0012), desde que o `iss` não mude. Ordem: habilitar o novo fluxo em paralelo, migrar o frontend, testar no staging, desligar o ROPC; nova ADR substituindo a 0014. Considerar a personalização do tema do Keycloak para manter a identidade visual.

- **Nota:** 3

### Willian Ferreira dos Santos

**WI1. Estratégia de testes para CI/CD (5.2) — implementação própria.**

*Objetivo da pergunta:* confirmar a autoria sobre os testes da US07 e verificar se ele delimita com precisão o que está comprovado do ciclo “parecer com ajustes -> reenvio -> nova avaliação” e em que nível (unitário, integração ou ponta a ponta), reconhecendo o que falta (A5 da Entrega 9).

Você escreveu o teste de preservação do histórico no reenvio (commit `64a3222`) e os testes de integração da US07 (commits `a55507c`, `c670ff6`). Que partes do ciclo "parecer com ajustes -> reenvio pelo aluno -> nova avaliação" esses testes comprovam e em que nível? O ciclo está comprovado de ponta a ponta? O que falta?

- **Resposta esperada:** no backend, testes de integração com MockMvc cobrem o parecer, o reenvio e a preservação do histórico; no frontend, os testes simulam a API. O *smoke test* por API cobre o caminho feliz até o parecer, sem o ciclo de ajustes. Ninguém exercita o ciclo pela interface com backend e Keycloak reais (A5 da Entrega 9). Proposta: um teste E2E (Playwright) no pipeline, com o realm de teste importado e dados criados pela API, cobrindo o ciclo; e ligar o caso de `ACEITACAO.md` ao teste.

- **Nota:** 0

**WI2. Métricas, estimativa e previsão (3.2) — geral, situação hipotética.**

*Objetivo da pergunta:* avaliar se, como responsável por métricas, sabe usar a velocidade e a taxa de conclusão registradas para prever se um item cabe na sprint. Verificar também se reconhece que a M-05 saltar de 85,3% para 100% por mudança de denominador compromete a previsão.

Suponha que a US08 (bancas, 5 SP) volte para a próxima sprint, junto com a correção do BUG-15. Usando a velocidade e a taxa de conclusão registradas nas métricas do projeto, estime se cabe e diga como o resultado deveria ser registrado. Como a taxa de conclusão do MVP foi calculada no fim do projeto, e isso afeta a previsão?

- **Resposta esperada:** a velocidade variou (por exemplo, 5, 5 e 11 SP nas primeiras sprints, e a Sprint 4 dedicada a bugs e staging); usar a média ou a faixa observada, não o melhor valor, e reservar capacidade para correções. 5 SP cabem dentro da faixa, mas o BUG-15 exige uma nova migração Flyway e testes, o que consome parte da capacidade. Retirar a US08 do denominador faz a taxa subir de 29/34 (85,3%) para 29/29 (100%) sem trabalho adicional; a mudança de escopo deveria ser registrada à parte (variação de escopo) para não mascarar a previsão.

- **Nota:** 3
