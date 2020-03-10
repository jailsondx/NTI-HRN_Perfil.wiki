Cada setor tem uma forma de pesquisa diferente no **IF**, o fazendo se agrupar com vario locais ou não.

Segue uma lista da separação dos setores e suas lógicas dentro de seus respectivos IFs para que seus contadores sejam atualizados/somados:

* ADMINISTRAÇÃO:... _SE_ a palavra "**ADMINISTRAÇÃO >**" for igual a _TRUE_;
* NAF:... _SE_ a palavra "**NAF**" for igual a _TRUE_;
* NAC:... _SE_ a palavra "**NAC**" for igual a _TRUE_;
* NUTRIÇÃO:... _SE_ a palavra "**NUTRI**" for igual a _TRUE_;
* CLINICA/INTERNAÇÃO:... _SE_ as palavras "**CLINICAS**" OU "**CLÍNICAS**" OU "**UCE**" forem igual a _TRUE_; e no IF inferior as palavras "**OBST**" OU "**FARM**" OU "**ENGENHARIA**" DEVEM SER _FALSAS_ (contador é atualizado no _ELSE_);