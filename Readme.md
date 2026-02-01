<p align="center">
  <img src="https://blog.rosnertech.com.br/wp-content/uploads/2023/08/RosnerTech.png" alt="RosnerTech Logo" width="180"/>
</p>

<h1 align="center">aragorn-zabbix-server</h1>

<p align="center">
  <img src="https://img.shields.io/badge/repo-aragorn--zabbix--server-blueviolet"/>
  <img src="https://img.shields.io/badge/Zabbix-7.4-red?logo=zabbix&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-✔-2496ED?logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/TLS-Zabbix%20PSK-success"/>
  <img src="https://img.shields.io/badge/Linux-VPS-FCC624?logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/License-MIT-green"/>
</p>

<p align="center">
Zabbix Server 7.4 em Docker, rodando em VPS pública, integrado a proxies distribuídos com TLS nativo (PSK).
</p>

---

## 📌 Visão Geral

Este repositório documenta a implementação de um **Zabbix Server distribuído**, com foco em:

- Observabilidade centralizada
- Integração com proxies remotos
- Comunicação segura via **TLS nativo do Zabbix**
- Infraestrutura reproduzível com Docker

---

## 🧰 Stack & Ferramentas

- 🐧 Linux (VPS)
- 🐳 Docker
- 🧩 Docker Compose
- 📊 Zabbix Server 7.4
- 🛢️ MySQL 8.0
- 🔐 TLS nativo (PSK)
- 📦 Portainer

---

## 📂 Estrutura do Projeto

```bash
.
├── docker-compose.yml
├── .env                # NÃO versionado
├── mysql/
│   └── data/
└── README.md
```

---

## 🚀 Subir o Zabbix Server

```bash
docker compose up -d
```

---

## 🔍 Validação

- Interface Web acessível
- Proxy aparece **ONLINE**
- Dados sendo processados corretamente

---

## 🔐 Segurança

- TLS nativo Zabbix (PSK)
- Porta 10051 restrita por IP
- Variáveis sensíveis fora do Git

---

## 👨‍💻 Autor

**RosnerTech**  
📧 rosnertech@rosnertech.com.br  
🌐 https://blog.rosnertech.com.br

---

## 📜 Licença

MIT License
