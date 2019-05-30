### Descrição do projeto:

O projeto visa construir um software capaz de fornecer aos estudantes da UNB uma tabela organizada com todos os almoços, jantares e cafés da manhã disponíveis no RU. Serão mostrados na tabela todos os horários de início das refeições, o dia que determinada refeição estará disponível e as opções possíveis de escolha. Será possível os alunos avaliarem as refeições com notas de 1 a 5 com o intuito do RU conseguir receber um feedback e poder evoluir a partir disso. Os alunos precisarão de uma conta para acessar o sistema e irão ser disponibilizadas contas administradoras. As contas administradoras terão funcionalidades que ajudarão o RU a manipular os dados obtidos, a conta administradora também poderá criar menus livremente. Ao final do projeto os estudantes poderão se informar sobre os menus do RU e poderão dar suas opiniões de forma mais prática com o objetivo de aprimorar o RU.

### Papéis para a sprint 2:

- Scrum Master : Caio Italo
- Product Owner : Gabriel Vasconcelos
- Developer : Antonio Souza
- Developer : Victor Ferreira

### Papéis para a sprint 3:

- Scrum Master : Gabriel Vasconcelos
- Product Owner : Victor Ferreira
- Developer : Antonio Souza
- Developer : Caio Italo

### Papéis para a sprint 4:

- Scrum Master : Antonio Souza
- Product Owner : Gabriel Vasconcelos
- Developer : Victor Ferreira
- Developer : Caio Italo

### Backlog

| Nº | Task                                                                             | Tempo | Responsável |
|----|----------------------------------------------------------------------------------|-------|-------------|
| 26 | Como um administrador, eu gostaria de editar um administrador cadastrado.        | 2     | Antônio     |
| 25 | Como um administrador, eu gostaria de excluir um administrador cadastrado.       | 2     | Antônio     |
| 24 | Como um administrador, eu gostaria de ver os administradores cadastrados.        | 2     | Antônio     |
| 23 | Como um administrador, eu gostaria de gerenciar os administradores cadastrados.  | 5     | Antônio     |
| 22 | Como um administrador, eu gostaria de cadastrar novos administradores            | 5     | Antônio     |
| 21 | Como um administrador, eu quero saber quais são as refeições mais bem avaliadas  | 5     | Victor      |
| 18 | Como um administrador, eu quero ver o resultado das pesquisas de satisfação      | 3     | Caio        |
| 12 | Como um usuário, eu quero visualizar o horário de funcionamento dos restaurantes | 8     | Victor      |
| 9  | Como um administrador, eu quero ter gerenciar os cardápios já cadastrados        | 8     | Gabriel     |
| 8  | Como um administrador, eu quero ter acesso aos cardápios já cadastrados          | 3     | Gabriel     |
| 6  | Como um usuário, eu quero visualizar o cardápio do dia                           | 5     | Caio        |

### Política de Branch
Cada feature desenvolvida sera baseada em uma issue, para isso será criada um branch com o padrão:

feature/nome-da-feature

* palavra chave feature + nome da feature separado por "-".

Outras branchs devem seguir o mesmo padrão mudando apenas a palavra chave.
palavras-chave: feature, fix, refactor, docs...

### Politica de commits

feat: add beta sequence  
^--^  ^---------------^  
|     |  
|     +-> Summary in present tense.  
|  
+-------> Type: chore, docs, feat, fix, refactor, style, or test.  

### Regra de negócio

## Regras de Negócio 

As regras de negócio definidas para projeto são:

**1. Consulta de cardápio**
* Não é necessário login para consultar o cardápio do dia. Na página inicial o usuário deve preencher dois campos: data e campus.
  * Data: Somente serão aceitas datas da semana atual
  * Campus: A lista de campi disponíveis será pré-definida e o usuário somente poderá escolher um campus dessa lista por vez.

**2. Compartilhamento do cardápio**
* Após consultar o cardápio, na tela onde é mostrado, o usuário poderá escolher entre copiar o link para compartilhá-lo ou fazer login no facebook, sendo gerado um post com o link do cardápio do dia.

**3. Consulta da localização do RU e do horário de funcionamento**
* Após consultar o cardápio, na tela onde é mostrado, o usuário poderá escolher consultar a localização do RU no campus escolhido anteriormente. O usuário não precisa adicionar nenhuma informação. Uma imagem com o mapa do campus com a localização no campus é mostrada em outra tela junto com o horário de funcionamento. 

**4. Avaliação do cardápio**
* Após consultar o cardápio, na tela onde é mostrado, o usuário poderá escolher avaliá-lo. Um formulário com a pesquisa de satisfação será mostrado em outra tela e o usuário deverá preencher os seguintes campos:
  * Nome [obrigatório]
  * E-mail [obrigatório]
  * Tipo de usuário [obrigatório] - Opções: Estudante, Professor, Funcionário, Outro - Especificar
  * Refeição [obrigatório] - Opções: Café da manhã, Almoço, Jantar
  * Notas - Opções: 0, 1, 2, 3, 4 e 5 por categoria - Opções de acordo com o tipo de refeição selecionado (Ex. Selecionando a refeição Almoço, as categorias são: Salada, Molho, Prato Principal, etc)
  * Considerações [opcional]

**5. Avaliação do restaurante como estabelecimento**
* O usuário poderá avaliar o ambiente do restaurante universitário ao escolher avaliar o restaurante na página inicial. Um formulário com a avaliação será mostrado em outra tela e o usuário deverá preencher os seguintes campos:
  * Nome [obrigatório]
  * E-mail [obrigatório]
  * Tipo de usuário [obrigatório] - Opções: Estudante, Professor, Funcionário, Outro - Especificar
  * Nota limpeza do restaurante - Opções: 0, 1, 2, 3, 4 e 5
  * Nota limpeza dos banheiros - Opções: 0, 1, 2, 3, 4 e 5
  * Nota organização do Caixa - Opções: 0, 1, 2, 3, 4 e 5
  * Nota porta-objetos - Opções: 0, 1, 2, 3, 4 e 5
  * Considerações [opcional]

### Documentação

Para a documentação seguirá o padrão do RubyDoc e será feita em comentários de uma linha. O padrão de código que será utilizado será reenforçado pela gema Rubocop, um analisador de código estático.