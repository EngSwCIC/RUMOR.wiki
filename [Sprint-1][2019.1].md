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

### Documentação

Para a documentação seguirá o padrão do RubyDoc e será feita em comentários de uma linha. O padrão de código que será utilizado será reenforçado pela gema Rubocop, um analisador de código estático.