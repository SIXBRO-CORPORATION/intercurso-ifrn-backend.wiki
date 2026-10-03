# Guia de Fluxos UI/UX — Intercurso (Mobile)

**Versão:** 2.0 (revisão de outubro/2026)
**Base:** ADR 0004 (Modelo de Acesso), Especificação de Negócio e casos de uso UC001–UC018
**Convenção:** este documento descreve *o quê* deve acontecer. Itens marcados **[A CONFIRMAR]** dependem de decisão do time antes da implementação.

---

## 1. Acesso e Navegação

- Acompanhar o Intercurso não exige login. A autenticação é pedida somente quando o usuário tenta uma ação que depende de identidade ou permissão.
- **Visitante** vê: temporada ativa, modalidades, jogos, detalhe de partida (placar, cronômetro, eventos), classificação, chaveamento, acompanhamento ao vivo, e nome e modalidade das equipes inscritas.
- **Visitante não vê:** matrícula de nenhum usuário, membros de equipe, convites ou dados de gestão.
- **Aluno** vê o que o visitante vê, mais suas equipes, convites, denúncias e push.
- **Monitor** vê o que o aluno vê, mais as telas de gestão.
- **Admin** tem acesso de monitor e gerencia contas de monitor e admin. **[A CONFIRMAR]** se há permissões exclusivas além disso.
- Navegação inferior com as abas Jogos, Times e Perfil. A aba de gestão aparece somente para monitor e admin.
- Não há fluxo de onboarding.

---

## 2. Autenticação

- Ação restrita solicita login no momento em que é tentada e é retomada após o login.
- Login cancelado ou com falha devolve o usuário ao ponto anterior, sem perder o que ele preencheu.
- Login via SUAP fornece nome, CPF, matrícula e e-mail. O cadastro é criado no primeiro acesso e atualizado nos seguintes.
- Falhas de conexão ou de validação com o SUAP são informadas ao usuário.

---

## 3. Área Pública (Visitante e demais perfis)

### 3.1 Jogos

- Lista as modalidades da temporada ativa. Cada modalidade leva aos seus jogos.
- Filtros sempre visíveis:
  - **Data:** Hoje, Amanhã, Ontem ou data específica.
  - **Status:** Todos, Ao vivo, Agendados, Finalizados.
- Cada jogo mostra times, placar (quando iniciado), data e horário, status e destaque visual para jogo ao vivo.
- Placares de jogos ao vivo são atualizados sem ação do usuário. Atualização manual é alternativa aceitável.

### 3.2 Detalhe da Partida

- Exibe times, placar, status e cronômetro (quando em andamento).
- Exibe períodos ou sets conforme a modalidade, e disputa de pênaltis quando houver.
- Exibe linha do tempo de eventos: gols ou pontos, cartões, expulsões, pênaltis e encerramentos de período ou set.
- Exibe nome dos jogadores. **Matrícula nunca é exibida fora das telas de gestão.**

### 3.3 Modalidade

- Página com jogos da modalidade, times participantes, classificação e chaveamento da temporada selecionada.
- Filtro de temporada para consultar edições anteriores.
- Para visitantes, times aparecem somente com nome e modalidade.
- Estatísticas da modalidade: escopo futuro.

### 3.4 Filtro de Temporada

- A temporada ativa é o padrão. As demais aparecem em ordem decrescente, com a temporada visualizada claramente indicada.
- Temporadas em rascunho são visíveis apenas para monitor e admin.
- A seleção se mantém durante a navegação no mesmo contexto.

---

## 4. Times (Aluno)

### 4.1 Meus Times

- Lista somente as equipes em que o usuário está.
- Para cada equipe: nome, modalidade, número de membros, status e papel do usuário (dono, capitão ou membro).
- Filtro por temporada, para ver equipes de edições anteriores.
- Estado vazio com ação para criar ou entrar em equipe.

### 4.2 Criar Equipe

**Pré-condições:** usuário autenticado; inscrições abertas; modalidade ativa na temporada; usuário sem outra equipe na mesma modalidade e temporada.

**Informa:** nome (obrigatório), modalidade (obrigatória), foto (opcional).

**Resultado:** equipe criada em Rascunho; usuário registrado como dono e primeiro membro; link de convite exibido com opção de compartilhar; próximos passos explicados.

**Erros:**
- Inscrições fechadas: informar quando abrirão.
- Conflito de modalidade: informar qual equipe impede a ação.
- Dados inválidos: destacar os campos.
- Falha de conexão: permitir nova tentativa.

### 4.3 Convidar Membros

- Dono de equipe em Rascunho vê o link de convite, pode copiá-lo e compartilhá-lo pelo sistema.
- Mostra membros atuais em relação ao mínimo e ao máximo da modalidade, e se a equipe está pronta para submissão.
- Dono pode desativar o convite. **[A CONFIRMAR]** se o convite pode ser reativado ou regenerado. Hoje isso não existe no sistema.
- O convite é desativado automaticamente na submissão.

### 4.4 Entrar por Convite

- Antes de confirmar, mostra nome da equipe, modalidade, membros atuais e capitão.
- Sem login: solicita login e retoma o convite depois.
- Erros:
  - convite inválido ou inativo;
  - equipe cheia;
  - usuário já é membro (leva à página da equipe);
  - conflito de modalidade;
  - inscrições fechadas.

### 4.5 Gerenciar Membros (dono, em Rascunho)

- Lista membros com papel. Indica o dono e o capitão, se houver.
- **Remover membro:** qualquer membro exceto o dono, com confirmação simples.
- **Definir capitão:** um por equipe, entre os membros que não são o dono. **[A CONFIRMAR]** se o capitão é obrigatório para submeter. Hoje não é.
- **Sair da equipe:** membro pode sair em Rascunho. Dono não sai; só pode excluir a equipe.

### 4.6 Submeter Equipe

**Pré-condições:** dono; equipe em Rascunho; inscrições abertas; número de membros igual ou maior que o mínimo da modalidade.

**Antes de confirmar, exibe:** nome, modalidade, membros e capitão. Explica que:
- a equipe será travada e não aceitará mais membros;
- a equipe aguarda aprovação do monitor;
- cada integrante terá a doação confirmada pela organização.

**Erros:** membros insuficientes (informar quantos faltam), fora do período de inscrições, falha de conexão.

### 4.7 Acompanhar Equipe Submetida, Aprovada ou Rejeitada

- **Aguardando aprovação:** data de submissão, membros com situação de doação (pendente ou confirmada) e aviso de que a equipe aguarda o monitor.
- **Aprovada:** equipe liberada para competir.
- **Rejeitada:** status e data. Motivo, quando existir. Dono pode excluir a equipe.
- Após a submissão não há edição de membros, de dados da equipe nem saída.

### 4.8 Excluir Equipe (dono; em Rascunho ou Rejeitada)

- Alerta que todos os membros serão desvinculados.
- Exige digitar o nome exato da equipe para confirmar.

### 4.9 Denunciar Jogador (UC018)

- Disponível apenas para alunos autenticados inscritos na temporada ativa.
- Acessível pelo card do jogador e pelo detalhe de partida finalizada.
- Informa categoria, descrição e, opcionalmente, envio anônimo. Anonimato vale apenas para o monitor.
- Confirmação do envio com mensagem de sucesso.

---

## 5. Gestão (Monitor e Admin)

### 5.1 Painel

Mostra pendências: equipes aguardando aprovação, doações pendentes, partidas em andamento, denúncias novas e status da temporada atual.

### 5.2 Temporadas

**Criar:** nome, ano (igual ou posterior ao atual) e modalidades. Nasce em Rascunho.

**Inscrições:**
- Definir início e fim do período. O fim deve ser posterior ao início.
- Ações disponíveis conforme o status: editar datas e adiar abertura (em Rascunho); encerrar inscrições antecipadamente (com inscrições abertas); reabrir inscrições (após encerramento).

**Temporada ativa:** apenas uma por vez. **[A CONFIRMAR]** como a troca de temporada ativa é feita.

**Finalizar:** só com a temporada em andamento e todas as partidas encerradas. Alerta que a ação é irreversível e exige digitar o nome exato da temporada.

**Estados exibidos:** Rascunho, Inscrições Abertas, Inscrições Encerradas, Em Andamento, Finalizada.

### 5.3 Modalidades

**Cadastrar:**
- nome (único);
- mínimo e máximo de membros (mínimo ≥ 1; máximo ≥ mínimo);
- descrição e ícone (opcionais);
- formato de disputa: mata-mata, grupos com mata-mata, pontos corridos ou triangular;
- tipo de placar: por pontos em períodos, ou por sets;
- disputa de terceiro lugar (sim ou não).

**Se o placar for por sets** (ex.: vôlei): pontos por set, pontos do set decisivo e sets necessários para vencer.

**Editar:** limites e descrição. Alteração que afete equipes existentes: alerta de impacto (escopo futuro).

### 5.4 Aprovação de Equipes

**Lista:** equipes aguardando aprovação, com nome, modalidade, número de membros, data de submissão, doações confirmadas e pendentes, e dono. Permite ordenar e filtrar. Destaca equipes com todas as doações confirmadas.

**Detalhe:** membros com papel, situação de doação e data de entrada.

**Ações:**
- **Confirmar doação de um integrante.** Mostra quantas faltam. Ao confirmar a última, indica que a equipe pode ser aprovada.
- **Aprovar:** só com todas as doações confirmadas. Exige confirmação. Registra monitor e data.
- **Rejeitar:** exige confirmação. **[A CONFIRMAR]** a partir de quando o motivo passa a ser obrigatório. Hoje está previsto para o futuro.
- **Ajustar membros (excepcional):** adicionar ou remover, com motivo registrado. Respeita limites e a regra de uma equipe por modalidade.

### 5.5 Partidas

**Lista:** partidas da temporada e da modalidade, com opção de iniciar.

**Durante a partida:**
- iniciar, pausar e retomar o cronômetro;
- iniciar e encerrar períodos ou sets;
- registrar gols ou pontos;
- registrar cartões amarelo e vermelho (a expulsão é aplicada automaticamente pelo sistema);
- conduzir disputa de pênaltis: iniciar, registrar cobranças e encerrar;
- encerrar set de vôlei, com sugestão de encerramento da partida quando o número de sets necessário for atingido.

**Finalizar:** encerra a partida e leva o vencedor à próxima fase do chaveamento.

**Corrigir evento:** desfazer ou excluir evento, inclusive em partida finalizada. Exibe aviso de auditoria. Se o placar mudar, exibe alerta crítico antes de confirmar.

Placar e eventos são refletidos ao vivo para visitantes.

### 5.6 Chaveamento

- Criar a partir de uma configuração sugerida pelo sistema ou manual. **[A CONFIRMAR]** se a configuração pode ser ajustada manualmente.
- Visualizar o chaveamento completo.
- Reorganizar as posições. **[A CONFIRMAR]** até qual momento da temporada isso é permitido.

### 5.7 Denúncias

- Lista de denúncias da temporada, com categoria, descrição, data e autor. Denúncias anônimas não exibem autor.
- **[A DEFINIR]** o fluxo de análise: estados, ações e registro de decisão.

### 5.8 Contas (Admin)

- Criar conta de monitor ou admin.
- Alterar papel de uma conta.
- Desativar conta.
- Admin não pode remover o próprio papel de admin nem desativar a própria conta.

---

## 6. Estados e Feedback

**Carregamento:** indicador em listas, detalhes e ações que alteram dados. A interface continua respondendo durante o carregamento.

**Erro:** explica o que aconteceu e a causa provável. Oferece a ação para resolver (tentar de novo, fazer login, entender a regra) e mantém o que o usuário preencheu.

**Sucesso:** confirma a ação, indica o próximo passo quando houver e atualiza a tela.

**Vazio:** explica o motivo e oferece a ação principal quando houver.

**Validação:** campos com erro são destacados antes do envio. Nome e datas são validados enquanto o usuário digita.

**Ação indisponível:** aparece desabilitada, com o motivo visível.

**Confirmação destrutiva:** exige confirmação explícita e explica as consequências.
- Digitar o nome exato: excluir equipe e finalizar temporada.
- Confirmação simples: remover membro e rejeitar equipe. **[A CONFIRMAR]** se essas duas ações passam a exigir digitação.

---

## 7. Acessibilidade

- Contraste adequado em todo o texto.
- Nenhuma informação depende somente de cor. Ao vivo, por exemplo, também é indicado por texto.
- Elementos interativos com área mínima de toque.
- Leitores de tela recebem rótulos descritivos e anunciam mudanças de estado (carregamento, erro, sucesso).

---

## 8. Priorização

**MVP**
1. Área pública: temporada ativa, modalidades, jogos, detalhe de partida ao vivo, classificação e chaveamento.
2. Login via SUAP com retomada da ação.
3. Criar equipe, convidar, entrar por convite, gerenciar membros, definir capitão e submeter.
4. Monitor: temporadas, modalidades, aprovação de equipes e confirmação de doações.
5. Monitor: partidas e chaveamento.

**Próxima etapa**
1. Denúncias (UC018), incluindo a tela de análise do monitor.
2. Notificações push. **[A DECIDIR]** a especificação de negócio lista como alta prioridade, mas este guia as coloca aqui.
3. Histórico e rastreabilidade de ações.
4. Motivo de rejeição.
5. Regenerar convite.
6. Busca e filtros avançados.
7. Estatísticas e painéis.

**Futuro**
1. Votação e apostas em jogos. **[A CONFIRMAR]** se permanece fora do escopo atual.
2. Transferência de dono da equipe.
3. Equipe rejeitada voltar a Rascunho para correções.
4. Gestão de múltiplas temporadas.

---

**Notas**
- Este documento não define layout, componentes, cores ou tipografia. Essas decisões são do design.
- Toda decisão visual deve respeitar as regras, validações e estados descritos aqui.