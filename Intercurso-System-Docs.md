# Visão geral
O sistema irá servir o evento "Intercurso" do IFRN, onde realizará a gestão de jogos, chaves, times e tudo que é atualmente anotado a mão pelos monitores do intercurso. O objetivo é automatizar todo o processo em um aplicativo mobile, além de informar alunos sobre os jogos que estão acontecendo atualmente e já aconteceram, e seu placar. Contar pontos por curso.

## 1. Sistema de roles principal
### User(Aluno):
* Ver jogos futuros, passados e acontecendo agora(Placar)
* Cadastrar times
* Pertencer a um time
* Login com SUAP
* Sistema de votação de aposta de quem vai ganhar(Jogo)

### Monitor
* Cria temporadas - Por ano, ex: "Intercurso 2025"
* Aceita solicitações/Cadastra times
* Cadastra jogos, atualiza placar e encerra
* Cria chaves de jogos

## 2. Abas principais do App
- Jogos: Mostra todos os jogos dividido por categoria
- Área do monitor: Apenas mostrada para login específico, gerencia jogos, tudo do monitor.
- Meus times: Vê times que usuário é inscrito, monitor vê todos e gerencia.

### Jogos
* Divisão por modalidades, dentro de cada modalidade:
* Partidas da modalidade(clicáveis) -> Detalhes da partida
* Nome da modalidade(clicáveis) -> Detalhes do campeonato (permite a alteração para temporadas antigas)
* Filtro com base no dia especificado
* Cadastro -> Página para cadastrar chaveamento de modalidade (por sorteio ou manualmente) - EXCLUSIVO MONITORES

### Monitor
* Solicitações -> Administrar solicitações de equipes
* Manipular partida -> Filtro de partidas pelo dia (hoje) -> Seleciona partida -> Inicia partida -> Altera placar e cartões -> Finaliza partida
