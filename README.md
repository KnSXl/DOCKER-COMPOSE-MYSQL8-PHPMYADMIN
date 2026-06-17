# DOCKER-COMPOSE.YML + MYSQL 8 + PHPMYADMIN

Ambiente Docker contendo MySQL 8 e phpMyAdmin para gerenciamento e administração de bancos de dados.

## REQUISITOS

* Docker
* Docker Compose

## PASSO A PASSO

### CLONAR O REPOSITÓRIO

```bash
git clone https://github.com/KnSXl/DOCKER-COMPOSE-MYSQL8-PHPMYADMIN.git
```

### ACESSAR O DIRETÓRIO DO PROJETO

```bash
cd DOCKER-COMPOSE-MYSQL8-PHPMYADMIN
```

### INICIAR OS CONTAINERS

```bash
docker-compose up
```

Ou execute em segundo plano para continuar utilizando o terminal:

```bash
docker-compose up -d
```

### PARAR OS CONTAINERS

```bash
docker-compose down
```

## SERVIÇOS

| Serviço    | Porta |
| ---------- | ----- |
| MySQL      | 3306  |
| phpMyAdmin | 8000  |

## ACESSO

### phpMyAdmin

* URL: http://localhost:8000
