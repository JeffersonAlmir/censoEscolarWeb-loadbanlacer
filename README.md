# Load Balancer com Nginx para Aplicação ReactJS



## Descrição do Projeto
Este projeto implementa um Load Balancer utilizando Nginx com 5 nós e algoritmo Round Robin para distribuir requisições para uma aplicação front-end desenvolvida em ReactJS. A configuração do ambiente é realizada através de comandos Docker.

## Funcionalidades
- **5 nós** de aplicação ReactJS
- **Algoritmo Round Robin** para distribuição de carga
- **Configuração via Docker** para ambiente isolado
- **Balanceamento transparente** de requisições HTTP

---
## Baixar repositorio e fazer a build

```bash
git clone <url-do-repositorio-react>
cd <diretorio-do-repositorio-react>
npm install
npm run build
```
- Copie o diretório dist para o diretorio do projeto
- Crie os arquivos nginx.conf e default.com 

---
## Configuração do Nginx



### 1. Arquivo nginx.conf 
```bash

user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log notice;
pid        /run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$http_x_real_ip - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;
}
```
### 2. Arquivo default.com

```bash
upstream nodes{
	server 172.17.0.2;
	server 172.17.0.3;
	server 172.17.0.4;
	server 172.17.0.5;
	server 172.17.0.6; 
}

server {
    listen       80;
    listen  [::]:80;
	server_name localhost;

	access_log /var/log/nginx/access.log;
	
	location /{
		proxy_pass http://nodes;		
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header Host $host;
		proxy_set_header X-Forwarded-Proto $scheme;
	}
}
```
---

## Subindo os Containers

### 1. Criando os 5 nós
```bash
docker run -itd --name node1 -v /home/jefferson/censoEscolarWeb-loadbanlacer/dist:/usr/share/nginx/html nginx:1.29.3-alpine
docker run -itd --name node2 -v /home/jefferson/censoEscolarWeb-loadbanlacer/dist:/usr/share/nginx/html nginx:1.29.3-alpine
docker run -itd --name node3 -v /home/jefferson/censoEscolarWeb-loadbanlacer/dist:/usr/share/nginx/html nginx:1.29.3-alpine
docker run -itd --name node4 -v /home/jefferson/censoEscolarWeb-loadbanlacer/dist:/usr/share/nginx/html nginx:1.29.3-alpine
docker run -itd --name node5 -v /home/jefferson/censoEscolarWeb-loadbanlacer/dist:/usr/share/nginx/html nginx:1.29.3-alpine
```

### 2. Criando loadbalancer
```bash
docker run -d -p 8000:80 --name loadbalancer \
  -v /home/jefferson/censoEscolarWeb-loadbanlacer/nginx.conf:/etc/nginx/nginx.conf \
  -v /home/jefferson/censoEscolarWeb-loadbanlacer/default.conf:/etc/nginx/conf.d/default.conf \
  nginx:1.29.3-alpine
```
---
## Testando o balaceamento

Acesse para esse exemplo:
```bash
http://localhost:8000
```
Para verificar logs:
```bash
docker logs -f loadbalancer
```

Vamos ver as requisições sendo distribuídas entre os 5 nós.

```bash
docker logs node2 | tail -5
```
Vamos as requisição  para o nó específico.

### Visualizando os IPs reais da requisição

Log do Load Balancer:
```bash
172.17.0.1 - - [18/Nov/2025:13:24:27 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.0.0 Safari/537.36 Edg/142.0.0.0"
```

Log do Nó:
```bash
172.17.0.7 - - [18/Nov/2025:13:24:27 +0000] "GET / HTTP/1.0" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.0.0 Safari/537.36 Edg/142.0.0.0" "172.17.0.1"
```

