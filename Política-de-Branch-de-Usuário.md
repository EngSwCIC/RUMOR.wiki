A política de branch levará em conta que há dois grupos distintos trabalhando sobre o mesmo projeto:
* Uma branch develop do grupo responsável pelo desenvolvimento da aplicação que interage com o usuário frequentador do RU (grupo de Usuário);
* Outra branch develop do grupo responsável pelo desenvolvimento da aplicação que interage com o cliente corporativo, responsável pelo fornecimento de informações acerca do cardápio e pelo recebimento dos feedbacks dos usuários (grupo de Gestão).

Adicionalmente, dentro da branch do grupo de Usuário, serão utilizadas branches por features. Esse método visa a facilitar a integração futura das features, uma vez que estas serão desenvolvidas em paralelo pelos programadores da equipe. 
