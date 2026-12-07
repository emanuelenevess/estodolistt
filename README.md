

# EsToDoList


**Autor(a):** Emanuele de Oliveira Neves
**Turma:**  Técnico em Desenvolvimento de Sistemas, 2026/2
**Unidades curriculares:** Projetos de Software I - Programação Back-end - Banco de Dados
**Professores:** João Paulo Lepinsk de Macedo | Rafael Ribas de Lima
**Escola:** SENAI/SESI Itapeva

\---

## Sobre o projeto


O projeto Estodolist foi desenvolvido para a organização de tarefas, a fim de auxiliar o gerenciamento do dia a dia. O sistema é direcionado principalmente ao público acadêmico que enfrenta desafios como a perda de prazos e a desorganização das atividades. O objetivo principal é substituir as anotações físicas e centralizar tudo o que o estudante precisa em um único lugar, de forma simples e intuitiva.

## Funcionalidades


* \[x] Entrar no sistema com login e sair (logout)
* \[x] Proteger as páginas: sem login, o sistema manda para a tela de entrada
* \[x] Cadastrar tarefa, com nome, descrição, categoria, prazo e prioridade
* \[x] Listar as tarefas, com a prioridade e o status de cada uma
* \[x] Validar o formulário (campos obrigatórios e prazo válido)
* \[x] Concluir tarefa
* \[x] Editar tarefa
* \[x] Excluir tarefa, com tela de confirmação
* \[x] Reabrir tarefa concluída (desafio da Aula 19)
* \[ ] Publicar o sistema na internet (deploy), previsto para a próxima aula

## Telas

|Login|Lista de tarefas|
|-|-|
|!\[Tela de login](docs/prints/login.png)|!\[Lista de tarefas](docs/prints/lista.png)|

|Nova tarefa|Tarefa concluída e botão Reabrir|
|-|-|
|!\[Formulário de nova tarefa](docs/prints/formulario.png)|!\[Tarefa concluída com o botão Reabrir](docs/prints/reabrir.png)|

## Tecnologias usadas

|Parte|Tecnologia|
|-|-|
|Linguagem|Python 3|
|Framework web|Flask|
|Páginas (templates)|HTML com Jinja|
|Estilo|Tailwind CSS (pela CDN) e um `style.css`|
|Banco de dados|MySQL|
|Conexão com o banco|mysql-connector-python|
|Controle de versão|Git e GitHub|

## Como rodar no seu computador

### O que você precisa ter instalado

* Python 3 (confira com `python --version`)
* MySQL Server e MySQL Workbench
* Git

### Passo a passo

**1. Baixe o projeto**

```
git clone https://github.com/\[emanuelenevess ]/\[EsToDoLiST-web].git
cd \[EsToDoLiST-web]
```

**2. Instale as bibliotecas**

```
pip install flask mysql-connector-python
```

**3. Crie o banco de dados**

Abra o arquivo `scriptbd.sql` no MySQL Workbench e clique no raio para executar.

> \*\*Atenção:\*\* esse script apaga o banco `estodolist` e todas as tarefas cadastradas toda vez que é executado.

**4. Confira a conexão com o banco**

No arquivo `database.py`, na função `conectar`, confira se `host`, `user`, `password` e `database` são os do **seu** MySQL.

**5. Ligue o sistema**

```
python app.py
```

**6. Abra no navegador**

Acesse `http://localhost:5000`. O login de teste está definido no início do `app.py` (`ADMIN\_EMAIL` e `ADMIN\_SENHA`).


## Estrutura do projeto


```
EsToDoList/
├── app.py                 # Rotas do site (o "cérebro")
├── database.py            # Funções que conversam com o banco (SQL)
├── scriptbd.sql           # Cria o banco e a tabela
├── static/
│   └── style.css          # Estilos próprios
├── templates/
│   ├── base.html          # Molde de todas as páginas
│   ├── \_mensagens.html    # Mensagens (flash) de aviso
│   ├── index.html         # Lista de tarefas
│   ├── formulario.html    # Cadastrar e editar tarefa
│   ├── confirmar\_exclusao.html
│   └── login.html
└── README.md
```

## Rotas do sistema

|Rota|Método|O que faz|
|-|-|-|
|`/`|GET|Mostra a lista de tarefas|
|`/login`|GET e POST|Mostra o formulário e confere e-mail e senha|
|`/logout`|GET|Encerra o acesso e volta para o login|
|`/adicionar`|GET e POST|Mostra o formulário e cadastra a tarefa|
|`/editar/<id>`|GET e POST|Mostra o formulário preenchido e salva a alteração|
|`/concluir/<id>`|POST|Muda o status da tarefa para Concluída|
|`/reabrir/<id>`|POST|Volta a tarefa concluída para Pendente|
|`/excluir/<id>`|GET e POST|Pede a confirmação e apaga a tarefa|

## Banco de dados

Tabela `tarefa`:

|Coluna|Tipo|Observação|
|-|-|-|
|`idTarefa`|INT|Chave primária, numerada sozinha pelo MySQL|
|`nomeTarefa`|VARCHAR(30)|Obrigatório|
|`descricao`|VARCHAR(100)|Opcional|
|`categoria`|VARCHAR(30)|Obrigatório|
|`dataPrazo`|DATE|Obrigatório|
|`prioridade`|ENUM|`ALTA`, `MEDIA` ou `BAIXA`|
|`status`|ENUM|`Pendente`, `Concluída` ou `Não realizada` (padrão: Pendente)|

## Desafio da Aula 19: reabrir tarefa



**O problema:** Por que o botão Reabrir é útil?  O botão reabrir possibilita  que a conclusão da atrefa seja desfeita, caso o usuário tenha apertado o botão sem querer.
O que acontecia antes dele? Antes a tarefa ficava concluída para sempre e o usuário teria que excluir a antiga e criar uma nova.

**Como resolvi:**

* Em `database.py`: A função `reabrir\_tarefa` desfaz a conclusão de uma tarefa, alterando o status dela no banco de dados de "Concluída" de volta para "Pendente" (ou "Aberta"), para que ela volte a aparecer como uma tarefa ativa na sua lista. Ela usa o comando UPDATE com uma cláusula WHERE para alterar apenas a tarefa específica.

* Em `app.py`: A rota `/reabrir/<id>` confere A rota /reabrir/<int:idtarefa> faz duas verificações principais antes de alterar o banco de dados. Ela aceita apenas POST por segurança e padrão da web.

* Em `index.html`: O botão aparece apenas nas tarefas concluídas por meio de uma estrutura condicional do Jinja2 ({% if ... %}) dentro do loop que lista as tarefas no index.html.

**O que aprendi / maior dificuldade:** Eu aprendi muito sobre o jinja 2, que apesar de ser complexo nos comandos, ele facilida muito na conexão co HTML, database e python. Também aprendi muito sobre as rotas no python, pois elas são essenciais para conectar o html e o database, para fazer o navegador achar os caaminhos, botões, funções corretamentes.

## Limitações conhecidas


* A chave secreta da sessão, a senha do MySQL e o login de teste ainda estão escritos **dentro do código**. Isso é aceitável só no seu computador. Antes de publicar o sistema na internet, esses segredos vão para variáveis de ambiente (assunto da próxima aula).
* Existe um único usuário de teste; não há cadastro de usuários.
* \[ele ainda não está hospedado em um banco de daos ]

## Próximos passos

* \[ x ] Publicar o sistema na internet (deploy)
* \[ ] Mover os segredos do código para variáveis de ambiente
* \[ ] \[Uma ideia sua: filtrar por categoria, ordenar por prazo, buscar por nome...]

## Autor(a)

**\[Emanuele de Oliveira Neves]**

* GitHub: [https://github.com/emanuelenevess](https://github.com/emanuelenevess)
* E-mail: \[emanuelenevess.com]


