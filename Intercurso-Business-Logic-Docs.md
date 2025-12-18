# Especificação do Sistema Intercurso - IFRN

## 1. Visão Geral

O sistema Intercurso é uma plataforma mobile para gestão completa do evento esportivo anual do IFRN, substituindo processos manuais por uma solução digital automatizada. O sistema gerencia temporadas, modalidades, times, jogos, chaveamentos e todo o ciclo de vida de um campeonato esportivo escolar.

---

## 2. Perfis de Usuário

### 2.1 Aluno (User)
- Visualizar jogos (futuros, em andamento e finalizados)
- Criar e gerenciar times durante período de inscrição
- Participar de times através de convites
- Sistema de votação/aposta em jogos
- Login via SUAP

### 2.2 Monitor
- Criar e gerenciar temporadas
- Cadastrar modalidades para temporadas
- Gerenciar períodos de inscrição
- Aprovar/rejeitar times
- Confirmar doações de alimentos
- Criar e gerenciar jogos
- Atualizar placares em tempo real
- Criar e gerenciar chaveamentos

---

## 3. Conceitos Fundamentais

### 3.1 Temporada (Season)
Uma temporada representa uma edição anual do Intercurso.

**Atributos:**
- `id` (UUID)
- `name` (string) - Ex: "Intercurso 2025/26"
- `year` (int) - Ano de referência
- `status` (enum: DRAFT, REGISTRATION_OPEN, IN_PROGRESS, FINISHED)
- `registration_start_date` (datetime, nullable)
- `registration_end_date` (datetime, nullable)
- `start_date` (datetime, nullable)
- `end_date` (datetime, nullable)
- `active` (boolean) - Apenas uma temporada pode estar ativa
- `created_at`, `modified_at`

**Regras de Negócio:**
- Apenas uma temporada pode ter `is_active = true` por vez
- Temporada só pode ser finalizada se todos os jogos estiverem encerrados
- Ao finalizar temporada, deve exigir confirmação digitando nome completo
- Status `REGISTRATION_OPEN` só é válido se `registration_start_date` e `registration_end_date` estiverem definidos

**Transições de Status:**
```
DRAFT → REGISTRATION_OPEN (quando monitor abre inscrições)
REGISTRATION_OPEN → IN_PROGRESS (quando período de inscrição termina e jogos começam)
IN_PROGRESS → FINISHED (quando monitor finaliza temporada)
```

---

### 3.2 Modalidade (Modality)
Representa um esporte/modalidade esportiva.

**Atributos:**
- `id` (UUID)
- `name` (string) - Ex: "Futsal", "Basquete", "Vôlei"
- `min_members` (int) - Mínimo de jogadores por time
- `max_members` (int) - Máximo de jogadores por time
- `description` (text, nullable)
- `icon` (string, nullable) - URL ou código do ícone
- `created_at`, `modified_at`, `active`

**Regras de Negócio:**
- `min_members` deve ser >= 1
- `max_members` deve ser >= `min_members`
- Nome deve ser único
- Limites podem ser atualizados via PATCH (raro, mas permitido)

---

### 3.3 Relação Temporada-Modalidade
Tabela de relacionamento entre Season e Modality (ManyToMany).
**Sugestão Futura:** Implementar relação ternária para permitir configurações mais complexas.

---

### 3.4 Time (Team)
Representa uma equipe inscrita em uma modalidade.

**Atributos:**
- `id` (UUID)
- `name` (string)
- `photo` (string, nullable) - URL da logo/foto
- `modality_id` (FK → Modality)
- `owner_id` (FK → User) - Criador do time
- `captain_id` (FK → User, nullable) - Capitão selecionado
- `status` (enum)
- `submitted_at` (datetime, nullable) - Quando foi submetido para aprovação
- `approved_at` (datetime, nullable) - Quando foi aprovado
- `created_at`, `modified_at`, `active`

**Status do Time (TeamStatus):**
```
DRAFT - Time em montagem, aceita membros via link
PENDING_APPROVAL - Submetido, aguardando aprovação do monitor
APPROVED - Aprovado e pode competir
REJECTED - Rejeitado pelo monitor
```

**Regras de Negócio:**

**Criação:**
- Ao criar time, usuário criador vira `owner` automaticamente
- Gera `invite_token` único (UUID ou código alfanumérico)
- `invite_active = true` inicialmente
- Status inicial: `DRAFT`
- Owner é automaticamente adicionado como membro

**Durante DRAFT:**
- Qualquer usuário cadastrado pode entrar via link
- Número de membros deve respeitar min/max da modalidade
- Owner pode remover outros membros
- Owner pode selecionar capitão entre os membros
- Usuário não pode estar em múltiplos times da mesma modalidade
- Owner não pode sair do próprio time (deve deletar time inteiro)
- **SUGESTÃO FUTURA:** Permitir transferência de ownership

**Submissão (DRAFT → PENDING_APPROVAL):**
- Só pode submeter se número de membros >= `min_members`
- Só pode submeter durante período de inscrição (`registration_start_date` a `registration_end_date`)
- Ao submeter: `invite_active = false`, `submitted_at = now()`
- Todos os membros ficam com status `PENDING_DONATION`

**Após Submissão:**
- Apenas monitor pode modificar membros
- Monitor confirma doações individualmente
- Monitor pode aprovar ou rejeitar

**Aprovação (PENDING_APPROVAL → APPROVED):**
- Todos os membros devem ter status `DONATION_CONFIRMED`
- Preenche `approved_at`

**Rejeição (PENDING_APPROVAL → REJECTED):**
- **SUGESTÃO FUTURA:** Monitor deve informar `rejection_reason`
- **SUGESTÃO FUTURA:** Permitir que time volte para DRAFT para correções

**Após APPROVED:**
- Apenas monitor pode adicionar/remover membros (casos excepcionais)

---

### 3.5 Membro do Time (TeamMember/Athlete)
Relacionamento entre User e Team.

**Atributos:**
- `team_id` (FK, PK)
- `user_id` (FK, PK)
- `role` (enum: OWNER, CAPTAIN, MEMBER)
- `donation_status` (enum: PENDING_DONATION, DONATION_CONFIRMED)
- `joined_at` (datetime)
- `donation_confirmed_at` (datetime, nullable)
- `donation_confirmed_by` (FK → User, nullable) - Monitor que confirmou

**Regras de Negócio:**
- Apenas um OWNER por time
- Apenas um CAPTAIN por time (nullable)
- Ao entrar via convite: role = MEMBER, donation_status = PENDING_DONATION
- Owner já entra com role = OWNER
- Quando owner seleciona capitão, atualiza role do membro selecionado para CAPTAIN
- Membro não pode estar em múltiplos times da mesma modalidade na mesma temporada
- Monitor só pode confirmar doação quando team.status = PENDING_APPROVAL ou APPROVED
- Ao confirmar doação: `donation_confirmed_at = now()`, `donation_confirmed_by = monitor_id`

---

### 3.6 Convite de Time (TeamInvite)
**OPCIONAL/SUGESTÃO:** Tabela para tracking de uso de convites.

**Atributos:**
- `id` (UUID)
- `team_id` (FK)
- `token` (string, unique)
- `is_active` (boolean)
- `created_at`
- `deactivated_at` (datetime, nullable)

**Uso:**
- Registro histórico de tokens gerados
- Permite regenerar token se necessário
- Permite analytics de convites

---

### 3.7 Usuário (User)
Representa alunos e monitores.

**Atributos:**
- `id` (UUID)
- `name` (string)
- `email` (string, unique, nullable)
- `cpf` (string, unique)
- `matricula` (int, unique)
- `athlete` (boolean) - True se está em algum time
- `monitor` (boolean) - Permissões de monitor // Ou Trocar pra sistema de ROLES
- `suap_id` (string, nullable) - ID do SUAP para integração
- `created_at`, `modified_at`, `active`

**Regras de Negócio:**
- Login via SUAP
- `athlete` é atualizado automaticamente quando entra/sai de times, athlete = true se estiver cadastrado em pelo menos um time  
- CPF e matrícula devem ser validados
- Monitor tem todas as permissões de aluno + permissões administrativas

---

### 3.8 Jogo/Partida (Match)
**ESCOPO FUTURO - não implementar agora**

Representa uma partida entre dois times.

**Atributos sugeridos:**
- `id`,
- `home_team_id/team1`, `away_team_id/team2`
- `started_at`, `finished_at`
- `home_score/team1`, `away_score/team2`
- `status` (SCHEDULED, IN_PROGRESS, FINISHED, CANCELLED)  

Futuramente implementar WebSocket para atualizar placar real

---

## 4. Fluxos Principais

### 4.1 Gestão de Temporada (Monitor)

#### 4.1.1 Criar Temporada
**Endpoint:** `POST /api/seasons`

**Payload:**
```json
{
  "name": "Intercurso 2025/26",
  "year": 2025,
  "modality_ids": ["uuid1", "uuid2"]
}
```

**Validações:**
- Nome não pode estar vazio
- Ano deve ser >= ano atual
- Modalidades devem existir
- Se já existe temporada ativa, nova temporada começa como `is_active = false`

**Comportamento:**
- Cria temporada com status DRAFT
- Retorna temporada criada

---

#### 4.1.2 Abrir Período de Inscrições
**Endpoint:** `PATCH /api/seasons/{season_id}/open-registration`

**Payload:**
```json
{
  "registration_start_date": "2025-01-15T00:00:00Z",
  "registration_end_date": "2025-02-15T23:59:59Z"
}
```

**Validações:**
- Apenas monitor pode executar
- Temporada deve estar em DRAFT
- `registration_end_date` deve ser > `registration_start_date`
- Período deve ser no futuro

**Comportamento:**
- Atualiza datas de inscrição
- Muda status para REGISTRATION_OPEN
- Retorna temporada atualizada

---

#### 4.1.3 Finalizar Temporada
**Endpoint:** `PATCH /api/seasons/{season_id}/finish`

**Payload:**
```json
{
  "confirmation": "Finalize Intercurso 2025/26"
}
```

**Validações:**
- Apenas monitor pode executar
- Texto de confirmação deve ser exatamente o nome da temporada
- Todos os jogos devem estar finalizados (escopo futuro)
- Status deve ser IN_PROGRESS

**Comportamento:**
- Muda status para FINISHED
- Desativa todos os convites de times
- Retorna temporada finalizada

---

### 4.2 Gestão de Times (Aluno/Owner)

#### 4.2.1 Criar Time
**Endpoint:** `POST /api/teams`

**Payload:**
```json
{
  "name": "Os Imparáveis",
  "modality_id": "uuid-modalidade",
  "photo": "url-opcional"
}
```

**Validações:**
- Usuário deve estar autenticado
- Nome não pode estar vazio
- Modalidade deve existir e estar ativa na temporada
- Temporada deve estar em REGISTRATION_OPEN
- Usuário não pode estar em outro time da mesma modalidade na mesma temporada
- Período de inscrição deve estar aberto

**Comportamento:**
- Cria time com status DRAFT
- Gera `invite_token` único
- Define `invite_active = true`
- Define usuário como owner_id
- Cria registro em TeamMember: role=OWNER, donation_status=PENDING_DONATION
- Atualiza `user.is_athlete = true`
- Retorna time criado + invite_token

**Resposta:**
```json
{
  "success": true,
  "data": {
    "team_id": "uuid",
    "name": "Os Imparáveis",
    "status": "DRAFT",
    "invite_link": "https://app.intercurso.com/join/abc123xyz",
    "invite_token": "abc123xyz",
    "members_count": 1,
    "min_members": 5,
    "max_members": 12
  }
}
```

---

#### 4.2.2 Entrar em Time via Convite
**Endpoint:** `POST /api/teams/join/{invite_token}`

**Validações:**
- Usuário deve estar autenticado e cadastrado
- Token deve existir e estar ativo
- Time deve estar em DRAFT
- Temporada deve estar em REGISTRATION_OPEN
- Time não pode estar cheio (members_count < max_members)
- Usuário não pode estar em outro time da mesma modalidade na mesma temporada
- Usuário não pode já ser membro deste time

**Comportamento:**
- Cria registro em TeamMember: role=MEMBER, donation_status=PENDING_DONATION
- Atualiza `user.is_athlete = true`
- Retorna informações do time

**Resposta:**
```json
{
  "success": true,
  "data": {
    "team_id": "uuid",
    "team_name": "Os Imparáveis",
    "your_role": "MEMBER",
    "members_count": 6,
    "captain": "Nome do Capitão"
  },
  "message": "Você entrou no time Os Imparáveis!"
}
```

---

#### 4.2.3 Selecionar Capitão
**Endpoint:** `PATCH /api/teams/{team_id}/captain`

**Payload:**
```json
{
  "captain_user_id": "uuid-do-usuario"
}
```

**Validações:**
- Apenas owner pode executar
- Time deve estar em DRAFT
- Usuário selecionado deve ser membro do time
- Não pode ser o próprio owner

**Comportamento:**
- Remove CAPTAIN do membro anterior (se existir)
- Atualiza role do membro selecionado para CAPTAIN
- Atualiza `team.captain_id`
- Retorna time atualizado

---

#### 4.2.4 Remover Membro
**Endpoint:** `DELETE /api/teams/{team_id}/members/{user_id}`

**Validações:**
- Apenas owner pode executar (durante DRAFT)
- OU monitor pode executar (qualquer status)
- Time deve estar em DRAFT (para owner)
- Usuário não pode ser o owner
- Membro deve pertencer ao time

**Comportamento:**
- Remove registro de TeamMember
- Se era capitão, remove `team.captain_id`
- Atualiza `user.is_athlete = false` se não estiver em outros times
- Retorna sucesso

---

#### 4.2.5 Submeter Time para Aprovação
**Endpoint:** `POST /api/teams/{team_id}/submit`

**Validações:**
- Apenas owner pode executar
- Time deve estar em DRAFT
- members_count >= min_members
- Temporada deve estar em REGISTRATION_OPEN
- Data atual deve estar dentro do período de inscrição

**Comportamento:**
- Muda status para PENDING_APPROVAL
- Define `invite_active = false`
- Define `submitted_at = now()`
- Todos os membros ficam com donation_status = PENDING_DONATION
- Notifica monitor (escopo futuro)
- Retorna time atualizado

**Resposta:**
```json
{
  "success": true,
  "data": {
    "team_id": "uuid",
    "status": "PENDING_APPROVAL",
    "submitted_at": "2025-01-20T10:30:00Z",
    "members_count": 8
  },
  "message": "Time submetido para aprovação! Aguarde a confirmação do monitor."
}
```

---

#### 4.2.6 Sair do Time
**Endpoint:** `DELETE /api/teams/{team_id}/leave`

**Validações:**
- Usuário deve ser membro do time
- Time deve estar em DRAFT
- Usuário não pode ser owner

**Comportamento:**
- Remove registro de TeamMember
- Se era capitão, remove `team.captain_id`
- Atualiza `user.is_athlete = false` se não estiver em outros times
- Retorna sucesso

---

#### 4.2.7 Deletar Time
**Endpoint:** `DELETE /api/teams/{team_id}`

**Validações:**
- Apenas owner pode executar
- Time deve estar em DRAFT ou REJECTED

**Comportamento:**
- Remove todos os TeamMembers
- Atualiza `is_athlete` de todos os membros
- Deleta (soft delete) o time
- Retorna sucesso

---

### 4.3 Gestão de Times (Monitor)

#### 4.3.1 Listar Times Pendentes
**Endpoint:** `GET /api/teams?status=PENDING_APPROVAL`

**Validações:**
- Apenas monitor pode executar

**Resposta:**
Lista de times com membros e status de doação.

---

#### 4.3.2 Confirmar Doação de Membro
**Endpoint:** `PATCH /api/teams/{team_id}/members/{user_id}/confirm-donation`

**Validações:**
- Apenas monitor pode executar
- Time deve estar em PENDING_APPROVAL ou APPROVED
- Membro deve pertencer ao time
- donation_status deve ser PENDING_DONATION

**Comportamento:**
- Atualiza donation_status para DONATION_CONFIRMED
- Define `donation_confirmed_at = now()`
- Define `donation_confirmed_by = monitor_id`
- Retorna membro atualizado

---

#### 4.3.3 Aprovar Time
**Endpoint:** `POST /api/teams/{team_id}/approve`

**Validações:**
- Apenas monitor pode executar
- Time deve estar em PENDING_APPROVAL
- Todos os membros devem ter donation_status = DONATION_CONFIRMED

**Comportamento:**
- Muda status para APPROVED
- Define `approved_at = now()`
- Notifica owner (escopo futuro)
- Retorna time atualizado

---

#### 4.3.4 Rejeitar Time
**Endpoint:** `POST /api/teams/{team_id}/reject`

**Payload (SUGESTÃO FUTURA):**
```json
{
  "rejection_reason": "Documentação incompleta"
}
```

**Validações:**
- Apenas monitor pode executar
- Time deve estar em PENDING_APPROVAL

**Comportamento:**
- Muda status para REJECTED
- Define `rejected_at = now()`
- Define `rejection_reason` (futuro)
- Notifica owner (escopo futuro)
- Retorna time atualizado

---

## 5. Regras de Validação Consolidadas

### 5.1 Temporada
- ✅ Apenas uma temporada ativa por vez
- ✅ Nome e ano obrigatórios
- ✅ Período de inscrição: end > start
- ✅ Não pode finalizar sem todos jogos encerrados (futuro)
- ✅ Confirmação por digitação para finalizar

### 5.2 Modalidade
- ✅ Nome único
- ✅ min_members >= 1
- ✅ max_members >= min_members
- ✅ Overrides respeitam mesma regra

### 5.3 Time
- ✅ Nome não vazio
- ✅ Apenas durante período de inscrição
- ✅ Owner não pode sair (deve deletar time)
- ✅ Owner pode remover outros membros em DRAFT
- ✅ Submissão requer min_members
- ✅ Aprovação requer todas doações confirmadas
- ✅ Convite desativa ao submeter
- ✅ Usuário em apenas 1 time por modalidade/temporada

### 5.4 Membro
- ✅ Apenas 1 owner por time
- ✅ Apenas 1 captain por time
- ✅ Não pode estar em múltiplos times mesma modalidade
- ✅ Doação só confirmada por monitor
- ✅ Sair do time apenas em DRAFT (exceto owner)

---

## 6. Endpoints da API (Resumo)

### Seasons (Monitor)
```
POST   /api/seasons
GET    /api/seasons
GET    /api/seasons/{id}
PATCH  /api/seasons/{id}/open-registration
PATCH  /api/seasons/{id}/finish
DELETE /api/seasons/{id}
```

### Modalities (Monitor)
```
POST   /api/modalities
GET    /api/modalities
PATCH  /api/modalities/{id}
```

### Teams (Aluno)
```
POST   /api/teams
GET    /api/teams (listar meus times)
GET    /api/teams/{id}
POST   /api/teams/join/{invite_token}
POST   /api/teams/{id}/submit
PATCH  /api/teams/{id}/captain
DELETE /api/teams/{id}/members/{user_id}
DELETE /api/teams/{id}/leave
DELETE /api/teams/{id}
```

### Teams (Monitor)
```
GET    /api/teams?status=PENDING_APPROVAL
PATCH  /api/teams/{id}/members/{user_id}/confirm-donation
POST   /api/teams/{id}/approve
POST   /api/teams/{id}/reject
PATCH  /api/teams/{id}/members (adicionar membro)
```

### Users
```
POST   /api/users/register
GET    /api/users/me
POST   /api/auth/login (SUAP - futuro)
```

---

## 7. Sugestões Futuras

### 7.1 Alta Prioridade
- ❗ Motivo de rejeição de time (nova tabela ou campo)
- ❗ Transferência de ownership
- ❗ Time rejeitado voltar para DRAFT para correções
- ❗ Notificações push (submissão, aprovação, rejeição)

---

**Versão:** 1.0  
**Data:** Dezembro 2024  
**Tecnologia:** FastAPI + SQLAlchemy + PostgreSQL  
**Arquitetura:** Hexagonal (Ports & Adapters)