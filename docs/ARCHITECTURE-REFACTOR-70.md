# Viaggio — plano de migração arquitetural e auditoria (70 etapas)

**Iniciado em 14/12/2026 • 2/70 concluídas • Produção não alterada.**

## Escopo e regras

- Repositório da aplicação existente: `paulosince/viagens`. O projeto separado `paulosince/ioviaggio` descreve uma fundação ainda sem os fluxos de viagem e fica fora deste escopo.
- Branch isolada: `refactor/architecture-stable-ui`. Base Git imutável: `a8d2ced3a22219fe74a94d8b7ed9c335400d9804` (main consultado em 14/12/2026).
- Adaptação da estrutura de 10 blocos e 70 itens do FonoMundi. Os títulos internos e critérios são específicos para Viaggio; nem todos os subtítulos originais do FonoMundi foram recuperados.
- Refatorar por baixo do capô: não alterar funcionalidades, interface, aparência, navegação, gestos, transições nem animações aprovadas. Não introduzir funcionalidades novas como refatoração.
- Não modificar dados reais, autenticação, infraestrutura, schema, configurações de produção ou publicar a branch de trabalho. Qualquer migração de dados/infra e integração em main requer decisão explícita após validação.
- Obedecer integralmente a [AGENTS.md](../AGENTS.md) e à [fonte canônica Neon](FONTE-CANONICA-NEON.md); nunca usar branch Neon padrão por convenção. A igualdade de IDs não estabelece a equivalência dos dados nem do destino.
- Não remover o caminho de recuperação Supabase, versões dos caches, outbox ou referências a arquivos antes de demonstrar que não são necessários. Legado realmente inativo pode ser movido para deprecated conforme convenção vigente. Nenhuma tabela duplicada será mesclada sem provar correspondência e preservar dados/IDs/vínculos.
- Critério de encerramento de cada etapa: evidência verificável, diff ou artefato de análise, testes pertinentes e limitações registrados; distinguir implementação de teste e teste de validação real. Acompanhar numeração; mínimo de uma etapa fechada por turno quando possível, sem declarar fechamento fictício diante de impedimento. Atualizar este documento e registrar commits; não promover a produção durante o refactor.
- Equivalência exige preservar propriedades observáveis: resultados, ordem das operações, causalidade, comportamento em falhas e concorrência, autorização, dados persistidos e UX. Não presumir equivalência por similaridade de código ou tela final.

## Referência inicial confirmada no Git

| Camada | Evidência estática na revisão-base |
| --- | --- |
| App shell | index.html; style.css; manifest.webmanifest |
| Entradas ativas segundo o código | index.html importa experiments/neon-pilot/app/main-neon.js; login.html e src/login-neon.mjs; src/update-manager-neon.js |
| Dados | experiments/neon-pilot/app/backend-neon.mjs (API_ROOTS compatíveis com documento canônico); router-neon.mjs; neon-identity.mjs |
| Offline/mídia | offline-store-neon.js, media-cache-neon.js, storage-neon.mjs, ticket-offline.mjs, sw.js |
| Legado ainda referenciado | index.html lê outbox legada e direciona para legacy-supabase.html quando pendente; src/main.js e src/offline-store.js |
| Backend/proxies | Cloudflare functions/api/auth e functions/api/media; fontes Neon Functions em experiments/neon-pilot/functions |
| CI | offline-smoke.yml, published-app-smoke.yml, safe-update.yml, supabase-keepalive.yml |
| Cache-base declarado | viaggio-home-v189-edge-to-edge |

Achados iniciais (ainda sem correção):
- A pasta experiments contém módulos executados pela entrada principal. Não é código descartável pelo nome.
- README descreve predominantemente Supabase; divergência entre documentação e entrada atual merece reconciliação.
- main-neon.js importa offline-store-neon.js com uma query de versão, enquanto update-manager-neon.js importa o mesmo caminho com outra query. Pode produzir instâncias ESM distintas; verificar estado e consequências antes de normalizar.
- O workflow published-app-smoke verifica GitHub Pages; isso não estabelece paridade atual com o domínio personalizado. O deploy real deve ser verificado separadamente.
- A auditoria de novembro é histórica, não prova a configuração atual de serviços externos. Nenhum banco, armazenamento, dado de viagem ou dispositivo foi consultado ou alterado neste turno.

## Plano de 70 etapas

### 01 — Preparação e segurança (2/5)

- [x] **01.01 — Criar branch isolada.** Branch criada a partir do SHA-base, sem alteração em main.
- [x] **01.02 — Fixar referência técnica.** Registrar SHA, árvore, entradas, caminhos legados e versão do cache do código-base; distinguir referência Git de deploy real.
- [ ] **01.03 — Baseline funcional.** Inventariar fluxos e resultados aprovados (incluindo casos offline, falhas e compartilhamento) com fixtures sintéticas e evidências.
- [ ] **01.04 — Baseline visual e interacional.** Capturar estados, dimensões, foco, scroll, gestos e animações em navegadores e PWA; documentar casos de referência e tolerâncias.
- [ ] **01.05 — Proteção de dados, testes e rollback.** Definir ambientes isolados, fixtures, backups verificáveis, estratégia de retorno compatível com IndexedDB/outbox e critérios de bloqueio.

### 02 — Modularização (0/6)

- [ ] **02.01 — Inventário de módulos e dependências.** Construir grafo de entradas, imports estáticos/dinâmicos, efeitos colaterais, dependências externas e dependências circulares.
- [ ] **02.02 — Entry points e boot.** Separar orquestração de inicialização, autenticação, recuperação legada e hidratação sem reordenar efeitos.
- [ ] **02.03 — Identidade dos módulos.** Normalizar estratégia de URLs e versões ESM; testar identidade e inicialização única onde exigido, inclusive offline.
- [ ] **02.04 — Decompor o módulo principal.** Extrair responsabilidades de main-neon.js para módulos coesos; testar contratos e sequência de efeitos.
- [ ] **02.05 — Dependências e ciclo de vida.** Explicitar interfaces, injeção de dependências e teardown, eliminar ciclos e listeners duplicados comprovados.
- [ ] **02.06 — Organização e legado.** Separar código ativo, compatibilidade e deprecated após análise de alcançabilidade, precache, recovery e referências externas; não apagar dados.

### 03 — State: Single Source of Truth (0/11)

- [ ] **03.01 — Inventário de estado.** Mapear state, variáveis de módulo, DOM, storage, Maps/Sets, caches, filas e respectivas autoridades.
- [ ] **03.02 — Contrato do estado.** Definir tipos, invariantes, defaults, identidade e propriedade de cada fatia.
- [ ] **03.03 — Instância canônica.** Consolidar estado de aplicação em uma instância por contexto com identidade estável; separar dados persistidos de estado em memória.
- [ ] **03.04 — Encapsulamento.** Eliminar mutações externas não controladas somente após localizar todos os escritores.
- [ ] **03.05 — Actions de domínio.** Centralizar comandos e transições de estado mantendo validação, ordenação e efeitos já observados.
- [ ] **03.06 — Estado normalizado.** Preservar IDs, relações viagem/dia/atividade, membros, anexos e ordem; detectar ambiguidade entre projetos.
- [ ] **03.07 — Estado derivado e selectors.** Derivar contagens, datas, saldos, progresso e visões sem duplicação divergente; comparar resultados.
- [ ] **03.08 — Estado de navegação e UI.** Centralizar seleção, tabs, sheets, decks, scroll e estados de edição sem persistir o que é efêmero.
- [ ] **03.09 — Estado assíncrono.** Modelar loading, erros, cancelamento, corridas, versões, debounce e escritas pendentes explicitamente.
- [ ] **03.10 — Persistência e reidratação.** Definir esquema versionado e reconciliação local/remota preservando outbox e partição por identidade.
- [ ] **03.11 — Invariantes e testes de State.** Provar transições e conservação de dados com casos de múltiplas contas, edições concorrentes e recuperação.

### 04 — Reatividade (0/5)

- [ ] **04.01 — Contrato de subscrição.** Definir subscribe/unsubscribe e notificações por fatia, com comportamento determinístico.
- [ ] **04.02 — Atualizações granulares.** Atualizar somente dependências alteradas; comprovar convergência visual e preservar DOM.
- [ ] **04.03 — Bindings declarativos.** Associar elementos a estado/ações sem duplicar regras de negócio ou ler HTML como fonte de dados.
- [ ] **04.04 — Efeitos, batches e cleanup.** Controlar assinaturas, timers, eventos, hidratação e efeitos fora do render; testar ordem e ausência de duplicações.
- [ ] **04.05 — Testes de reatividade.** Validar edições inline, foco, cursor, scroll, custos de render e estado após navegação e sincronização.

### 05 — Componentização e Stable DOM (0/9)

- [ ] **05.01 — Inventário e contratos de componentes.** Mapear componentes, props, ações, ownership, montagem/atualização/desmontagem.
- [ ] **05.02 — Primitivas Stable DOM.** Definir identidade por chave e atualização pontual sem recriar regiões estáveis.
- [ ] **05.03 — Decks.** Preservar ordem, índice ativo, swipe, scroll e transições dos decks de viagens, arquivos e ingressos.
- [ ] **05.04 — Cards.** Extrair cards/reutilização preservando identidade, fotos, placeholders, estados, ícones e comportamento.
- [ ] **05.05 — Roteiro e agenda.** Componentizar dia, linha agora, atividades, mapa, edição inline e dias passados, mantendo ordem e datas.
- [ ] **05.06 — Formulários e editores.** Preservar digitação, defaults, validação, debounce, autofocus e cancelamento.
- [ ] **05.07 — Sheets, diálogos e overlays.** Padronizar ciclo de vida sem alterar interação, scrim, escopo de scroll ou hierarquia visual.
- [ ] **05.08 — Componentes de mídia e tickets.** Preservar seleção iOS, zoom, formatos, preview, download e estados offline/erro.
- [ ] **05.09 — Regressão dos componentes.** Comparar DOM, interação, render e atualização em todos os estados de referência.

### 06 — Arquitetura espacial e transições (0/6)

- [ ] **06.01 — App Shell persistente.** Definir shell e regiões estáveis (header, conteúdo, tab bar, overlays) sem reconstrução desnecessária.
- [ ] **06.02 — Camadas de UI.** Inventariar z-index, stacking contexts, modais, menus, mapa e sobreposições; preservar hierarquia.
- [ ] **06.03 — Gerenciamento espacial.** Definir viewport, safe areas, scroll containers, tamanho de decks e layout responsivo.
- [ ] **06.04 — Separar navegação e transições.** Desacoplar mudança de rota/estado da animação, preservando histórico e efeitos atuais.
- [ ] **06.05 — Transições e gestos.** Manter CSS como mecanismo quando equivalência de duração, easing, interrupção e gesto for demonstrada.
- [ ] **06.06 — Regressão espacial.** Validar voltar/avançar, rotação, teclado, PWA standalone, iOS e scroll restoration.

### 07 — CSS e Design System (0/5)

- [ ] **07.01 — Inventário CSS.** Mapear stylesheets, duplicações, regras mortas, especificidade, ordem e dependências JS/DOM.
- [ ] **07.02 — Tokens.** Extrair cores, espaçamentos, tipografia, raios, sombras, tamanhos e timing sem mudar valores computados.
- [ ] **07.03 — Base, layout e camadas.** Organizar arquivos e cascade; comparar computed styles em todos os breakpoints.
- [ ] **07.04 — CSS por componente.** Consolidar estilos repetidos com equivalência e compatibilidade com selectors dinâmicos.
- [ ] **07.05 — Regressão visual e acessibilidade.** Comparar capturas, foco, contraste, teclado, touch, safe areas e reduced motion; sinalizar diferenças para decisão.

### 08 — Domínio e infraestrutura (0/5)

- [ ] **08.01 — Regras de domínio.** Isolar calendário posicional, ordem de dias, moeda, orçamento, checklist, tickets e permissões sem mudança semântica.
- [ ] **08.02 — Repositórios de dados e contratos.** Separar UI/domínio de Neon Data API, router A/B, facade legada, serialização e erros.
- [ ] **08.03 — Identidade, autorização e isolamento.** Auditar sessão, UUID central/legado, RLS, papéis compartilhados, admin, CORS e funções com testes adversariais isolados.
- [ ] **08.04 — Mídia e integrações.** Auditar manifestos, autorização, rotas de leitura/escrita, hashes, blobs, proxies, PDF/mapas e plugin MCP; testar integridade.
- [ ] **08.05 — Infra, configuração e observabilidade.** Inventariar DNS/host/deploy, branches efetivas, env, CDN, CI, logs e falhas. Documentar privacidade e dependências; não migrar infra sem autorização.

### 09 — PWA e Offline-first (0/9)

- [ ] **09.01 — Contrato offline-first.** Definir matriz de operações online/offline, autoridade, erros, estado de sincronização e requisitos de recuperação.
- [ ] **09.02 — IndexedDB e migrações.** Auditar schemas, chaves, transações, versionamento, identidade e migrações não destrutivas.
- [ ] **09.03 — Outbox e persistência atômica.** Preservar alterações antes de rede, vínculos, ordenação, dependências, IDs e retomada após encerramento.
- [ ] **09.04 — Sincronização idempotente.** Testar retry, deduplicação, reenvio, conflitos e falha parcial; preservar regra de não sobrescrever pendentes.
- [ ] **09.05 — Roteamento e reconciliação.** Testar leituras A+B, writes apenas no destino inequívoco, local/remoto e recuperação de duplicidade/ausência.
- [ ] **09.06 — Cache de mídia, tickets e fotos.** Validar bytes completos, integridade, quota, expiração, download offline, revogação de URLs e privacidade local.
- [ ] **09.07 — Service Worker e app shell.** Auditar precache transitivo, exclusões de auth/API, cache por versão, indisponibilidade de CDN e compatibilidade.
- [ ] **09.08 — Atualização segura e fallbacks reais.** Testar waiting/activate/reload e ambas as outboxes; manter fallback foreground/iOS e recuperação Supabase enquanto necessários.
- [ ] **09.09 — Testes de sobrevivência offline.** Executar cenários com rede intermitente, app fechado, reinício, baixa quota, alternância de conta, mudanças antigas e atualização.

### 10 — Validação e publicação (0/9)

- [ ] **10.01 — Sintaxe, análise estática e dependências.** Executar verificações de JS, imports, assets, paths, schemas e cobertura do código efetivo.
- [ ] **10.02 — Testes unitários e de contrato.** Rodar conjunto existente e novos casos de State, domínio, router, mídia, offline e componentes.
- [ ] **10.03 — Integração com dados sintéticos.** Validar autenticação, RLS, duas contas, permissões, arquivos e replay em ambiente isolado.
- [ ] **10.04 — Regressão funcional completa.** Comparar todos os fluxos do baseline e resultados; não confundir testes de código com prova de equivalência.
- [ ] **10.05 — Regressão visual e de transições.** Comparar screenshots, layout, gestos, animações e foco/scroll em dispositivos reais/alvos.
- [ ] **10.06 — Performance e confiabilidade.** Medir startup, render, latência, consumo, falhas, rede e cache frente ao baseline; documentar limites.
- [ ] **10.07 — Privacidade, segurança e recuperação.** Revisar isolamento, offline/logs, transparência sobre dados armazenados, restauração e proteção contra perda.
- [ ] **10.08 — Release candidate e revisão final.** Conferir diff, dependências, cache/versionamento, CI, preview e checklist; solicitar autorização explícita para publicar.
- [ ] **10.09 — Merge, publicação e verificação.** Após autorização e testes, integrar sem atropelar mudanças do main; verificar deploy real e smoke pós-publicação, decidir rollback se necessário.

## Registro de execução

| Data | Etapas | Evidência | Estado |
| --- | --- | --- | --- |
| 14/12/2026 | 01.01–01.02 | Branch remota criada do SHA-base; árvore Git não truncada, AGENTS, README, auditoria histórica, fonte canônica e entradas/SW/CI inspecionados; API_ROOTS conferidos estaticamente. | Concluídas como preparação documental. Nenhuma validação funcional, visual ou deploy executada. |

Próxima etapa: **01.03 — Baseline funcional**. Antes de refatorar código executável, construir a matriz funcional e evidência de referência, indicando o que exige ambiente autenticado/dispositivo e fixtures sintéticas. A versão publicada não foi comparada nesta sessão.
