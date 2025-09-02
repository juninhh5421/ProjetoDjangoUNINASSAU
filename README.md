Projeto Django + Bootstrap

Este é um projeto web desenvolvido em Django (versão 5.2.5) integrado com Bootstrap para estilização responsiva. O sistema oferece funcionalidades básicas de autenticação, incluindo cadastro, login, logout, alteração e recuperação de senha, além de páginas de perfil e tratamento personalizado de erros (404, 403 e 500).

Funcionalidades principais:

Sistema completo de autenticação de usuários usando os formulários nativos do Django
Views protegidas com login obrigatório para perfil e alteração de senha
Páginas personalizadas para erros HTTP comuns
Integração com Bootstrap para uma interface limpa e responsiva
Estrutura modular e organizada, seguindo boas práticas do Django

Tecnologias usadas:

Django 5.2.5
Bootstrap 5 (via CDN ou arquivos estáticos)
Python 3.13 (ou versão compatível)

Como rodar o projeto:

Clone o repositório
Crie um ambiente virtual Python
Instale as dependências com pip install -r requirements.txt
Rode as migrações: python manage.py migrate

Inicie o servidor local: python manage.py runserver
Acesse http://127.0.0.1:8000/ no navegador
