# Avaliação da Entrega 9 - Release Candidate

## Identificação

- Equipe: es2-2026_2-equipe-3
- Projeto: SIGTCC — Sistema de Gestão Centralizada de TCC
- Entrega: 9 - Release Candidate
- Repositório confirmado pela configuração: `IFSC-ES2/es2-2026_2-equipe-3`
- Pull request avaliado: [#310](https://github.com/IFSC-ES2/es2-2026_2-equipe-3/pull/310), `entrega-9` → `main`.
- Versão avaliada: `d26d4e2`, merge do PR #310 em 18/11/2026 às 22h14 (UTC−3); HEAD da branch `entrega-9` em `a2b065e`.
- Prazo: 18/11/2026.
- Release esperada: `v1.0.0-rc.1`
- Observação: o PR #326, também de `entrega-9`, integrado em 23/11/2026 (migração do staging para Azure), é posterior ao prazo e à tag e não foi considerado; tampouco segue o rito de recuperação. Ajustes da Entrega 10 na `main` também não foram creditados.

## Documentos Consultados

- `README.md`, `USO-IA.md`, `.github/PULL_REQUEST_TEMPLATE.md` e workflows em `.github/workflows/`.
- `docs/entregas/release-candidate.md`, `docs/RETROSPECTIVA.md`, `docs/ACEITACAO.md`, `docs/ROTEIRO-DEMONSTRACAO.md` e `docs/relatorio-de-bugs.md`.
- `docs/DEPLOY.md`, `docs/staging.md`, `docs/ARQUITETURA.md`, `docs/ci.md`, `docs/fluxo-de-trabalho.md`, `docs/METRICAS.md`, `docs/riscos.md` e `docs/PADROES-DE-PROJETO.md`.
- `docs/metricas/M-01.md` a `M-06.md`.
- `docs/adrs/ADR-0001.md` a `ADR-0014.md`.
- Contratos de dados das US01, US02, US04, US05, US06 e US07.
- `SIGTCC/scripts/smoke-test.sh`, `SIGTCC/scripts/seed-demo.sh`, `SIGTCC/docker-compose.yml` e `SIGTCC/docker-compose.prod.yml`.
- Testes e código de `SIGTCC/backend/` e `SIGTCC/frontend/`.
- PR #310, issues #253 a #282, checks do GitHub Actions, rulesets e [release `v1.0.0-rc.1`](https://github.com/IFSC-ES2/es2-2026_2-equipe-3/releases/tag/v1.0.0-rc.1).

## 1. Descrição — Resumo da Entrega

O escopo final da RC compreende US01 a US07: autenticação e perfis; cadastro, catálogo e filtragem de orientadores; solicitação e aceite/recusa de orientação; calendário de prazos; submissão de entregas por link HTTPS; e avaliação/parecer das entregas. A US08 — bancas —, o acervo público, o upload de arquivos, as notificações e as integrações externas foram mantidos fora do MVP (`README.md:5–27`; `docs/entregas/release-candidate.md`, seções 1 e 4; `docs/RETROSPECTIVA.md`).

A equipe entregou uma RC tecnicamente substancial: fluxo ponta a ponta, Keycloak, autorização por papel/propriedade, hardening de 21 dos 22 bugs triados, testes, CI em PRs e na `main`, staging acessível e reproduzível, roteiro de demonstração e release marcada como pré-release no merge. As principais ressalvas são a divergência entre o smoke test e o ciclo de reenvio declarado na aceitação, a ausência do comentário do parecer no painel do aluno, a cobertura não reproduzível pelo fluxo documentado e o documento-mestre da RC ainda com campos a preencher na tag.

## 2. Itens Obrigatórios da Entrega

### 2.1 Revisão final e retrospectiva do projeto

- **Atendido:** `docs/RETROSPECTIVA.md` compara “planejado na Inception × efetivamente entregue” (US01 a US10), justifica as mudanças de escopo com referência aos ADRs e registra retrospectiva sobre processo, colaboração, riscos, qualidade, previsibilidade e lições aprendidas.
- **Parcialmente atendido:** a seção “Resultado Final da Entrega 9” do documento-mestre da RC permanece vazia na tag (A1).

#### A1 — Documento-mestre da RC não foi fechado na tag

- **Categoria:** documentação e processo.
- **Relevância:** média.
- **Evidência:** `docs/entregas/release-candidate.md:219–226` contém PRs como “Em revisão” e responsáveis/checks `_A preencher_`; `:266–268` mantém “Seção a preencher ao encerrar a Entrega 9”. O PR #310 já estava integrado e a tag publicada em `d26d4e2`.
- **Impacto:** reduz a rastreabilidade do marco e contradiz a conclusão de uma release candidate consolidada.
- **Recomendação:** fechar a tabela de PRs, checks, responsáveis e resultado final antes de criar a tag, validando que não restam placeholders.

### 2.2 MVP completo e integrado

- **Atendido:** US01–US07 possuem endpoints, telas, contratos e testes correspondentes; a matriz de rastreabilidade está em `docs/entregas/release-candidate.md` e `docs/ACEITACAO.md`. Os itens fora do MVP estão declarados.
- **Parcialmente atendido:** o comentário do parecer (US07) não é exibido ao aluno (A2).

#### A2 — Comentário do parecer não aparece no painel do aluno

- **Categoria:** aderência funcional e qualidade de implementação.
- **Relevância:** média.
- **Evidência:** `EntregaService.java` inclui o parecer na resposta; `SIGTCC/frontend/src/paginas/SubmissaoEntrega/index.tsx:155–224` renderiza status, data e link, mas não `entregaAtual.parecer.comentario`.
- **Impacto:** o aluno acompanha o resultado, mas não vê a justificativa do orientador, especialmente quando são necessários ajustes.
- **Recomendação:** exibir o comentário no painel e acrescentar teste de componente e de aceitação para os estados aprovado, reprovado e ajustes necessários.

### 2.3 Hardening do sistema

- **Atendido:** `docs/relatorio-de-bugs.md:13–67` registra 22 achados, 21 corrigidos e apenas BUG-15 residual, com correções de autorização, concorrência, validação, erros e migrations. As correções têm issues e PRs próprios (por exemplo, BUG-16 em #265/#268), revisões registradas e limitações conhecidas no README, na release e nos ADRs.
- **Parcialmente atendido:** a limitação residual do seed é transparente, mas permanece (A3).

#### A3 — Limitação residual do seed com IDs fixos

- **Categoria:** qualidade técnica.
- **Relevância:** baixa.
- **Evidência:** `V5__seed_professores_e_turma_vigente.sql` usa IDs fixos e é seguro apenas em banco novo, conforme relatório de bugs, README e ADRs (BUG-15).
- **Impacto:** o defeito não impede bancos novos nem o staging, mas pode sobrescrever dados em banco preexistente.
- **Recomendação:** substituir o seed por inserção idempotente baseada em chave natural em uma migration futura, sem alterar migration já aplicada.

### 2.4 Integração contínua obrigatória

- **Atendido:** os workflows de backend, frontend, imagens Docker, documentação e formatação executam em pull requests e em push na `main` e nas branches `entrega-*`; incluem build, testes, `actionlint` e checagem de formatação. Os checks do PR #310 passaram e os runs de push em `d26d4e2` terminaram com sucesso. O ruleset da `entrega-9` exige quatro checks nomeados, e o da `main` exige o check de arquivos essenciais.
- **Parcialmente atendido:** a documentação afirma cinco checks obrigatórios, enquanto a ruleset lista quatro; a cobertura declarada não é reproduzível pelo comando documentado (A4). Não foi possível reproduzir localmente testes e build sem instalar dependências; os checks remotos são a evidência de execução.

#### A4 — Cobertura declarada não é reproduzível pelo fluxo documentado

- **Categoria:** testes, métricas e documentação.
- **Relevância:** média.
- **Evidência:** `docs/ACEITACAO.md` declara cobertura backend superior a 90%, mas `build.gradle` não configura JaCoCo nem relatório equivalente para o comando documentado `./gradlew test`.
- **Impacto:** os checks remotos são positivos, mas a origem do percentual de cobertura não pode ser verificada.
- **Recomendação:** versionar a configuração de cobertura, o comando reproduzível e o artefato vinculado ao commit avaliado; alinhar a documentação dos checks obrigatórios às rulesets.

### 2.5 Testes de aceitação

- **Atendido:** AT-01 a AT-07 estão definidos, associados às histórias e aos contratos de dados, com resultados registrados e smoke test versionado.
- **Parcialmente atendido:** o smoke test não executa o ciclo de ajustes e reenvio que a documentação declara coberto (A5).

#### A5 — Smoke test não comprova o ciclo completo de ajustes e reenvio

- **Categoria:** testes e verificação.
- **Relevância:** média.
- **Evidência:** `SIGTCC/scripts/smoke-test.sh:139–144` registra parecer de ajustes sem comentário e depois aprova diretamente, sem executar comentário de ajustes, reenvio do link e aprovação final. `docs/ACEITACAO.md`, seção 5.1, atribui às verificações 17–22 a cobertura desse ciclo.
- **Impacto:** a evidência automatizada é menor que a conclusão documental; uma regressão no reenvio pode não ser detectada.
- **Recomendação:** tornar o smoke test fiel à matriz, incluindo comentário obrigatório, reenvio após `AJUSTES_NECESSARIOS`, atualização do link e aprovação posterior.

### 2.6 Ambiente de execução acessível

- **Atendido:** em 23/11/2026, `https://sigtcc.cobbler-albacore.ts.net` respondeu HTTP 200. `docs/staging.md` e `docs/DEPLOY.md` trazem URLs, credenciais sintéticas, `seed-demo.sh`, Compose de produção, procedimento de reinício e rollback e execução local.
- **Parcialmente atendido:** na versão avaliada, o staging depende da máquina de um integrante (A6).

#### A6 — Staging acessível, mas dependente de infraestrutura pessoal

- **Categoria:** deploy e operação.
- **Relevância:** baixa.
- **Evidência:** `docs/staging.md:149–157` e `docs/DEPLOY.md:214–218` registram dependência do computador, do Docker e do Tailscale do responsável.
- **Impacto:** o requisito de ambiente acessível é atendido no momento observado, mas a disponibilidade até a apresentação e a defesa não é independente da equipe.
- **Recomendação:** hospedar em infraestrutura persistente ou documentar responsável, janela de disponibilidade, monitoramento e alternativa de validação local.

### 2.7 Revisão final da documentação

- **Atendido:** README, deploy, staging, arquitetura com diagramas C4, ADRs 0001 a 0014, padrões OO, métricas M-01 a M-06, riscos e `USO-IA.md` foram revisados, com indicação clara do MVP entregue.
- **Parcialmente atendido:** o documento-mestre da RC não foi fechado na tag (A1).

### 2.8 Preparação para apresentação final

- **Atendido:** `docs/ROTEIRO-DEMONSTRACAO.md` traz o roteiro, `seed-demo.sh` e `docs/staging.md` preparam dados e usuários de teste, a versão está identificada por `v1.0.0-rc.1`, e limitações e riscos residuais estão documentados.

### 2.9 Fluxo de trabalho evidenciado no repositório

- **Atendido:** branches por issue foram integradas à `entrega-9` por PRs revisados (inclusive com `CHANGES_REQUESTED`), e o PR #310 foi aprovado, teve checks verdes e foi integrado por merge commit. A API confirmou o ruleset da `entrega-9`, que exige PR, uma aprovação, merge commit, resolução de threads e quatro checks, e o ruleset `Merges` da `main`, que exige PR, aprovação e o check de arquivos essenciais.
- **Parcialmente atendido:** a atividade concentrou-se em 17–18/11, e a documentação dos checks obrigatórios diverge da ruleset (A4).

### 2.10 Release Candidate

- **Atendido:** a release `v1.0.0-rc.1`, marcada como pré-release, aponta para `d26d4e2` e foi publicada às 22h25 de 18/11, dentro do prazo. As notas trazem funcionalidades do MVP, mudanças desde `v0.4.0` (correções, infraestrutura, documentação), qualidade, limitações conhecidas e o endereço do staging.

### 2.11 Registro de contribuição individual

- **Atendido:** `docs/entregas/release-candidate.md`, seção 11, registra por integrante as atividades com issues, PRs, commits e revisões.
- **Parcialmente atendido:** a tabela de PRs e responsáveis do mesmo documento contém pendências (A1).

#### Análise das Contribuições Individuais

Notas de contribuição são distintas da nota coletiva. Foram consideradas relevância, oportunidade, periodicidade, responsabilidades, integração, revisões e comunicação rastreável; não são calculadas por contagem bruta de commits.

- **Damares do Socorro Gonçalves Gaia:** trabalhou em arquitetura, ADRs, retrospectiva, roteiro, correção do BUG-09 e resolução de conflitos, com revisão técnica rastreável (`CHANGES_REQUESTED` e aprovação do PR #258). Contribuição substancial e alinhada ao papel, concentrada principalmente em 17–18/11.

- **Eduardo Cardoso Oliveira:** coordenou a RC, com documento-mestre, CI, staging, testes e correções (BUG-14, BUG-18, BUG-21), além de revisões e autoria do PR final. Atuação ampla e integradora, apesar da concentração no fechamento.

- **Marcus Jhuan Epifanio Lima:** fez correções de frontend, calendário e perfil, testes e participação documental. Contribuição técnica relevante, porém concentrada em 17/11 e com pouca evidência de revisões próprias.

- **Talles Souza da Cruz:** a maior atuação técnica e integradora, com relatório de bugs, hardening do backend, testes, contratos, revisões e aprovação e integração do PR final. Houve concentração, mas também substância e colaboração rastreável.

- **Willian Ferreira dos Santos:** trabalhou em backlog, riscos, métricas, governança, correção do BUG-16 e revisões. Contribuição coerente com Scrum Master/QA, concentrada em 18/11 e predominantemente documental.

**Colaboração e limites:** a concentração em 17–18/11 é fato rastreável; o uso sistemático de PRs por issue, com revisões cruzadas, reduz seu efeito sobre a integração.

## 3. Critérios de Avaliação (10 pts)

### Nota da Entrega

| Critério                                                         |   Máximo |    Nota |
| ---------------------------------------------------------------- | -------: | ------: |
| Revisão final e retrospectiva, com escopo comparado ao planejado |      1,0 |     0,9 |
| MVP completo, integrado e demonstrável                           |      2,0 |     1,8 |
| Hardening, correções e limitações documentadas                   |      1,0 |     0,9 |
| CI em PRs e no ramo principal, com testes e checks               |      1,5 |     1,4 |
| Testes de aceitação definidos, associados e executados           |      1,5 |     1,1 |
| Ambiente acessível ou reprodutível, com instruções e credenciais |      1,0 |     0,8 |
| Documentação final revisada                                      |      1,0 |     0,7 |
| Fluxo de trabalho, checks, merge e release `v1.0.0-rc.1`         |      1,0 |     0,9 |
| **Total**                                                        | **10,0** | **8,5** |

### Justificativa da Nota

**Nota coletiva: 8,5/10,0.** A equipe entregou o MVP final declarado (US01–US07) com arquitetura coerente, autenticação e autorização, hardening abrangente e rastreável por issues e PRs, CI completo em PRs e na `main` com checks obrigatórios, staging acessível com dados e credenciais, roteiro de demonstração e release pré-release correta. O fluxo Git foi rastreável, com PRs por issue, revisões, merge commit e tag no merge.

Os descontos concentram-se no documento-mestre da RC com placeholders na tag (A1), na ausência do comentário do parecer no painel do aluno (A2), na cobertura não reproduzível (A4), no smoke test que não comprova o ciclo de reenvio declarado (A5) e na dependência do staging em máquina pessoal (A6).

### Notas Individuais

Escala 0–10, considerando conteúdo, relevância, aderência às responsabilidades, periodicidade/oportunidade, integração, revisão, comunicação e apoio aos colegas; não são proporcionais à contagem de commits.

| Integrante                        | Nota individual | Justificativa resumida                                                                                     |
| --------------------------------- | --------------: | ---------------------------------------------------------------------------------------------------------- |
| Damares do Socorro Gonçalves Gaia |         **9,2** | Arquitetura, ADRs, retrospectiva, roteiro, BUG-09 e revisão técnica; concentrada em 17–18/11.              |
| Eduardo Cardoso Oliveira          |         **9,5** | Coordenação da RC, CI, staging, testes, correções, revisões e autoria do PR final; concentração no fechamento. |
| Marcus Jhuan Epifanio Lima        |         **8,3** | Correções de frontend, calendário e perfil, com testes; concentrado em 17/11 e com poucas revisões.         |
| Talles Souza da Cruz              |         **9,6** | Relatório de bugs, hardening backend, testes, contratos, revisões e integração do PR final.               |
| Willian Ferreira dos Santos       |         **8,8** | Backlog, riscos, métricas, governança e revisões; predominantemente documental e concentrado em 18/11.     |

### Notas Compostas por Integrante

A nota composta da Entrega 9 combina 30% da nota coletiva e 70% da contribuição individual, com peso 10 para a entrega, em continuidade ao registro das Entregas 5–8. A média parcial está registrada em `NOTAS.md`.

`nota composta = (nota coletiva × 0,30) + (nota individual × 0,70)`

| Integrante                        | Coletiva | Individual |                              Cálculo | Nota composta |
| --------------------------------- | -------: | ---------: | -----------------------------------: | ------------: |
| Damares do Socorro Gonçalves Gaia |      8,5 |        9,2 | `(8,5 × 0,30) + (9,2 × 0,70) = 8,99` |       **9,0** |
| Eduardo Cardoso Oliveira          |      8,5 |        9,5 | `(8,5 × 0,30) + (9,5 × 0,70) = 9,20` |       **9,2** |
| Marcus Jhuan Epifanio Lima        |      8,5 |        8,3 | `(8,5 × 0,30) + (8,3 × 0,70) = 8,36` |       **8,4** |
| Talles Souza da Cruz              |      8,5 |        9,6 | `(8,5 × 0,30) + (9,6 × 0,70) = 9,27` |       **9,3** |
| Willian Ferreira dos Santos       |      8,5 |        8,8 | `(8,5 × 0,30) + (8,8 × 0,70) = 8,71` |       **8,7** |

## 4. Observações

### Observações sobre Uso de IA

`USO-IA.md` possui seção explícita `## Entrega 9 (Release Candidate)` a partir da linha 564, organizada por integrante, com ferramenta, período, artefatos, aproveitamento/adaptação e validação. Os registros citam documentos e código existentes, como release candidate, retrospectiva, métricas, bugs, workflows, staging, testes e ADRs. O tipo de apoio declarado — estruturação, análise, geração de rascunhos, código/testes e revisão — é compatível com os artefatos e com o histórico de PRs.

**Conclusão explícita:** `USO-IA.md` é **compatível em grande parte** com os artefatos da Entrega 9; não foi encontrada evidência suficiente de uso de IA não declarado. A declaração é detalhada e rastreável, embora algumas validações dependam de afirmações da equipe, sem artefato independente para cada execução.

### Recomendações para a Equipe

- Fechar o documento-mestre da RC e remover todos os placeholders antes da publicação da tag.
- Exibir o comentário do parecer no painel do aluno e cobrir o comportamento com testes.
- Alinhar o smoke test à matriz de aceitação, incluindo ajustes, reenvio e aprovação posterior.
- Configurar e versionar a geração de cobertura, vinculando relatório e comando ao commit avaliado.
- Corrigir a divergência entre a documentação dos checks obrigatórios e as rulesets.
- Manter o staging acessível até a apresentação final e a defesa, com procedimento de fallback reproduzível.
- Substituir o seed com IDs fixos por inserção idempotente em migration futura.
