# Mapa de Telas e Estados UI/UX — Intercurso (Figma)

**Versão:** 1.0 (outubro/2026) **Base:** Guia de Fluxos UI/UX — Intercurso (Mobile) v2.0, Especificação de Negócio e casos de uso UC001–UC018 **Convenção:** este documento descreve *quais telas e estados* o Figma deve cobrir para provar que o design atende ao backend e à especificação. Itens marcados **\[A CONFIRMAR\]** ou **\[A DEFINIR\]** dependem de decisão do time e vão para a página de Pendências de Produto, sem comportamento inventado.

---

## 1. Organização do Figma

| Página | Conteúdo |
| --- | --- |
| 00 | Design System |
| 01 | Público |
| 02 | Autenticação |
| 03 | Times |
| 04 | Perfil |
| 05 | Gestão (Monitor) |
| 06 | Admin |
| 07 | Próxima etapa |
| 08 | Futuro |
| Pendências de Produto | Decisões em aberto |

- Monte por **fluxos**, não por telas isoladas.
- **Ordem de execução:** Design System, navegação principal, Jogos, partida ao vivo, Times, criar/convidar/entrar/submeter equipe, aprovação do monitor, gestão da partida, chaveamento, Admin.
- Estimativa: MVP com cerca de 52 telas/estados; próxima etapa com 5 a 7 telas; futuro fora do desenvolvimento atual.

---

## 2. Design System (Página 00)

- Cores, tipografia, grid e espaçamento, ícones.
- Botões, inputs, selects, dropdowns, tabs, chips de filtro.
- Cards, listas e tabelas, avatares, badges de status.
- Top bar e navegação inferior.
- Modais, bottom sheets, toasts e alertas.
- Skeleton/loading, estados vazios e estados de erro.
- Componentes de placar, eventos de partida e chaveamento.

Toda tela de dados tem os estados **Normal, Carregando, Vazio e Erro**.

---

## 3. Acesso e Navegação

- Acompanhar o Intercurso não exige login. O app abre direto em **Jogos**, sem tela de login.
- A autenticação é pedida **somente quando o usuário tenta uma ação que depende de identidade ou permissão**, e a ação é retomada após o login.
- **Sem login:** Jogos, Modalidades, Modalidade, Partida, Classificação, Chaveamento, seleção de temporada pública e visualização do convite.
- **Exige login:** criar equipe, confirmar entrada por convite, Meus Times, Perfil, denunciar jogador, gestão e admin.
- Navegação inferior com **Jogos, Times e Perfil**. A aba de gestão aparece somente para monitor e admin.
- Não há onboarding.

---

## 4. Autenticação (Página 02)

**Tela: Login SUAP**

- Mensagem "Entre com sua conta SUAP para continuar." e botão **Entrar com SUAP**.
- Estados:
  - redirecionando para o SUAP;
  - erro no SUAP ("Não foi possível validar sua conta", com tentar novamente);
  - falha de conexão;
  - retorno à ação.
- **Retorno à ação:** quem estava entrando em uma equipe volta direto para a confirmação de entrada. Fluxo crítico.
- Login cancelado ou com falha devolve o usuário ao ponto anterior, sem perder o que preencheu.

---

## 5. Área Pública (Página 01)

### 5.1 Jogos

- Temporada atual, modalidades, próximos jogos, jogos ao vivo e finalizados.
- Filtros: **Data** (Hoje, Amanhã, Ontem, data específica) e **Status** (Todos, Ao vivo, Agendados, Finalizados).
- Estados: normal, carregando, sem jogos, erro, filtros aplicados.

### 5.2 Modalidades

- Lista de modalidades. Cada uma leva aos seus jogos.
- Estados: normal, loading, vazio, erro.

### 5.3 Modalidade

- Abas: **Jogos, Classificação, Chaveamento, Times**.
- Mostra temporada, lista de jogos e times participantes. Para visitantes, times aparecem só com nome e modalidade.
- Estados: normal, loading, erro, sem jogos, sem classificação, sem chaveamento.

### 5.4 Detalhe da Partida

Uma das telas mais importantes do app.

- Times, escudo ou foto, placar, status, cronômetro, período ou set.
- Linha do tempo de eventos: gols ou pontos, cartões, expulsões, pênaltis, encerramento de período ou set.
- Nome dos jogadores. **Matrícula nunca é exibida fora das telas de gestão.**
- Estados: agendada, ao vivo, pausada, intervalo, finalizada, disputa de pênaltis, sem eventos, loading, erro.

### 5.5 Classificação

- Tabela com posição, time, pontos, vitórias, empates, derrotas e saldo de gols. Adapta-se ao formato da modalidade.
- Estados: normal, loading, vazio, erro.

### 5.6 Chaveamento

- Árvore de fases (ex.: quartas até a final), permitindo acompanhar o avanço das equipes.
- Estados: normal, loading, chaveamento não criado, erro.

### 5.7 Seleção de Temporada

- Temporada ativa destacada e as demais em ordem decrescente.
- Visitante vê somente temporadas públicas. Monitor e admin veem também rascunhos.
- Estados: normal, loading, sem temporadas, erro.

---

## 6. Times (Página 03)

### 6.1 Meus Times

- Cards com nome, modalidade, número de membros, status e papel do usuário (dono, capitão ou membro). Filtro por temporada.
- Estados: normal, loading, erro, **nenhum time** ("Você ainda não participa de nenhuma equipe", com Criar equipe e Entrar por convite).

### 6.2 Criar Equipe

- Campos: nome (obrigatório), modalidade (obrigatória), foto (opcional).
- Estados: normal, criando, validação ("Nome da equipe é obrigatório"), inscrições fechadas, conflito de modalidade, falha de conexão.

### 6.3 Equipe Criada

- Mensagem de sucesso, status **Rascunho**, link de convite (ex.: `intercurso.app/convite/ABC123`).
- Ações: copiar link, compartilhar, gerenciar equipe.

### 6.4 Minha Equipe

- Nome, modalidade, foto, status, membros em relação ao mínimo e máximo (ex.: 5/8), dono e capitão.
- Estados por status, cada um com ações diferentes: **Rascunho, Aguardando aprovação, Aprovada, Rejeitada**.

### 6.5 Convidar Membros

- Link ou código, contador de membros, copiar, compartilhar, desativar convite.
- Estados: convite ativo, convite desativado, equipe cheia, equipe pronta para submissão.
- O convite é desativado automaticamente na submissão. **\[A CONFIRMAR\]** se pode ser reativado ou regenerado.

### 6.6 Entrar por Convite

- Antes de confirmar: nome da equipe, modalidade, número de membros e capitão. Botão **Entrar na equipe**.
- Estados: convite válido, inválido, expirado ou inativo, equipe cheia, usuário já é membro, conflito de modalidade, inscrições encerradas, login necessário.

### 6.7 Gerenciar Membros (dono, em Rascunho)

- Lista com papéis (dono, capitão, membro).
- Ações: definir capitão, remover membro (exceto o dono), sair da equipe (dono não sai, só exclui).
- Modais: remover membro, definir capitão. Toast: "Membro removido com sucesso."
- **\[A CONFIRMAR\]** se o capitão é obrigatório para submeter.

### 6.8 Revisar e Submeter Equipe

- Revisão com nome, modalidade, membros e capitão. Avisa que a equipe será bloqueada e aguardará aprovação do monitor.
- Botão **Enviar para aprovação**, seguido de modal de confirmação.
- Estados: membros insuficientes ("Faltam 2 membros"), inscrições encerradas, falha de conexão.

### 6.9 Acompanhar Equipe Submetida

- **Aguardando aprovação:** data de submissão e situação da doação de cada membro (pendente ou confirmada).
- **Aprovada:** equipe liberada para competir.
- **Rejeitada:** status, data e motivo, quando existir. Ação de excluir equipe.
- Após a submissão não há edição de membros nem saída.

### 6.10 Excluir Equipe (dono; Rascunho ou Rejeitada)

- Alerta de que todos os membros serão desvinculados.
- Exige digitar o nome exato da equipe.

---

## 7. Perfil (Página 04)

- Nome, e-mail, equipes e papel.
- **\[A CONFIRMAR\]** se a matrícula aparece no perfil do próprio usuário. O guia de fluxos determina que nunca é exibida fora das telas de gestão.

---

## 8. Gestão — Monitor (Página 05)

### 8.1 Painel

- Equipes aguardando aprovação, doações pendentes, partidas ao vivo, denúncias novas e status da temporada.

### 8.2 Temporadas

- Lista com status: Rascunho, Inscrições Abertas, Inscrições Encerradas, Em Andamento, Finalizada.
- **Criar:** nome, ano e modalidades. Nasce em Rascunho. Estados: validação, ano inválido, nome inválido, erro, sucesso.
- **Inscrições:** início e fim. Ações: abrir, adiar, encerrar, reabrir. Estado de data inválida.
- **Finalizar:** alerta de ação irreversível e digitação do nome exato da temporada.
- **\[A CONFIRMAR\]** como a troca de temporada ativa é feita.

### 8.3 Modalidades

- Lista e cadastro: nome, mínimo e máximo de membros, descrição, ícone.
- Formato de disputa: mata-mata, grupos com mata-mata, pontos corridos ou triangular.
- Tipo de placar: pontos em períodos ou sets.
- **Configuração de sets** (só quando necessário): pontos por set, pontos do set decisivo, sets necessários.

### 8.4 Aprovação de Equipes

- **Lista:** nome, modalidade, membros, data, doações e dono. Filtros por modalidade, doações e data, com ordenação.
- **Detalhe:** membros com papel e situação da doação.
- **Confirmar doação:** modal de confirmação, contador de pendentes e aviso "Equipe pronta para aprovação" ao zerar.
- **Aprovar:** só com todas as doações confirmadas, com modal de confirmação.
- **Rejeitar:** modal de confirmação. **\[A CONFIRMAR\]** a partir de quando o motivo é obrigatório.
- **Ajustar membros (excepcional):** adicionar ou remover, com motivo obrigatório.

### 8.5 Partidas

- **Lista:** filtros por temporada, modalidade, data e status.
- **Controle da partida** (provavelmente a tela mais complexa): placar, cronômetro, período, pausar e retomar. Ações: gol ou ponto, cartão amarelo, cartão vermelho, iniciar e encerrar período ou set, pênaltis, finalizar.
- **Registrar evento:** time, jogador e momento.
- **Cartão:** selecionar jogador. Vermelho aplica expulsão automaticamente.
- **Disputa de pênaltis:** placar, cobranças (gol ou perdeu) e finalizar disputa.
- **Finalizar partida:** mostra placar, vencedor e próxima fase.
- **Corrigir evento:** aviso de auditoria. Se o placar mudar, alerta crítico de que o resultado será alterado.

### 8.6 Chaveamento

- Configuração sugerida pelo sistema ou manual. **\[A CONFIRMAR\]** se o ajuste manual é permitido.
- Visualização completa e reorganização de posições. **\[A CONFIRMAR\]** até qual momento da temporada.

### 8.7 Denúncias (próxima etapa)

- Lista com categoria, data e jogador. Denúncias anônimas mostram "Autor oculto".
- Detalhe com categoria, descrição, data, autor e jogador denunciado.
- **\[A DEFINIR\]** fluxo de análise: estados, ações e registro de decisão.

---

## 9. Admin — Contas (Página 06)

- Lista de contas com papel e status.
- Criar conta (monitor ou admin), alterar papel e desativar, cada uma com modal de confirmação.
- Admin não pode remover o próprio papel nem desativar a própria conta.

---

## 10. Estados e Feedback

- **Carregamento:** skeleton em listas e detalhes; a interface continua respondendo.
- **Erro:** explica o que aconteceu, oferece a ação para resolver e mantém o que o usuário preencheu.
- **Sucesso:** toast ou confirmação, com o próximo passo quando houver.
- **Vazio:** explica o motivo e oferece a ação principal.
- **Validação:** campos com erro destacados antes do envio.
- **Ação indisponível:** desabilitada, com o motivo visível.
- **Confirmação destrutiva:**
  - digitar o nome exato: excluir equipe e finalizar temporada;
  - confirmação simples: remover membro e rejeitar equipe.
- **Auditoria:** correção de evento, ajuste de membros e mudança de papel avisam que serão registrados.

---

## 11. Priorização

**MVP**

1. Design System e navegação principal.
2. Área pública: jogos, partida ao vivo, modalidade, classificação, chaveamento, temporada.
3. Login SUAP com retomada da ação.
4. Times: criar, convidar, entrar, gerenciar membros, submeter, acompanhar, excluir.
5. Monitor: temporadas, modalidades, aprovação de equipes e doações.
6. Monitor: partidas e chaveamento.
7. Admin: contas.

**Próxima etapa**

1. Denúncias (UC018), com tela de análise do monitor.
2. Notificações push. **\[A DECIDIR\]** a especificação de negócio as lista como alta prioridade.
3. Histórico e rastreabilidade de ações.
4. Estatísticas (artilharia, vitórias, pontos).

**Futuro**

1. Votação e apostas. **\[A CONFIRMAR\]** se permanece fora do escopo.

---

## 12. Pendências de Produto

Reunir em uma página do Figma, sem desenhar comportamento além do definido:

- Matrícula no perfil do próprio usuário.
- Capitão obrigatório para submeter.
- Reativar ou regenerar convite.
- Motivo obrigatório na rejeição de equipe.
- Troca de temporada ativa.
- Chaveamento manual e reorganização.
- Fluxo de análise de denúncias.
- Push na MVP ou na próxima etapa.

---

**Notas**

- Este documento define cobertura de telas e estados, não layout, cores ou tipografia.
- Toda decisão visual deve respeitar as regras, validações e estados descritos aqui e no Guia de Fluxos UI/UX.