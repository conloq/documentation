# Geral

Documentação geral do projeto Mash: decisões, requisitos e artefatos transversais.

## Sobre o projeto

**Plataforma de Monitoramento da Etapa de Mosturação na Fabricação de Cerveja Artesanal**

Projeto Integrador: Desenvolvimento de Software Multiplataforma, FATEC Registro (2026).

O Mash propõe uma plataforma para apoiar pequenos produtores de cerveja artesanal no acompanhamento da mosturação, no teste de iodo e na rastreabilidade das análises. O que entra em cada semestre é decidido na [decisão de recorte](#decisões-técnicas-relevantes) e no roteiro [`conloq/documentation#56`](https://github.com/conloq/documentation/issues/56).

> **Status:** a Sprint atual, as datas e a situação de cada entrega estão no roteiro [`conloq/documentation#56`](https://github.com/conloq/documentation/issues/56) e no board (Project "Mash" da org `conloq`). Este arquivo não copia esses dados.

## Papéis ágeis (GAPS)

| Papel | Responsável | Atribuições |
|---|---|---|
| **Product Owner (PO)** | IA: Team Lead (agente de IA do projeto) | Gestão e refinamento do backlog, priorização das issues (MoSCoW), validação dos critérios de aceite e atualização do Project |
| **Product Manager (PM)** | Haimon Cugler Vieira | Visão de produto, decisões de escopo, aprovação de prioridades e responsabilidade final das entregas |
| **Scrum Master (SM)** | Haimon Cugler Vieira (rotativo) | Facilitação do processo ágil, cerimônias (planning, review, retrospectiva), remoção de impedimentos e organização do quadro |
| **Desenvolvedores** | Todos os integrantes (incluindo PO e SM) | Implementação, testes, revisão por pares e documentação |

> Papéis de PO e SM são rotativos entre os ciclos do projeto. A IA atua como apoio de gestão e revisão; todas as decisões finais passam pelo PM.

## Equipe

| Integrante | Área |
|---|---|
| João Alexandre Pinto Camargo | Backend e deploy da API |
| Jocieli Pontes Domingues da Silva | Artigo e documentação |
| Kevin da Silva Oliveira | Design |
| Haimon Cugler Vieira | Frontend, Backend e gestão do projeto |

## ODS (Objetivos de Desenvolvimento Sustentável)

- **ODS 9** (Indústria, Inovação e Infraestrutura): alternativa de automação acessível para pequenos produtores
- **ODS 12** (Consumo e Produção Responsáveis): potencial redução de desperdício e melhoria de rendimento (a validar)

## Canvas (Modelo de Negócio)

Disponível em `artefatos_projeto.pdf`, seção 3 (Figura 5). Detalha os nove blocos: parceiros, atividades, recursos, proposta de valor, relacionamento, canais, segmentos, custos e receitas.

## Pesquisa de usuário (IHC)

O [Mapa de Empatia hipotético e o template da disciplina](../ihc/README.md) estão publicados. As entrevistas, evidências e personas derivadas da pesquisa continuam pendentes na [#77](https://github.com/conloq/mash/issues/77).

## SWOT

Na issue conloq/mash#52 (Canvas completo e SWOT, fechada).

## Roteiro de Execução

Sprints, épicos, decisões vigentes e o DoD do projeto estão no roteiro [`conloq/documentation#56`](https://github.com/conloq/documentation/issues/56), a fonte de verdade (antigo `conloq/mash#66`). Status, Sprint e responsável de cada issue estão no board (Project "Mash" da org `conloq`). Este arquivo não copia esses dados.

## Regras de trabalho

### Fluxo da issue ao Done

O fluxo está em [`conloq/.github/FLUXO.md`](https://github.com/conloq/.github/blob/main/FLUXO.md) e, para quem implementa, em [`EXECUCAO-AGENTE.md`](https://github.com/conloq/.github/blob/main/EXECUCAO-AGENTE.md). O DoD de todo PR está na seção "DoD do projeto (todo PR)" da [#56](https://github.com/conloq/documentation/issues/56).

### Prioridades (MoSCoW, aulas 03 e 09 de GAPS)

| Campo Priority | Label | Significado |
|---|---|---|
| High | `scope:must-have` | Sem isto a demonstração para a banca falha |
| Medium | `scope:should-have` | Importante, mas o sistema funciona sem; é o primeiro a sair se faltar tempo |
| Low | `scope:could-have` ou `scope:wont-have` | Só depois de Must e Should prontos; Won't fica para o próximo semestre |

O tipo vai em `type:feature` ou `type:bugfix` (aula 09), ao lado de `enhancement`, `bug` e `documentation`.

### Tipos de tarefa

Feature, Bug, Improvement, Research, Documentation, Design, Test

## Boas práticas para uso de IA

- Não utilizar código sem entender seu funcionamento
- Revisar todo código gerado antes de commit
- Não inserir credenciais em ferramentas de IA
- Validar referências acadêmicas nas fontes originais
- Não utilizar referências, resultados ou funcionalidades inventados pela IA
- IA é ferramenta de apoio, não substituição da análise da equipe

## Ferramentas de IA por área

Recomendação da equipe, não obrigação (31/12/2026). Como instalar e configurar: [guia de instalação](https://github.com/conloq/ai-stack/blob/main/GUIA-INSTALACAO.md). Lista completa e alternativas: [`conloq/ai-stack`](https://github.com/conloq/ai-stack#readme).

| Área | Ferramenta | Uso |
|---|---|---|
| Artigo | Oleafly | Escrita em LaTeX, compilação e envio ao GitHub, com IA opcional |
| Design/Frontend | Orca | Anotar a tela e pedir o ajuste à IA, componentes, responsividade |
| Backend | Orca | APIs, banco, debug e testes |

O Orca usa a IA da conta de cada pessoa: Claude Code, Codex ou Copilot CLI.

## Convenção de commits

```text
<tipo>(<escopo>)?: descrição curta da alteração
```

Tipos: `feat`, `fix`, `refactor`, `test`, `docs`, `style`, `chore`, `build`, `ci`, `perf`, `revert`.

### Regras

- Descrição curta e objetiva
- Verbo de ação claro
- Não incluir credenciais
- Relacionar à issue quando aplicável
- Evitar misturar frentes diferentes
- Revisar e testar antes de commit
- **Nunca commitar direto na `main`**: branch `<tipo>/<número da issue>-<descrição-curta>` + Pull Request. Em todos os repos do Mash, o merge exige o CI verde onde houver; aprovação não é obrigatória desde 13/12/2026 (ver [FLUXO.md](https://github.com/conloq/.github/blob/main/FLUXO.md)).
- **Modelo de Pull Request:** todo PR novo já abre com o modelo da organização, que fica em [`conloq/.github`](https://github.com/conloq/.github#modelo-de-pull-request). Ele traz a issue relacionada (`Closes #N` para issue do mesmo repo; `Closes conloq/<repo>#N` para outro repo), o que mudou, os critérios com evidência, as docs, os checks rodados e o DoD. Marque só o que foi feito e anexe a evidência (JSON no backend, captura de tela no frontend).
- **Automação de revisão/segurança:** CodeRabbit pode comentar e CodeQL pode reportar alertas. Eles não substituem a política de integração; confira no GitHub ao vivo quais checks, resolução de conversas, proteções e rulesets realmente se aplicam. `CODEOWNERS` pode indicar responsáveis, mas só exige revisão quando a proteção vigente assim determinar.

## Decisões técnicas relevantes

Espelho parcial da seção "Decisões vigentes" do roteiro [`conloq/documentation#56`](https://github.com/conloq/documentation/issues/56) (antigo `conloq/mash#66`), copiado em 21/10/2026; em caso de divergência, vale a #56. Os números `#N` da tabela são do `conloq/mash`.

| Decisão | Situação | Issue |
|---|---|---|
| Migração para API REST | Em andamento; o legado `conloq/mash` não é publicado | #30 |
| JWT e Argon2id | Implementados no Back-End | #38 |
| Fonte do schema | **Migrations do Sequelize** (12/10): `npm run db:migrate` antes de `npm start` e a cada deploy; o bootstrap atual já não usa `Connection.sync()` | #71, #66 |
| Nomes | JSON em camelCase (`userId`, `recipeId`, `urlImage`, `createdAt`); banco em **snake_case** nas tabelas e colunas (`user_id`, `recipe_id`, `url_image`, `created_at`), ligados por `define: { underscored: true }`, sem código de tradução (08/10/2026, reafirmada em 15/10/2026; a regra de 13/10, banco em camelCase, foi revertida); tabelas atuais `users`, `recipes`, `temperatures` e `sessions` (tabela técnica do armazenamento de sessão); `lots` planejada e `analyses` sem migration na `main`; rotas em inglês, coleção no plural, `/user` singular, `login` à parte, parâmetro `:id` | #30, #71 |
| Padrão de resposta | Sucesso `{ "message": "..." }` (+ entidade nomeada), erro `{ "error": "..." }` em pt-BR, sem wrapper `data`; `DELETE` responde 204 sem corpo | #30, #41 |
| Recurso alheio | O mesmo 404 de recurso inexistente | #38 |
| Portas | Frontend **4000**, API **8080** | #6 |
| Frontend chama a API | O frontend Next.js chama a API direto do navegador com `Authorization: Bearer`; o JWT fica no `localStorage` e a API libera a origem em `FRONTEND_URL` (28/10/2026, substitui a sessão no servidor de 24/10; a tabela `sessions` foi removida) | #6, #66 |
| Hospedagem | Render gratuito para API e frontend; MySQL gratuito externo no TiDB Cloud (`#68`); imagens no Cloudinary (13/10, substitui Railway; banco revisto em 24/10) | #61, #68, #69 |
| Escopo do depósito | 14 rotas planejadas em 3 grupos reais: receitas, rampas e lotes | #66 |
| Recorte de 21/10/2026 | Teste de iodo somente como simulação no frontend neste semestre, com cena obrigatória no pitch e sem etiqueta de simulação na cena; não exigir captura, persistência, consulta, histórico ou análise reais no depósito. Upload e armazenamento de imagem, análise com OpenCV, protocolo de validação (#21) e temperatura por dispositivo ficam no backlog do próximo semestre | #9, #10, #21, #25, #28, #33, #34, #36, #66 |
| Campos de temperatura | Limitados a 0–100 °C, com mínimo nunca maior que máximo, nas rotas e telas reais de rampas; a simulação de iodo não exige API | #32, #86, #97 |
| IA generativa no classificador | Não decide o resultado | #34 |
| Testes automatizados | Fora do escopo do depósito: validação manual registrada na #41; pipeline de CI fica para depois (15/10) | #41, #94 |
| Legado `cervejaria` | Banco do app antigo, documentado como registro em `conloq/database`; a API usa o banco `mash` | #30 |

## Evidências atuais de código e banco

A conferência de 21/10 compara o banco local com as migrations da `main` do Back-End: três tabelas de negócio, 25 colunas, duas FKs e três migrations naquele momento, sem divergências estruturais nos atributos conferidos. Depois disso, a `main` criou e removeu `sessions` (24/10 e 28/10) e acrescentou `lots` (29/10) e `login_history` (02/11); essas duas ainda não foram conferidas em banco. [Metadados, comparação e limites](../database/evidencias/README.md).

Detalhe de receita, rotas em inglês e nomes físicos snake_case já existem na main auditada. Estado das pendências de lotes, rampas, perfil e deploy deve ser consultado nas issues; tabelas históricas de bugs não substituem a evidência do código atual.
