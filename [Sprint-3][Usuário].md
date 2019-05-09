Explicação do que fizemos na Terceira Sprint do RUMOR (Usuário).
## Datas:
**Início:** 22/11/2018  
**Fim:** 06/12/2018 (Apresentação em sala)


## Papéis desempenhados na equipe:
* Scrum Master: Roberta Costa
* Product Owner: Danillo Neves
* Developer: Luíza Amanajás
* Developer: Luiz Martins
* Developer: Rafael Bocorny (trancou)

## Planejamento:
**1) Maior cobertura dos testes das features implementadas em sprints anteriores. (Verificação com o uso da ferramenta SimpleCov).**  
**2) Documentação do código utilizando gem RDoc (Sdoc)**  
**3) Métricas ABC Score e Completude Ciclomática (gem's Flog e Saikuro inclusas na gem metric_fu)**  

## Dificuldades:
Merge entre as branchs

## Resultados:
**1)** branch feature11_25_luiz (responsável Luiz Martins): simplecov com cobertura de 100% nas classes controller e model utilizadas na implementação das features.  
Flog com average de 10,12 e Saikuro com valores inferiores a 10 nos métodos.  
**2)** (Responsável Danillo Neves) branch dan_sprint3: **POR FAVOR VER O README DESSA BRANCH**

**3)** Branch working_hour_feature e views_rating_feature (Luíza Amanajás):  
Merge com a branch develop_grupo_5 e linkagem da página principal com as outras. Testes do cucumber e rspec ajustados. 

**3)** Branch feature_consultar_cardapio (Roberta Costa):
Todos os cenários de bdd rodando, todos os testes de rspec verder. Simplecov com cobertura de 93%. Métricas Flog e Saikuro podem ser melhoradas apagando alguns métodos não utilizados na Welcome Controller.