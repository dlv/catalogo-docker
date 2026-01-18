# 🐳 Catalogo Docker

Repositório central de configurações Docker Compose para gerenciamento de servidores de estudos.

## 🚀 Como utilizar

Antes de subir qualquer serviço, certifique-se de que a rede principal existe:

```bash
docker network create proxy_network
```

Para subir um serviço:

1. Navegue até a pasta desejada (ex: cd `apps/wordpress`).

2. Configure as variáveis de ambiente baseadas no `.env.example`.

3. Execute: `docker compose up -d`.

---

## Visualização da Estrutura de Pastas 📂

```text
catalogo-docker/
├── apps/                  # Aplicações finais (Ex: WordPress, Nextcloud)
│   └── wordpress/
│       ├── docker-compose.yml
│       └── .env.example
├── databases/             # Bancos de dados (Ex: Postgres, MariaDB)
│   └── postgres/
│       ├── docker-compose.yml
│       └── .env.example
├── infrastructure/        # Serviços base (Ex: Nginx Proxy, Portainer)
│   └── nginx-proxy/
│       └── docker-compose.yml
├── scripts/               # Automações (Ex: backup.sh)
├── .gitignore             # Arquivos ignorados pelo Git
└── README.md              # Guia principal
```