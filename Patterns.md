##  Tabelas

Colunas no singular separados por **snake_case**
Seguir padrão `created_at` e `updated_at` em todas as tabelas.
Sempre usar como prefixo o nome do pacote ou projeto ex: **bisc8_account**
> **bisc8** = nome do pacote \
    **_** = separador \
  **account** = nome da tabela 

Sempre utilizar migrations para criação e edição de tabelas
Tentar evitar chaves estrangeiras por questão de performance, usar indice para buscar , tratar questões de relacionamento na aplicação.

Colunas de relações usar o nome da tabela separadara underline e o nome do campo ex: **account_id**
>	**account**	= nome recurso \
	   **_**	= separador \
	**id**		= nome da coluna
	
## Views
Sempre no singular
Nomes de pastas e arquivos sempre separados por **snake_case** dentro da pasta **'Views'**
Sub pastas somente se tasks forem herdadas. exemplo: account/user 

## Controllers
Sempre no singular
Nomes **camelCase**, nome da task com sulfixo Controller exemplo: `AccountController`
Arquivos devem estar na pasta Controllers do projeto ou do pacote  

## Models
Sempre nome no singular
Nomes **camelCase**
Models sempre acessam dados do BD, usar o nome da tabela. Exemplo: **bisc8_account** terá o model `Account`

## Repository
Sempre nome no singular
Nomes **camelCase**
Regras de negocio e metodos basicos
Exemplo implementação: (Em breve)