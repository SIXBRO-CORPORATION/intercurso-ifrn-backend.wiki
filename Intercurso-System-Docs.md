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

<img src="https://github.com/user-attachments/assets/98836548-644d-4cde-a796-11d84e1be893" width="350">


### Monitor
* Solicitações -> Administrar solicitações de equipes
* Manipular chaveamento -> Seleciona Campeonato -> Adicionar Chaveamento -> Sorteia(random) opção para alterar/cadastrar manualmente
* Manipular partida -> Filtro de partidas pelo dia (hoje) -> Seleciona partida -> Inicia partida -> Altera placar e cartões -> Finaliza partida

### Meus times
Aluno:
* Se estiver inscrito em algum time: mostra todos os times que está inscrito
* Permite clicar em time e ver detalhes do time(Nome, logo, participantes)

Monitor:
* Consegue ver todos os times cadastrados
* Filtro por modalidade
* Consegue ver detalhes do time e editar atributos

## 3. Fluxos 
### Cadastrar Temporada
Cada ano do Intercurso é marcado por uma temporada que contém modalidades, partidas e times.
Ao início de cada ano uma temporada é iniciada e os jogos ficam salvos nela.

Área do monitor -> Temporadas -> Lista de temporadas -> Cadastrar Temporada

#### Formulário:
* Nome da temporada, ex: "Intercurso 2025/26"
* Select: modalidades disponíveis na temporada
* Data de abertura(Opcional) e editável depois

Só é permitido uma temporada ativa por vez.

#### Finalizar uma temporada:  
Uma vez que a temporada for ativa, é possível finalizar ela - Fazer verificação para certeza de ação:  
Ex: "Digite 'Finalize Intercurso 2025/26'"  
Área do monitor -> Temporadas -> Lista de temporadas -> Detalhes da temporada -> 3 pontinhos(ou algo do tipo) -> Finalizar temporada -> Modal de confirmação  

#### Período de inscrição:  
Uma vez a temporada criada é possível abrir as inscrições:
Área do monitor -> Temporadas -> Lista de temporadas -> Detalhes da temporada -> Abrir inscrições -> Modal de confirmação e seleção de período de inscrição -> Confirmar

### Cadastrar Time - UI de Steps
Primeiro Step:
* Nome do time
* Modalidade
* Logo
* Botão próximo e cancelar
> **Sugestão UI:**  
> Primeiro, seletor de foto centralizado com imagem default na tela em cima em forma redonda, quando selecionado foto fica a selecionada.  
> Campo Nome de Texto  
> Campo Modalidade de Select  

Segundo Step:
* Integrantes com Nome, Matrícula e CPF
* Botão próximo e voltar

Terceiro Step:
* Revisão do time(logo, nome, modalidade, integrantes)
* Botão de confirmar
* Botão próximo e voltar

Time é cadastrado e marcado como **INATIVO** até o recebimento do alimento. Após o recebimento, o monitor poderá marcar o time como **ATIVO** manualmente
Matrículas/CPFs o quais estejam inscritos em um time terão o campo "Atleta" como TRUE, e o time em que ele estiver será mostrado na página "Meus Times".

<img src="https://github.com/user-attachments/assets/61b48566-a0cb-4509-b4eb-9a528dd04b1a" width="350">


### Cadastrar/Sortear Chaveamento de Modalidade