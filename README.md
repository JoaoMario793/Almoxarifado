Sistema de Almoxarifado — IFPI Campus Pedro II

Sistema web desenvolvido em Django para o controle de estoque e gerenciamento de materiais do almoxarifado, permitindo o cadastro de iREADME — Sistema de Almoxarifadotens, setores de lotação, solicitantes, registro de entradas e análise de pedidos.

Aplicação online: https://almoxarifado-6na4.onrender.com

Funcionalidades

Autenticação de usuários: acesso seguro por login e painel administrativo (/admin/).

Catálogo de materiais: listagem com código, nome, categoria, unidade de medida, saldo atual e status de disponibilidade.

Busca rápida: filtro por nome ou código do material (ex.: PAP-A4, MAT-01).

Cadastro e edição de materiais: gerenciamento de itens do estoque.

Registro de entradas: controle de abastecimento e atualização do saldo.

Gestão de setores e solicitantes: organização de usuários e pedidos por setor de lotação do campus (ex.: COINFO, COADM, DIREN, DAP, CAP, BIBLI, CTI, DG).

Análise de pedidos e movimentações: acompanhamento das requisições e histórico do almoxarifado.

Tecnologias Utilizadas

Python 3

Django

Gunicorn (servidor WSGI para produção)

SQLite (banco de dados local de desenvolvimento)

HTML / CSS (Django Templates)

Git / GitHub e Render (versionamento e deploy em nuvem)

Estrutura do Projeto

Almoxarifado/
├── config/            # Configurações do projeto Django (settings.py, urls.py, wsgi.py)
├── estoque/           # App principal (materiais, setores, perfis, pedidos, movimentações)
├── manage.py          # Utilitário de linha de comando do Django
├── requirements.txt   # Dependências do projeto
└── .python-version    # Versão do Python utilizada no deploy

Como Executar Localmente

Clone o repositório:

git clone https://github.com/JoaoMario793/Almoxarifado.git
cd Almoxarifado

Crie e ative um ambiente virtual:

python -m venv venv
# Linux/macOS:
source venv/bin/activate
# Windows:
venv\Scripts\activate

Instale as dependências:

pip install -r requirements.txt

Aplique as migrações do banco de dados:

python manage.py migrate

Crie um superusuário (administrador):

python manage.py createsuperuser

Inicie o servidor de desenvolvimento:

python manage.py runserver

Acesse no navegador:

Sistema: http://127.0.0.1:8000/

Painel administrativo: http://127.0.0.1:8000/admin/

Deploy no Render

No ambiente de produção (Render), o serviço utiliza as seguintes variáveis de ambiente em Environment:

Variável

Descrição

SECRET_KEY

Chave secreta do Django

DJANGO_SUPERUSER_USERNAME

Usuário administrador criado automaticamente

DJANGO_SUPERUSER_EMAIL

E-mail do administrador

DJANGO_SUPERUSER_PASSWORD

Senha do administrador

Start Command:

python manage.py migrate && python manage.py createsuperuser --noinput || true && gunicorn config.wsgi:application --bind 0.0.0.0:$PORT

Nota sobre persistência de dados: no plano gratuito do Render, o disco é efêmero. Quando o serviço reinicia ou hiberna, alterações feitas no db.sqlite3 local podem ser perdidas. Para persistência definitiva em produção, recomenda-se conectar um banco PostgreSQL externo (como Supabase, Neon ou Render Postgres).

