# Guia de Deploy em Produção - Sistema SaaS Igreja

## Pré-requisitos

### Servidor

- **OS**: Ubuntu 20.04 LTS ou superior
- **RAM**: Mínimo 4GB (recomendado 8GB+)
- **CPU**: 2 cores (recomendado 4+ cores)
- **Armazenamento**: 50GB SSD (recomendado 100GB+)
- **Rede**: IP fixo e domínio configurado

### Software Necessário

```bash
# Atualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar dependências
sudo apt install -y python3 python3-pip python3-venv nginx postgresql postgresql-contrib redis-server supervisor git curl
```

## Configuração do Ambiente

### 1. Usuário do Sistema

```bash
# Criar usuário para a aplicação
sudo adduser igreja
sudo usermod -aG sudo igreja
su - igreja
```

### 2. Diretório da Aplicação

```bash
# Criar estrutura de diretórios
mkdir -p /home/igreja/{app,logs,backups,static,media}
cd /home/igreja/app
```

### 3. Clone do Repositório

```bash
# Clonar código
git clone https://github.com/seu-usuario/church-saas.git .
git checkout production  # ou branch de produção
```

### 4. Ambiente Virtual Python

```bash
# Criar e ativar ambiente virtual
python3 -m venv venv
source venv/bin/activate

# Instalar dependências
pip install -r requirements.txt
pip install gunicorn psycopg2-binary
```

## Configuração do Banco de Dados

### 1. PostgreSQL Principal

```bash
# Conectar ao PostgreSQL
sudo -u postgres psql

-- Criar banco e usuário
CREATE DATABASE igreja_saas;
CREATE USER igreja_user WITH PASSWORD 'senha_super_segura';
GRANT ALL PRIVILEGES ON DATABASE igreja_saas TO igreja_user;
ALTER USER igreja_user CREATEDB;  -- Para criar bancos de tenants
\q
```

### 2. Configuração de Conexão

```bash
# Editar configuração do PostgreSQL
sudo nano /etc/postgresql/12/main/postgresql.conf

# Adicionar/modificar:
listen_addresses = 'localhost'
max_connections = 200

# Configurar autenticação
sudo nano /etc/postgresql/12/main/pg_hba.conf

# Adicionar linha:
local   all             igreja_user                             md5

# Reiniciar PostgreSQL
sudo systemctl restart postgresql
```

## Configuração do Redis

```bash
# Configurar Redis
sudo nano /etc/redis/redis.conf

# Modificar:
bind 127.0.0.1
maxmemory 256mb
maxmemory-policy allkeys-lru

# Reiniciar Redis
sudo systemctl restart redis-server
sudo systemctl enable redis-server
```

## Configuração da Aplicação Django

### 1. Variáveis de Ambiente

```bash
# Criar arquivo de ambiente
nano /home/igreja/app/.env
```

```bash
# .env
DEBUG=False
SECRET_KEY=sua_chave_secreta_super_longa_e_segura_aqui
ALLOWED_HOSTS=seudominio.com,*.seudominio.com

# Banco de dados
DATABASE_URL=postgresql://igreja_user:senha_super_segura@localhost:5432/igreja_saas

# Redis
REDIS_URL=redis://localhost:6379/0

# Email
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=noreply@seudominio.com
EMAIL_HOST_PASSWORD=senha_do_email

# Gateways de Pagamento (Produção)
MERCADO_PAGO_ACCESS_TOKEN=APP_USR_production_token
MERCADO_PAGO_PUBLIC_KEY=APP_USR_production_public_key

STRIPE_SECRET_KEY=sk_live_production_key
STRIPE_PUBLISHABLE_KEY=pk_live_production_key

PAGSEGURO_EMAIL=seu@email.com
PAGSEGURO_TOKEN=production_token

# PIX
PIX_CHAVE_PRINCIPAL=12345678000199
PIX_NOME_RECEBEDOR=Sua Igreja LTDA

# Arquivos estáticos
STATIC_ROOT=/home/igreja/static
MEDIA_ROOT=/home/igreja/media

# Logs
LOG_LEVEL=INFO
LOG_FILE=/home/igreja/logs/django.log
```

### 2. Configurações Django

```python
# settings.py (adicionar configurações de produção)

import os
from pathlib import Path

# Carregar variáveis de ambiente
from dotenv import load_dotenv
load_dotenv()

# Segurança
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True
SECURE_REFERRER_POLICY = 'strict-origin-when-cross-origin'

SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_AGE = 3600  # 1 hora

CSRF_COOKIE_SECURE = True
CSRF_COOKIE_HTTPONLY = True

# Cache com Redis
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': os.getenv('REDIS_URL', 'redis://localhost:6379/0'),
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
        }
    }
}

# Logs
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {
            'format': '{levelname} {asctime} {module} {process:d} {thread:d} {message}',
            'style': '{',
        },
    },
    'handlers': {
        'file': {
            'level': 'INFO',
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': os.getenv('LOG_FILE', '/home/igreja/logs/django.log'),
            'maxBytes': 1024*1024*10,  # 10MB
            'backupCount': 5,
            'formatter': 'verbose',
        },
        'console': {
            'level': 'INFO',
            'class': 'logging.StreamHandler',
            'formatter': 'verbose',
        },
    },
    'root': {
        'handlers': ['file', 'console'],
        'level': 'INFO',
    },
    'loggers': {
        'django': {
            'handlers': ['file'],
            'level': 'INFO',
            'propagate': False,
        },
        'tenants': {
            'handlers': ['file'],
            'level': 'INFO',
            'propagate': False,
        },
    },
}
```

### 3. Preparar Aplicação

```bash
# Ativar ambiente virtual
source /home/igreja/app/venv/bin/activate

# Coletar arquivos estáticos
python manage.py collectstatic --noinput

# Executar migrações
python manage.py migrate

# Criar superusuário
python manage.py createsuperuser
```

## Configuração do Gunicorn

### 1. Arquivo de Configuração

```bash
# Criar configuração do Gunicorn
nano /home/igreja/app/gunicorn.conf.py
```

```python
# gunicorn.conf.py
import multiprocessing

bind = "127.0.0.1:8000"
workers = multiprocessing.cpu_count() * 2 + 1
worker_class = "sync"
worker_connections = 1000
max_requests = 1000
max_requests_jitter = 100
timeout = 30
keepalive = 2
preload_app = True
user = "igreja"
group = "igreja"
tmp_upload_dir = None
errorlog = "/home/igreja/logs/gunicorn_error.log"
accesslog = "/home/igreja/logs/gunicorn_access.log"
loglevel = "info"
```

### 2. Script de Inicialização

```bash
# Criar script de start
nano /home/igreja/app/start_gunicorn.sh
```

```bash
#!/bin/bash
cd /home/igreja/app
source venv/bin/activate
exec gunicorn core.wsgi:application -c gunicorn.conf.py
```

```bash
# Tornar executável
chmod +x /home/igreja/app/start_gunicorn.sh
```

## Configuração do Supervisor

```bash
# Criar configuração do Supervisor
sudo nano /etc/supervisor/conf.d/igreja_saas.conf
```

```ini
[program:igreja_saas]
command=/home/igreja/app/start_gunicorn.sh
directory=/home/igreja/app
user=igreja
autostart=true
autorestart=true
redirect_stderr=true
stdout_logfile=/home/igreja/logs/supervisor.log
stdout_logfile_maxbytes=10MB
stdout_logfile_backups=5
environment=PATH="/home/igreja/app/venv/bin"
```

```bash
# Recarregar Supervisor
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start igreja_saas
```

## Configuração do Nginx

### 1. Configuração Principal

```bash
# Criar configuração do Nginx
sudo nano /etc/nginx/sites-available/igreja_saas
```

```nginx
# Configuração principal
server {
    listen 80;
    server_name seudominio.com *.seudominio.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name seudominio.com *.seudominio.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/seudominio.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/seudominio.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Logs
    access_log /var/log/nginx/igreja_saas_access.log;
    error_log /var/log/nginx/igreja_saas_error.log;

    # Client settings
    client_max_body_size 50M;
    client_body_timeout 60s;
    client_header_timeout 60s;

    # Gzip
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml+rss application/json;

    # Static files
    location /static/ {
        alias /home/igreja/static/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location /media/ {
        alias /home/igreja/media/;
        expires 1y;
        add_header Cache-Control "public";
    }

    # Django application
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    # Health check
    location /health/ {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
}
```

### 2. Ativar Site

```bash
# Ativar configuração
sudo ln -s /etc/nginx/sites-available/igreja_saas /etc/nginx/sites-enabled/

# Remover site padrão
sudo rm /etc/nginx/sites-enabled/default

# Testar configuração
sudo nginx -t

# Reiniciar Nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
```

## Configuração SSL (Let's Encrypt)

```bash
# Instalar Certbot
sudo apt install certbot python3-certbot-nginx

# Obter certificado
sudo certbot --nginx -d seudominio.com -d *.seudominio.com

# Configurar renovação automática
sudo crontab -e

# Adicionar linha:
0 12 * * * /usr/bin/certbot renew --quiet
```

## Configuração de Backup

### 1. Script de Backup

```bash
# Criar script de backup
nano /home/igreja/backups/backup.sh
```

```bash
#!/bin/bash

BACKUP_DIR="/home/igreja/backups"
DATE=$(date +%Y%m%d_%H%M%S)
DB_NAME="igreja_saas"
DB_USER="igreja_user"

# Backup do banco principal
pg_dump -U $DB_USER -h localhost $DB_NAME > $BACKUP_DIR/db_principal_$DATE.sql

# Backup dos bancos de tenants
python /home/igreja/app/manage.py shell << EOF
from tenants.models import Tenant
import subprocess
import os

for tenant in Tenant.objects.filter(ativo=True):
    db_name = f"tenant_{tenant.dominio.replace('.', '_')}"
    backup_file = f"$BACKUP_DIR/tenant_{tenant.dominio}_{DATE}.sql"
    subprocess.run(['pg_dump', '-U', '$DB_USER', '-h', 'localhost', db_name], 
                   stdout=open(backup_file, 'w'))
EOF

# Backup de arquivos de mídia
tar -czf $BACKUP_DIR/media_$DATE.tar.gz /home/igreja/media/

# Limpar backups antigos (manter 30 dias)
find $BACKUP_DIR -name "*.sql" -mtime +30 -delete
find $BACKUP_DIR -name "*.tar.gz" -mtime +30 -delete

echo "Backup concluído: $DATE"
```

```bash
# Tornar executável
chmod +x /home/igreja/backups/backup.sh

# Configurar cron para backup diário
crontab -e

# Adicionar:
0 2 * * * /home/igreja/backups/backup.sh >> /home/igreja/logs/backup.log 2>&1
```

## Monitoramento

### 1. Script de Health Check

```bash
# Criar script de monitoramento
nano /home/igreja/app/health_check.py
```

```python
#!/usr/bin/env python3
import requests
import sys
import subprocess

def check_application():
    try:
        response = requests.get('https://seudominio.com/health/', timeout=10)
        return response.status_code == 200
    except:
        return False

def check_database():
    try:
        result = subprocess.run(['pg_isready', '-h', 'localhost', '-U', 'igreja_user'], 
                              capture_output=True)
        return result.returncode == 0
    except:
        return False

def check_redis():
    try:
        result = subprocess.run(['redis-cli', 'ping'], capture_output=True, text=True)
        return 'PONG' in result.stdout
    except:
        return False

if __name__ == '__main__':
    checks = {
        'application': check_application(),
        'database': check_database(),
        'redis': check_redis()
    }
    
    all_ok = all(checks.values())
    
    if not all_ok:
        print(f"Health check failed: {checks}")
        sys.exit(1)
    else:
        print("All systems operational")
        sys.exit(0)
```

### 2. Configurar Monitoramento

```bash
# Tornar executável
chmod +x /home/igreja/app/health_check.py

# Configurar cron para verificação a cada 5 minutos
crontab -e

# Adicionar:
*/5 * * * * /home/igreja/app/health_check.py >> /home/igreja/logs/health.log 2>&1
```

## Comandos de Manutenção

### 1. Comandos Úteis

```bash
# Status dos serviços
sudo supervisorctl status
sudo systemctl status nginx
sudo systemctl status postgresql
sudo systemctl status redis-server

# Logs em tempo real
tail -f /home/igreja/logs/django.log
tail -f /home/igreja/logs/gunicorn_error.log
tail -f /var/log/nginx/igreja_saas_error.log

# Reiniciar aplicação
sudo supervisorctl restart igreja_saas

# Atualizar código
cd /home/igreja/app
git pull origin production
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py collectstatic --noinput
sudo supervisorctl restart igreja_saas
```

### 2. Comandos de Gestão

```bash
# Gerar faturas mensais
python manage.py gerar_faturas

# Verificar faturas vencidas
python manage.py verificar_faturas_vencidas --suspender-tenants

# Relatório financeiro
python manage.py relatorio_financeiro --mes 12 --ano 2024
```

## Troubleshooting

### Problemas Comuns

1. **Erro 502 Bad Gateway**
   ```bash
   # Verificar se Gunicorn está rodando
   sudo supervisorctl status igreja_saas
   
   # Verificar logs
   tail -f /home/igreja/logs/gunicorn_error.log
   ```

2. **Erro de Banco de Dados**
   ```bash
   # Verificar conexão
   pg_isready -h localhost -U igreja_user
   
   # Verificar logs do PostgreSQL
   sudo tail -f /var/log/postgresql/postgresql-12-main.log
   ```

3. **Problemas de SSL**
   ```bash
   # Verificar certificado
   sudo certbot certificates
   
   # Renovar manualmente
   sudo certbot renew --dry-run
   ```

## Checklist de Deploy

- [ ] Servidor configurado com dependências
- [ ] Banco de dados PostgreSQL configurado
- [ ] Redis configurado
- [ ] Código clonado e dependências instaladas
- [ ] Variáveis de ambiente configuradas
- [ ] Migrações executadas
- [ ] Arquivos estáticos coletados
- [ ] Gunicorn configurado
- [ ] Supervisor configurado
- [ ] Nginx configurado
- [ ] SSL configurado
- [ ] Backup configurado
- [ ] Monitoramento configurado
- [ ] Testes de funcionalidade realizados

## Contatos de Suporte

- **Emergência**: +55 11 99999-9999
- **Email**: suporte@seudominio.com
- **Documentação**: https://docs.seudominio.com

---

**Versão**: 1.0  
**Data**: Janeiro 2025  
**Autor**: Equipe DevOps