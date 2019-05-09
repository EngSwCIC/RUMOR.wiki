Explicação do que fizemos na Segunda Sprint do RUMOR (Usuário).
## Datas:
**Início:** 09/11/2018  
**Fim:** 22/11/2018 (Apresentação em sala)


## Papéis desempenhados na equipe:
* Scrum Master: Luiz Martins
* Product Owner: Luíza Amanajás
* Developer: Rafael Bocorny - Trancou
* Developer: Roberta Costa
* Developer: Danillo Neves

## Planejamento:
**#10 Como usuário eu quero visualizar a pesquisa de satisfação atual** (3 Pontos)   
Responsável: Luíza Amanajás

**#17 Como usuário eu quero ver os horários de funcionamento** (3 Pontos) (TERMINO)   
Responsável: Luíza Amanajás

**#16 Como usuário eu quero visualizar onde cada RU fica** (3 Pontos)   
Responsável: Danillo Neves

**#19 Como usuário eu quero compartilhar um cardápio** (3 Pontos)   
Responsável: Danillo Neves

**#25 Como usuário eu quero responder a pesquisa de satisfação atual sobre o restaurante como estabelecimento** (2 Pontos)  
Responsável: Luiz Gustavo

**#2 Como usuário eu quero visualizar o cardápio por dia e campus** (3 Pontos)  
Responsável: Roberta Costa

## Dificuldades:
**Feature #2**: Dificuldade com bug do rails que apagava os campos das tabelas em Schema quando migrando entre bd's. Ao invés de "rails db:migrate RAILS_ENV=test" utilizar "rake db:test:prepare" antes de rodar o teste rspec.

**Feature #25**: Dificuldade em utilizar fixtures/factories para teste do Rspec.

## Resultados:
**#2 Como usuário eu quero visualizar o cardápio por dia e campus** (3 Pontos)  
Foram implementados os testes do Cucumber e Rspec para a feature.

**#10 Como usuário eu quero visualizar a pesquisa de satisfação atual** (3 Pontos)   
A feature foi implementa com os devidos testes no rspec e cucumber (código passou nos testes) e um banco de dados contendo informações de notas, campus e notas variando de 0 a 5.

**#11 Como usuário eu quero responder a pesquisa de satisfação atual sobre o cardápio** (2 Pontos) - (TESTES PENDENTES DA SPRINT 1 FORAM IMPLEMENTADOS)  
A feature foi implementada na branch "feature11_25_luiz"

**#16 Como usuário eu quero visualizar onde cada RU fica** (3 Pontos)   
A feature foi implementada como planejada. Em vez da API do Google(que seria o ideal, mas de difícil implementação), foram utilizadas imagens estáticas das localidades de cada Campus. Os testes no Cucumber foram implementados. Rspec não foi implementado pois não havia model nas features.

**#17 Como usuário eu quero ver os horários de funcionamento** (3 Pontos)   
A feature foi reimplementada com modificação na entrada de dados para a pesquisa, foram feitos os testes no rspec e cucumber (código passou nos testes) e um banco de dados contendo informações dos RUs de todos os campus.

**#19 Como usuário eu quero compartilhar um cardápio** (3 Pontos)   
Houve algumas mudanças na feature. Por isso, o Cucumber foi modificado também. Em vez de usar a API do facebook, a feature usa javascript para copiar o link do cardápio para o Clipboard do computador.

**#25 Como usuário eu quero responder a pesquisa de satisfação atual sobre o restaurante como estabelecimento** (2 Pontos)  
A feature foi implementada com testes funcionais tanto do Cucumber quanto do Rspec. Foi gerado arquivo de cobertura do Simplecov.  
A feature foi implementada na branch "feature11_25_luiz"
