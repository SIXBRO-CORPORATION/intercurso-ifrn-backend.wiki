# Documentação de Fluxos UI/UX - Sistema Intercurso

**Versão:** 1.0  
**Data:** Dezembro 2024  
**Plataforma:** Mobile (iOS/Android)

---

## 1. Princípios Gerais

### 1.1 Acesso ao Aplicativo
- O aplicativo é acessível sem login obrigatório
- Usuários não autenticados podem visualizar todo o conteúdo público
- Ações específicas requerem autenticação e devem solicitar login quando necessário
- Não há fluxo de onboarding

### 1.2 Navegação Principal
- Bottom navigation bar com abas definidas pelo designer
- Perfil/usuário acessível no canto superior direito
- Monitores têm uma aba adicional para área administrativa

### 1.3 Ações que Requerem Autenticação
- Criar time
- Entrar em time via convite
- Submeter time para aprovação
- Gerenciar membros do time
- Selecionar capitão
- Votar/apostar em jogos
- Todas as funcionalidades de monitor

---

## 2. Fluxos de Autenticação

### 2.1 Usuário Não Autenticado Tenta Ação Restrita

**O que deve acontecer:**
- Detectar que usuário não está autenticado
- Interromper a ação
- Apresentar solicitação de login
- Após login bem-sucedido, retomar a ação pretendida
- Se login falhar ou for cancelado, retornar ao estado anterior

**Validações:**
- Verificar estado de autenticação antes de permitir ações restritas
- Preservar contexto da ação para retomada pós-login

---

### 2.2 Login via SUAP

**O que deve acontecer:**
- Redirecionar para autenticação SUAP
- Receber dados do usuário (nome, CPF, matrícula, email)
- Criar/atualizar registro do usuário no sistema
- Retornar para o fluxo que originou o login
- Atualizar interface para refletir estado autenticado

**Validações:**
- Tratar erro de autenticação SUAP
- Validar dados recebidos do SUAP
- Informar usuário sobre falhas de conexão

---

## 3. Fluxos de Visualização (Público)

### 3.1 Aba Jogos/Modalidades

**Inspiração:** Sofascore - estrutura de navegação por modalidades e filtros temporais

**O que deve acontecer:**
- Exibir lista de modalidades da temporada atual como eixo principal
- Cada modalidade funciona como um "campeonato" contendo seus jogos
- Apresentar filtros de data: Hoje, Amanhã, Ontem, [Datas específicas]
- Filtrar jogos por status temporal: Passados, Acontecendo Agora, Futuros
- Exibir jogos da modalidade selecionada com filtro de data ativo

**Estrutura de navegação:**
1. Modalidades disponíveis na temporada (lista/cards)
2. Ao selecionar modalidade → lista de jogos daquela modalidade
3. Filtro de data sempre visível e acessível
4. Filtro de status temporal (passados/ao vivo/futuros)

**Informações dos jogos na lista:**
- Times confrontantes
- Placar (se jogo iniciado/finalizado)
- Data e horário
- Status (agendado, ao vivo, finalizado)
- Indicador visual de jogo ao vivo

**Detalhes da Modalidade:**
- Ao clicar na modalidade, exibir página de detalhes
- Incluir filtro de temporada (ver histórico de outras temporadas)
- Lista de jogos da modalidade na temporada selecionada
- Estatísticas da modalidade (escopo futuro)
- Times participantes da modalidade
- Chaveamento (escopo futuro)

**Filtros obrigatórios:**
- **Por data:** Hoje | Amanhã | Ontem | [Seletor de data específica]
- **Por status:** Todos | Ao Vivo | Finalizados | Agendados
- **Por temporada:** (dentro dos detalhes da modalidade)

**Atualização de jogos ao vivo:**
- Indicar visualmente jogos acontecendo agora
- Atualizar placares automaticamente ou com refresh manual
- Destacar jogos ao vivo na interface

**Estados possíveis:**
- Sem modalidades cadastradas na temporada
- Sem jogos na modalidade/data selecionada
- Lista de jogos filtrados
- Jogo individual detalhado
- Erro ao carregar dados

---

### 3.2 Aba Times (Meus Times)

**O que deve acontecer:**
- Listar **apenas os times em que o usuário está cadastrado**
- Exibir: nome, foto/logo, modalidade, número de membros
- Indicar visualmente status do time (Draft, Pendente, Aprovado, Rejeitado)
- Mostrar papel do usuário no time (Owner, Capitão, Membro)
- Filtro de temporada para ver times de edições anteriores
- Ao selecionar time, mostrar detalhes completos

**Detalhes do Time devem incluir:**
- Lista de membros
- Capitão (se definido)
- Status atual
- Modalidade
- Temporada
- Estatísticas/jogos (escopo futuro)

**Filtros necessários:**
- **Por temporada:** [Temporada atual] | [Temporadas anteriores]

**Estados possíveis:**
- Usuário não está em nenhum time → exibir estado vazio com call-to-action para criar ou entrar em time
- Lista de times do usuário
- Detalhes de time específico
- Erro ao carregar

**Nota:** Para ver todos os times de uma modalidade, o usuário deve acessar os detalhes da modalidade (seção 3.1)

---

### 3.3 Todos os Times da Modalidade (via Detalhes da Modalidade)

**O que deve acontecer:**
- Ao clicar nos detalhes de uma modalidade (seção 3.1)
- Exibir lista completa de todos os times daquela modalidade
- Permitir filtro de temporada (ver times de edições anteriores)
- Exibir: nome, foto/logo, número de membros, status
- Ao selecionar time, mostrar detalhes completos

**Filtros disponíveis:**
- **Por temporada:** [Temporada atual] | [Temporadas anteriores]
- **Por status:** Todos | Aprovados | Pendentes (se monitor)

**Estados possíveis:**
- Sem times cadastrados na modalidade/temporada
- Lista de times da modalidade
- Detalhes de time específico
- Erro ao carregar

---

### 3.3 Sistema de Filtros de Temporada

**Conceito geral:**
- Não há uma tela/aba dedicada para temporadas
- Filtros de temporada aparecem contextualmente onde necessário
- Temporada atual é sempre o padrão nos filtros
- Permitir navegação histórica através dos filtros

**Onde aplicar filtros de temporada:**
- Detalhes de modalidade (ver jogos de temporadas anteriores)
- Lista de times (ver times de edições passadas)
- Estatísticas e rankings (escopo futuro)

**Comportamento dos filtros:**
- Temporada atual selecionada por padrão
- Listar temporadas em ordem decrescente (mais recente primeiro)
- Indicar claramente qual temporada está sendo visualizada
- Manter seleção de filtro durante navegação no mesmo contexto

**Estados de temporada a considerar:**
- Temporada ativa em andamento
- Temporadas finalizadas (histórico)
- Temporada em draft (visível apenas para monitores)
- Temporada com inscrições abertas

---

## 4. Fluxos de Gestão de Times (Aluno/Owner)

### 4.1 Criar Novo Time

**Pré-condições:**
- Usuário autenticado
- Temporada com inscrições abertas
- Usuário não está em outro time da mesma modalidade

**O que deve acontecer:**
1. Solicitar informações do time: nome, modalidade, foto (opcional)
2. Validar dados em tempo real durante preenchimento
3. Ao confirmar criação:
   - Criar time com status DRAFT
   - Gerar link de convite
   - Adicionar criador como owner e primeiro membro
   - Exibir confirmação de sucesso
   - Mostrar link de convite para compartilhar

**Validações obrigatórias:**
- Nome do time não pode ser vazio
- Modalidade deve ser selecionada
- Período de inscrição deve estar aberto
- Usuário não pode estar em outro time da mesma modalidade
- Fornecer feedback claro sobre cada erro

**Estados de erro:**
- Fora do período de inscrição → informar quando abrirão inscrições
- Já está em time da modalidade → informar qual time
- Dados inválidos → destacar campos com problema
- Erro de conexão → permitir tentar novamente

**Pós-criação:**
- Apresentar link/código de convite com opção de compartilhar
- Explicar próximos passos (convidar membros, submeter)
- Navegar para detalhes do time criado

---

### 4.2 Compartilhar Convite do Time

**Pré-condições:**
- Usuário é owner do time
- Time está em status DRAFT
- Convite está ativo

**O que deve acontecer:**
- Exibir link de convite e/ou código
- Fornecer opção de copiar link
- Fornecer opção de compartilhar via sistema nativo do SO
- Indicar visualmente quando link foi copiado
- Mostrar contador de membros atual vs. limites da modalidade

**Informações a exibir:**
- Quantos membros faltam para atingir mínimo
- Quantos membros podem ser adicionados até máximo
- Status do convite (ativo/inativo)

---

### 4.3 Entrar em Time via Convite

**Cenário A: Usuário Autenticado**

**O que deve acontecer:**
1. Ao clicar no link de convite
2. Validar token e disponibilidade do time
3. Exibir informações do time (nome, modalidade, membros atuais)
4. Solicitar confirmação para entrar
5. Ao confirmar:
   - Adicionar usuário como membro
   - Exibir sucesso
   - Navegar para página do time

**Cenário B: Usuário Não Autenticado**

**O que deve acontecer:**
1. Ao clicar no link de convite
2. Detectar que não está autenticado
3. Preservar token/intenção de entrar no time
4. Solicitar login via SUAP
5. Após login bem-sucedido, retomar fluxo do Cenário A

**Validações:**
- Token válido e convite ativo
- Time em status DRAFT
- Vaga disponível (não atingiu máximo de membros)
- Usuário não está em outro time da mesma modalidade
- Período de inscrição aberto

**Estados de erro:**
- Convite inválido/expirado → explicar situação
- Time cheio → informar limite atingido
- Já está no time → redirecionar para página do time
- Já está em outro time da modalidade → informar conflito
- Fora do período → informar quando retornam inscrições

---

### 4.4 Gerenciar Membros do Time (Owner em DRAFT)

**Pré-condições:**
- Usuário é owner do time
- Time está em status DRAFT

**O que deve acontecer:**

**Visualização:**
- Listar todos os membros do time
- Indicar quem é owner
- Indicar quem é capitão (se definido)
- Mostrar contador: membros atuais / mínimo / máximo
- Indicar se time está pronto para submissão (≥ mínimo)

**Ações possíveis:**
- Remover membro (exceto owner)
- Selecionar/alterar capitão
- Desativar/reativar convite
- Regenerar link de convite (escopo futuro)

---

### 4.5 Remover Membro do Time

**Pré-condições:**
- Owner tentando remover outro membro
- Time em status DRAFT
- Membro não é o owner

**O que deve acontecer:**
1. Solicitar confirmação da remoção
2. Ao confirmar:
   - Remover membro
   - Se era capitão, remover indicação de capitania
   - Atualizar contagem de membros
   - Exibir feedback de sucesso

**Validações:**
- Não permitir remover owner
- Não permitir remover a si próprio (deve usar "Sair do Time")
- Atualizar indicador de capitão se aplicável

---

### 4.6 Selecionar Capitão

**Pré-condições:**
- Usuário é owner
- Time em status DRAFT
- Existem outros membros além do owner

**O que deve acontecer:**
1. Apresentar lista de membros (exceto owner)
2. Indicar capitão atual se existir
3. Permitir seleção de novo capitão
4. Ao confirmar:
   - Atualizar capitão do time
   - Remover capitania anterior
   - Exibir feedback de sucesso
   - Atualizar lista de membros com nova indicação

**Validações:**
- Apenas membros do time podem ser capitães
- Owner não pode ser capitão
- Apenas um capitão por time

---

### 4.7 Submeter Time para Aprovação

**Pré-condições:**
- Usuário é owner
- Time em status DRAFT
- Período de inscrição aberto
- Time tem pelo menos o mínimo de membros

**O que deve acontecer:**
1. Validar todas as condições
2. Exibir resumo do time:
   - Nome, modalidade
   - Lista de membros
   - Capitão
3. Explicar o que acontecerá:
   - Time será travado (não aceita mais membros)
   - Aguardará aprovação do monitor
   - Membros precisarão confirmar doações
4. Solicitar confirmação final
5. Ao confirmar:
   - Alterar status para PENDING_APPROVAL
   - Desativar convite
   - Exibir sucesso e próximos passos
   - Navegar para visualização do time submetido

**Validações críticas:**
- Quantidade de membros ≥ mínimo da modalidade
- Dentro do período de inscrição
- Capitão definido (se obrigatório)

**Estados de erro:**
- Membros insuficientes → informar quantos faltam
- Fora do período → informar quando fecha inscrições
- Capitão não definido → solicitar seleção
- Erro de conexão → permitir tentar novamente

**Feedback pós-submissão:**
- Informar que time está aguardando aprovação
- Explicar processo de confirmação de doações
- Indicar que não é mais possível editar membros

---

### 4.8 Sair do Time (Membro)

**Pré-condições:**
- Usuário é membro do time (não owner)
- Time em status DRAFT

**O que deve acontecer:**
1. Solicitar confirmação
2. Explicar consequências (perderá acesso ao time)
3. Ao confirmar:
   - Remover usuário do time
   - Se era capitão, remover capitania
   - Exibir feedback de sucesso
   - Atualizar interface

**Validações:**
- Owner não pode sair (deve deletar time)
- Apenas em DRAFT

---

### 4.9 Deletar Time (Owner)

**Pré-condições:**
- Usuário é owner
- Time em status DRAFT ou REJECTED

**O que deve acontecer:**
1. Solicitar confirmação (ação destrutiva)
2. Alertar que todos os membros serão removidos
3. Solicitar digitação do nome do time para confirmar
4. Ao confirmar:
   - Remover todos os membros
   - Deletar time
   - Exibir feedback de sucesso
   - Navegar para lista de times ou tela inicial

**Validações:**
- Apenas DRAFT ou REJECTED
- Confirmação por digitação do nome exato

---

### 4.10 Visualizar Time Submetido (Owner/Membro)

**Pré-condições:**
- Time em status PENDING_APPROVAL ou APPROVED

**O que deve acontecer:**

**Exibir informações:**
- Status do time (Pendente/Aprovado)
- Data de submissão
- Lista de membros com status de doação
- Indicar capitão
- Mostrar se aguarda aprovação ou se foi aprovado

**Status de doação por membro:**
- Pendente → indicar que aguarda confirmação
- Confirmado → mostrar data e quem confirmou (opcional)

**Explicar situação:**
- Se PENDING_APPROVAL: aguardando monitor aprovar
- Se APPROVED: time liberado para competir

**Não permitir:**
- Edição de membros
- Edição de informações do time
- Sair do time
- Deletar time

---

### 4.11 Visualizar Time Rejeitado

**Pré-condições:**
- Time em status REJECTED

**O que deve acontecer:**

**Exibir:**
- Status de rejeição
- Motivo da rejeição (se fornecido)
- Data da rejeição
- Informações do time

**Ações disponíveis:**
- Deletar time (owner)
- Visualizar detalhes

**Escopo futuro:**
- Permitir correções e resubmissão

---

## 5. Fluxos de Gestão (Monitor)

### 5.1 Acessar Área Administrativa

**Pré-condições:**
- Usuário autenticado
- Usuário tem permissão de monitor

**O que deve acontecer:**
- Apresentar aba adicional na bottom navigation
- Ao acessar, exibir dashboard administrativo
- Mostrar indicadores principais:
  - Times pendentes de aprovação
  - Doações pendentes de confirmação
  - Status da temporada atual
  - Estatísticas gerais

---

### 5.2 Gerenciar Temporadas

#### 5.2.1 Criar Nova Temporada

**O que deve acontecer:**
1. Solicitar informações:
   - Nome da temporada
   - Ano
   - Modalidades disponíveis
2. Validar dados
3. Ao confirmar:
   - Criar temporada em status DRAFT
   - Exibir sucesso
   - Navegar para detalhes da temporada

**Validações:**
- Nome e ano obrigatórios
- Ano ≥ ano atual
- Modalidades devem existir

---

#### 5.2.2 Abrir Período de Inscrições

**Pré-condições:**
- Temporada em status DRAFT

**O que deve acontecer:**
1. Solicitar datas:
   - Data/hora início das inscrições
   - Data/hora fim das inscrições
2. Validar datas (fim > início)
3. Exibir resumo do período
4. Solicitar confirmação
5. Ao confirmar:
   - Atualizar temporada para REGISTRATION_OPEN
   - Ativar período de inscrições
   - Exibir sucesso
   - Notificar sobre impacto (alunos podem criar times)

**Validações:**
- Data fim > data início
- Datas no futuro (se for nova temporada)

---

#### 5.2.3 Finalizar Temporada

**Pré-condições:**
- Temporada em status IN_PROGRESS
- Todos os jogos finalizados (escopo futuro)

**O que deve acontecer:**
1. Alertar sobre ação irreversível
2. Exibir resumo da temporada
3. Solicitar confirmação por digitação do nome completo da temporada
4. Ao confirmar:
   - Alterar status para FINISHED
   - Desativar convites de times
   - Exibir sucesso
   - Atualizar dashboard

**Validações:**
- Digitação exata do nome
- Todos os jogos encerrados
- Confirmação dupla para ação crítica

---

### 5.3 Gerenciar Modalidades

#### 5.3.1 Cadastrar Modalidade

**O que deve acontecer:**
1. Solicitar informações:
   - Nome
   - Mínimo de membros
   - Máximo de membros
   - Descrição (opcional)
   - Ícone (opcional)
2. Validar dados
3. Ao confirmar:
   - Criar modalidade
   - Exibir sucesso

**Validações:**
- Nome único
- Mínimo ≥ 1
- Máximo ≥ mínimo

---

#### 5.3.2 Editar Modalidade

**O que deve acontecer:**
- Permitir atualização de limites e descrição
- Validar novos valores
- Alertar sobre impacto em times existentes (escopo futuro)
- Confirmar alteração
- Exibir sucesso

---

### 5.4 Aprovar/Rejeitar Times

#### 5.4.1 Listar Times Pendentes

**O que deve acontecer:**
- Exibir todos os times em status PENDING_APPROVAL
- Para cada time mostrar:
  - Nome e modalidade
  - Número de membros
  - Data de submissão
  - Status de doações (quantos confirmados/pendentes)
  - Owner
- Permitir ordenação/filtragem
- Indicar visualmente times prontos para aprovação (todas doações OK)

---

#### 5.4.2 Visualizar Detalhes do Time Pendente

**O que deve acontecer:**
- Exibir informações completas do time
- Listar todos os membros com:
  - Nome
  - Status de doação
  - Data de entrada
  - Papel (owner/captain/member)
- Mostrar ações disponíveis:
  - Confirmar doações individuais
  - Aprovar time (se todas doações confirmadas)
  - Rejeitar time
  - Adicionar/remover membro (excepcional)

---

#### 5.4.3 Confirmar Doação de Membro

**Pré-condições:**
- Time em PENDING_APPROVAL ou APPROVED
- Membro com doação pendente

**O que deve acontecer:**
1. Exibir informações do membro
2. Solicitar confirmação
3. Ao confirmar:
   - Atualizar status de doação do membro
   - Registrar data e monitor responsável
   - Atualizar contador de doações do time
   - Verificar se time está pronto para aprovação

**Feedback:**
- Indicar sucesso da confirmação
- Mostrar quantas doações ainda faltam
- Se for a última, indicar que time pode ser aprovado

---

#### 5.4.4 Aprovar Time

**Pré-condições:**
- Time em PENDING_APPROVAL
- Todas as doações confirmadas

**O que deve acontecer:**
1. Validar que todas as doações foram confirmadas
2. Exibir resumo do time
3. Solicitar confirmação final
4. Ao confirmar:
   - Alterar status para APPROVED
   - Registrar data e monitor aprovador
   - Exibir sucesso
   - Notificar owner (escopo futuro)

**Validações:**
- Todas doações devem estar confirmadas
- Fornecer feedback se houver pendências

---

#### 5.4.5 Rejeitar Time

**Pré-condições:**
- Time em PENDING_APPROVAL

**O que deve acontecer:**
1. Solicitar motivo da rejeição (obrigatório, escopo futuro)
2. Exibir impacto da ação
3. Solicitar confirmação
4. Ao confirmar:
   - Alterar status para REJECTED
   - Registrar motivo, data e monitor
   - Exibir sucesso
   - Notificar owner (escopo futuro)

**Escopo futuro:**
- Permitir que time volte para DRAFT para correções

---

#### 5.4.6 Adicionar Membro Excepcional (Monitor)

**Pré-condições:**
- Time em qualquer status
- Situação excepcional justifica adição manual

**O que deve acontecer:**
1. Buscar/selecionar usuário
2. Validar que usuário não está em outro time da modalidade
3. Exibir confirmação
4. Ao confirmar:
   - Adicionar usuário como membro
   - Definir status de doação apropriado
   - Registrar ação e motivo
   - Exibir sucesso

**Validações:**
- Respeitar limite máximo de membros
- Usuário não pode estar em outro time da modalidade

---

#### 5.4.7 Remover Membro Excepcional (Monitor)

**Pré-condições:**
- Situação excepcional justifica remoção manual

**O que deve acontecer:**
1. Solicitar motivo da remoção
2. Alertar sobre impacto (principalmente se for owner/captain)
3. Solicitar confirmação
4. Ao confirmar:
   - Remover membro
   - Ajustar papéis se necessário
   - Registrar ação e motivo
   - Exibir sucesso

**Validações:**
- Não permitir remover único membro
- Se remover owner, transferir ownership (escopo futuro)

---

## 6. Estados e Feedback da Interface

### 6.1 Estados de Carregamento

**O que deve acontecer:**
- Indicar visualmente quando dados estão sendo carregados
- Manter interface responsiva durante carregamento
- Permitir cancelamento de ações longas quando possível

**Aplicar em:**
- Listagens
- Detalhes de entidades
- Submissões de formulários
- Ações que modificam dados

---

### 6.2 Estados de Erro

**O que deve acontecer:**
- Comunicar claramente o que deu errado
- Explicar possível causa do erro
- Fornecer ação para resolver ou tentar novamente
- Manter contexto do usuário

**Tipos de erro:**
- Validação de campos → destacar campos com problema
- Erro de negócio → explicar regra violada
- Erro de conexão → permitir retry
- Erro de autenticação → solicitar novo login
- Erro de permissão → explicar restrição

---

### 6.3 Feedback de Sucesso

**O que deve acontecer:**
- Confirmar que ação foi concluída
- Indicar próximos passos quando relevante
- Atualizar interface automaticamente
- Não bloquear usuário desnecessariamente

**Aplicar em:**
- Criação de entidades
- Atualizações
- Exclusões
- Submissões
- Aprovações/rejeições

---

### 6.4 Estados Vazios

**O que deve acontecer:**
- Explicar por que está vazio
- Fornecer ação principal quando aplicável
- Orientar próximos passos

**Cenários:**
- Sem times na temporada
- Sem temporada ativa
- Sem jogos cadastrados
- Sem membros no time
- Sem times pendentes (monitor)

---

### 6.5 Confirmações Destrutivas

**O que deve acontecer:**
- Alertar sobre irreversibilidade
- Explicar consequências
- Solicitar confirmação explícita
- Para ações críticas, exigir digitação de texto

**Aplicar em:**
- Deletar time
- Finalizar temporada
- Remover membro
- Rejeitar time

---

## 7. Considerações de Validação e UX

### 7.1 Validação em Tempo Real

**O que deve acontecer:**
- Validar campos enquanto usuário digita
- Fornecer feedback imediato sobre erros
- Indicar quando campo está válido
- Não bloquear submit se houver erros não resolvidos

**Aplicar em:**
- Formulários de criação
- Formulários de edição
- Campos críticos (nome, datas)

---

### 7.2 Prevenção de Erros

**O que deve acontecer:**
- Desabilitar ações que não podem ser executadas
- Explicar por que ação está desabilitada
- Validar condições antes de apresentar formulários
- Fornecer ajuda contextual

---

### 7.3 Comunicação de Regras de Negócio

**O que deve acontecer:**
- Explicar regras relevantes no contexto
- Indicar limites e restrições claramente
- Mostrar progresso em relação a requisitos

**Exemplos:**
- "Seu time precisa de pelo menos 5 membros para submeter"
- "Inscrições fecham em 3 dias"
- "Você já está no time 'Dragões' desta modalidade"
- "Todas as doações devem ser confirmadas antes de aprovar"

---

### 7.4 Orientação de Fluxo

**O que deve acontecer:**
- Indicar em que etapa do processo usuário está
- Mostrar próximos passos claramente
- Fornecer navegação intuitiva entre etapas

**Aplicar em:**
- Criação de time → convite → submissão
- Submissão → doações → aprovação
- Criação de temporada → abertura de inscrições → andamento

---

### 7.5 Contexto e Histórico

**O que deve acontecer:**
- Mostrar histórico relevante de ações
- Indicar quem fez o quê e quando
- Fornecer rastreabilidade para decisões

**Aplicar em:**
- Status de time (quem submeteu, quando)
- Doações (quem confirmou, quando)
- Aprovações/rejeições (monitor, data, motivo)

---

## 8. Priorização de Implementação

### 8.1 MVP - Essencial para Funcionamento

**Fluxos prioritários:**
1. Visualização pública (jogos, times, temporadas)
2. Login via SUAP
3. Criar time
4. Compartilhar e entrar via convite
5. Gerenciar membros (owner)
6. Submeter time
7. Aprovar/rejeitar times (monitor)
8. Confirmar doações (monitor)
9. Criar e gerenciar temporada (monitor)

---

### 8.2 Iteração 2 - Melhorias de UX

**Funcionalidades adicionais:**
1. Notificações (submissão, aprovação, rejeição)
2. Histórico e rastreabilidade
3. Motivo de rejeição detalhado
4. Busca e filtros avançados
5. Estatísticas e dashboards
6. Regenerar convite

---

### 8.3 Futuro - Funcionalidades Avançadas

**Escopo posterior:**
1. Gestão de jogos e placares
2. Sistema de votação/apostas
3. Chaveamentos
4. Transferência de ownership
5. Time rejeitado voltar para draft
6. WebSocket para atualizações em tempo real
7. Gestão de múltiplas temporadas

---

## 9. Acessibilidade e Inclusão

### 9.1 Requisitos Mínimos

**O que deve acontecer:**
- Textos devem ter contraste adequado
- Ações importantes não podem depender apenas de cor
- Elementos interativos devem ter área mínima de toque
- Feedback deve ser multi-sensorial (visual + texto)
- Navegação deve ser possível via gestos e teclado
- Estados devem ter indicação clara (loading, erro, sucesso)

---

### 9.2 Suporte a Leitores de Tela

**O que deve acontecer:**
- Elementos devem ter labels descritivos
- Hierarquia de informação deve ser clara
- Ações devem ter descrição do que fazem
- Estados devem ser anunciados

---

## 10. Performance e Otimização

### 10.1 Carregamento de Dados

**O que deve acontecer:**
- Listas longas devem ter paginação ou scroll infinito
- Dados devem ser cacheados quando apropriado
- Imagens devem ter carregamento otimizado
- Priorizar conteúdo visível (above the fold)

---

### 10.2 Feedback Responsivo

**O que deve acontecer:**
- Interface deve responder imediatamente a toques
- Indicar quando ação está processando
- Não bloquear interface durante processamento
- Permitir cancelamento de ações longas

---

## Notas Finais

Esta documentação define **O QUÊ** deve acontecer em cada fluxo, deixando para o designer a liberdade de definir **COMO** implementar visualmente cada interação. 

O designer deve considerar:
- Padrões de design mobile nativos (iOS/Android)
- Consistência visual em toda a aplicação
- Hierarquia de informação apropriada
- Uso adequado de cores, tipografia e espaçamento
- Micro-interações que melhorem a experiência
- Animações e transições apropriadas
- Identidade visual do IFRN e do evento Intercurso

Todas as decisões visuais e de interação devem respeitar os fluxos e validações descritos neste documento, garantindo que a experiência do usuário seja consistente, intuitiva e alinhada às regras de negócio do sistema.