# EcoDenúncia

[![Testes](https://github.com/naurofilho/eco-denuncia-fullstack/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/naurofilho/eco-denuncia-fullstack/actions/workflows/tests.yml)

Sistema web para registrar e acompanhar denúncias ambientais. Trabalho de conclusão (TCC) da minha
pós-graduação em desenvolvimento full stack na PUCRS.

**[Testar a demonstração](https://naurofilho.github.io/eco-denuncia-fullstack/)**: roda só no navegador, com
dados de exemplo. As contas de teste aparecem na tela de login.

![Página inicial do EcoDenúncia](docs/imagens/inicio.png)

## Telas

**Painel da fiscalização**, com mapa, busca e filtros:

![Painel da fiscalização com as denúncias no mapa](docs/imagens/painel.png)

**No celular**, registro e acompanhamento da denúncia:

| Nova denúncia | Andamento |
|---|---|
| <img src="docs/imagens/denunciar.png" alt="Primeira etapa da denúncia: escolha do tipo" width="300"> | <img src="docs/imagens/andamento.png" alt="Detalhes de uma denúncia de queimada recebida" width="300"> |

## Descrição

O cidadão marca o local no mapa, descreve o que viu, envia fotos e recebe um número de
protocolo. A partir daí, acompanha cada etapa da denúncia (recebida, em análise, resolvida),
com as mensagens da equipe de fiscalização. A equipe tem um painel com mapa, busca e filtros
para analisar as denúncias e atualizar o status.

## Arquitetura

| Camada | Tecnologia | Pasta |
|---|---|---|
| Frontend | React 18 + Vite, React Router, Leaflet (OpenStreetMap) | [`frontend/`](frontend/) |
| Backend | Django 5.2 + Django REST Framework, JWT (SimpleJWT) | [`backend/`](backend/) |
| Banco de dados | PostgreSQL (SQLite em desenvolvimento) | |

## Funcionalidades

- Cadastro e login com e-mail.
- Denúncia em 4 etapas: tipo, local no mapa (GPS do celular, toque no mapa ou coordenadas
  digitadas), descrição com até 5 fotos e revisão.
- Opção de não compartilhar o nome com o órgão responsável.
- Protocolo único e linha do tempo do andamento.
- Painel da fiscalização com mapa, busca, filtros e mudança de status com mensagem ao cidadão.
- Admin do Django para gestão interna.

## Segurança

- Autenticação JWT, com renovação automática do token.
- Cada cidadão só vê as próprias denúncias, e só a equipe muda o status.
- Ninguém edita nem apaga denúncias pela API.
- Validação dos dados no frontend e no backend.
- Fotos regravadas no servidor, sem os metadados do arquivo original. No site publicado, elas
  ficam num bucket privado e só abrem por links que valem 1 hora.
- Limite de tentativas no login, no cadastro e no envio de denúncias.

## Como rodar

São dois terminais.

**1. Backend** (Python 3.10+):

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env          # Linux/macOS: cp .env.example .env
python manage.py migrate
python manage.py popular_demo   # contas e denúncias de teste
python manage.py runserver
```

**2. Frontend** (Node.js 18+). Crie o arquivo `frontend/.env` com esta linha:

```
VITE_API_URL=http://localhost:8000/api
```

Depois:

```bash
cd frontend
npm install
npm run dev
```

Abra http://localhost:5173. Contas de teste: `maria@eco.br` / `maria123` (cidadã) e
`admin@eco.br` / `admin123` (fiscalização).

Para ver só o visual, sem o backend, rode o frontend sem o arquivo `.env`: ele entra em modo de
demonstração, com os dados guardados no navegador.

## Testes

```bash
cd backend
python manage.py test
```

O GitHub Actions roda esses testes e compila o frontend a cada pull request e a cada mudança no `main`.

## Publicar

Para colocar uma demonstração no ar de graça, com o site e a API no Render, o banco no Neon e as
fotos no Cloudflare R2, siga o [`DEPLOY.md`](DEPLOY.md).

Mais detalhes em [`backend/README.md`](backend/README.md) (endpoints, regras de acesso, publicação)
e em [`frontend/README.md`](frontend/README.md) (telas e estrutura).

## Licença

Distribuído sob a licença [MIT](LICENSE).
