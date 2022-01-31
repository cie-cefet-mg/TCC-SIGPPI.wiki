<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.14.0/devicon.min.css">
<img src="imagens/capa2.png"/>  

# Bem vindo ao Projeto SIGPPI!
## Missão & Objetivo

O sistema web tem como finalidade principal simplificar a manutenção de Propriedades Intelectuais (PIs) associadas às instituições de ensino públicas, sendo o foco principal o Centro Federal de Educação Tecnológica de Minas Gerais (CEFET-MG). O sistema será utilizado pelos responsáveis administrativos na Coordenação de Empreendedorismo e Inovação. Até o momento, o gerenciamento de PIs, pagamentos e eventos relacionados à elas ocorre de forma manual, desprendendo um grande volume de tempo. Visa-se trazer uma automatização em tais processos, tornando o trabalho da coordenação mais eficiente

## Configurações para utilização
Nessa seção você encontra informações sobre como efetuar as configurações iniciais na sua máquina de modo a executar o sistema.
<details><summary>Clique aqui para visualizar as instruções</summary>  

### Clonando o repositório
Inicialmente, conforme o esperado, deve-se clonar o repositório correspondente ao sistema em desenvolvimento. Para tanto, pode-se utilizar o recurso "clone or download zip" do github. Outra ferramenta útil caso você tenha acesso à edição é o gitkraken. 

### Configurando um ambiente virtual
De modo a executar o sistema com segurança e eficiência, é importante a configuração de um ambiente virtual na máquina hospedeira, o que é feito através dos comandos:

```
virtualenv env
source env/bin/activate
pip install -r requirements.txt
```

* virtualenv env: responsável pela criação do ambiente virtual
* source env/bin/activate: responsável pela ativação do ambiente virtual criado
* pip install -r requirements.txt: responsável pela instalação das dependências requeridas para o funcionamento adequado do software
  * Caso você efetue novas modificações as quais fazem uso de outras dependências, não se esqueça de utilizar o comando a seguir para efetuar o salvamento destes novos requisitos.  

```
pip freeze > requirements.txt
```
### Banco de Dados & Migrações
Para a utilização do banco de dados e a efetuação correta da estruturação de tabelas, antes de executar o servidor é importante entrar na pasta src, na qual está o arquivo de configuração "manage.py" e executar os seguintes comandos:
```
python3 manage.py makemigrations
python3 manage.py migrate
```

* Makemigrations: verifica a existência de modificações nos modelos ou "models" e, em caso afirmativo, cria migrações que refletirão essas mudanças no banco de dados.
* Migrate: responsável por aplicar as migrações criadas. 

### Servidor e acesso ao sistema
Feitas as configurações expostas acima, pode-se então executar o servidor e fazer acesso ao sistema. Para tanto, utiliza-se o comando:
```
python3 manage.py runserver
```
Com isso, tem-se a geração de um link clicável "127.0.0.1" o qual dará acesso à página principal do projeto. Caso o usuário não esteja autenticado, este será direcionado para a página de login. Para criar um usuário que tenha acesso ao sistema, volte ao terminal e utilize o comando:
```
python3 manage.py createsuperuser
```
</details>

## Informações Gerais
O software aqui em apresentação foi desenvolvido como Trabalho de Conclusão de Curso (TCC) de alunos do curso de Informática do CEFET-MG como uma das suas atividades de encerramento de curso na instituição no ano de 2021. O grupo é composto pelos estudantes: Isaac Portela, Izabela Andrade, Marcela Silvério, Mateus Leal, Mayara Mendes e Tássyla Lima; sobre orientação dos Professores Daniel H. Dalip e André R. Cruz.

## Tecnologias Utilizadas
<div>
  <img height="70" width="80" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" />
  <img height="70" width="80" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jupyter/jupyter-original.svg"  />
  <img height="70" width="80" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg"  />
  <img height="70" width="80" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg"  />
  <img height="70" width="80" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg"   />
  <img height="90" width="100" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/django/django-original.svg" />
</div>

## Documentação do projeto
Abaixo estão disponíveis documentos utilizados como base na elaboração do sistema, sua organização e funcionalidades.
* [[Diagrama de Classes|diagrama_classes]]  
* [[Diagrama de Sequência|diagrama_sequencia]]  
* [[Diagrama de Implantação|diagrama_implantacao]]