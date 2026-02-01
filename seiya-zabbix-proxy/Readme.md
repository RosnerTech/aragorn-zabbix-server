<p align="center">
  <img src="https://blog.rosnertech.com.br/wp-content/uploads/2023/08/RosnerTech.png" alt="RosnerTech Logo" width="180"/>
</p>

<h1 align="center">seiya-zabbix-proxy</h1>

<p align="center">
  <img src="https://img.shields.io/badge/repo-seiya--zabbix--proxy-blueviolet"/>
  <img src="https://img.shields.io/badge/Zabbix-7.4-red?logo=zabbix&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-✔-2496ED?logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLite-Proxy-003B57?logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/TLS-Zabbix%20PSK-success"/>
  <img src="https://img.shields.io/badge/Linux-Homelab-FCC624?logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/License-MIT-green"/>
</p>

<p align="center">
Zabbix Proxy ativo 7.4 para homelab, utilizando SQLite e comunicação criptografada com o Zabbix Server.
</p>

---

## 📌 Visão Geral

Este repositório descreve o **Zabbix Proxy** responsável por coletar métricas do homelab e enviá-las de forma segura para o Zabbix Server central.

---

## 🧰 Stack & Ferramentas

- 🐧 Linux (Homelab)
- 🐳 Docker
- 🧩 Docker Compose
- 🛰️ Zabbix Proxy 7.4
- 🗄️ SQLite
- 🔐 TLS nativo (PSK)

---

## 📂 Estrutura do Projeto

```bash
.
├── docker-compose.yml
├── db_data/
│   └── seiya-zabbix-proxy.sqlite
├── psk/
│   └── seiya-proxy.psk
└── README.md
```

---

## 🚀 Subir o Proxy

```bash
docker compose up -d
```

---

## 🔍 Validação

- Proxy aparece **ONLINE** no Zabbix Server
- Comunicação TLS ativa
- Dados fluindo corretamente

---

## 🔐 Segurança

- TLS nativo Zabbix (PSK)
- Porta 10051 exposta apenas para o Server
- PSK fora do versionamento

---

## 👨‍💻 Autor

**RosnerTech**  
📧 rosnertech@rosnertech.com.br  
🌐 https://blog.rosnertech.com.br

---

## 📜 Licença

MIT License
