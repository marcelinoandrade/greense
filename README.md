<div align="center">

<a id="topo"></a>
<p align="center">
  <img src="greense.svg" alt="greenSe logo" width="520">
</p>

### Sistema IoT para Monitoramento e Automação de Estufas e Cultivos Hidropônicos

[![GitHub Pages](https://img.shields.io/badge/GitHub-Pages-181717?style=for-the-badge&logo=github&logoColor=white)](https://marcelinoandrade.github.io/greense/)
[![Website](https://img.shields.io/badge/🌐-Website-green?style=for-the-badge)](https://www.greense.com.br)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![ESP32](https://img.shields.io/badge/ESP32-Ready-orange?style=for-the-badge&logo=espressif)](https://www.espressif.com/)
[![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)](https://www.python.org/)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-4-red?style=for-the-badge&logo=raspberry-pi)](https://www.raspberrypi.org/)

</div>

---

## 📖 Sobre o Projeto


O **greenSe** é uma solução em desenvolvimento de **agricultura de precisão** para cultivos protegidos, integrando hardware aberto, sensores IoT, termografia e inteligência artificial. Desenvolvido para estufas e sistemas hidropônicos, visa otimizar o uso de água, nutrientes e energia por meio de monitoramento contínuo e análises técnicas automatizadas.

### ✨ Destaques

<div align="center">

| 🌡️ Monitoramento | 🤖 Inteligência Artificial | 📊 Análise Térmica | 🔒 Segurança |
|:---:|:---:|:---:|:---:|
| Telemetria periódica | IA Eng. GePeTo (GPT-4o) | Sensor MLX90640 | MQTT/TLS/WSS |
| Múltiplos sensores | Relatórios automáticos | Matrizes 24×32 px | Comunicação criptografada |

</div>

---

## 🌟 Funcionalidades

### ✅ Funcionalidades Implementadas no Repositório
- ⚡ **Telemetria ambiental e de solo (`N01` e `N02`):** leitura contínua de temperatura e umidade do ar (DHT11/DHT22), temperatura do solo/reservatório (DS18B20), luminosidade (HW-072), umidade do solo (HD-38) e sensores de nível por boia (`N02`), publicados via MQTT sobre WSS/TLS.
- 🧩 **Hardware aberto de bancada e campo:** placa de circuito impresso projetada em KiCad (`client/N01_Estufa_Germinar/PlacaMiniEstufa/`) e suporte mecânico para impressão 3D (`base3D.stl`) compartilhados pelos nós `N01` e `N02`.
- 📷 **Monitoramento visual (`N03`):** captura óptica periódica com ESP32-CAM (OV2640), envio via HTTPS POST e backup em cartão SD.
- 🌡️ **Aquisição termográfica e visual (`N04`):** leitura de matrizes térmicas 24×32 px pelo sensor termográfico **MLX90640** e captura visual (OV2640) em ESP32-S3 WROOM (N16R8), com registro incremental em CSV e scripts de visualização em Python.
- 💾 **Backend de telemetria (`server/N01_RASP4_LAB`):** ingestão MQTT e API REST (Flask) em Raspberry Pi 4, inserção manual autenticada de pH e EC (`POST /insere`), armazenamento temporal em InfluxDB, dashboards HTML e geração de relatórios agronômicos via IA (Eng. GePeTo, utilizando GPT-4o na implementação atual).

### 🧭 Funcionalidades em Desenvolvimento / Roadmap
- 🧪 **Sensores embarcados adicionais:** integração em hardware de medições contínuas de CO₂, pH e condutividade elétrica (EC) nos nós IoT (campos já reservados no payload MQTT).
- ⚙️ **Automação de atuadores:** controle automatizado em malha fechada de irrigação, iluminação e ventilação (atualmente `client/greense/src/atuadores.c` implementa sinalização de status via LED RGB WS2812).
- 🔮 **Visão computacional e modelos preditivos:** detecção automatizada de pragas e doenças por visão computacional e modelos preditivos para apoio à decisão.

### 🤖 Inteligência Artificial

<div align="center">
  <img src="gepeto.png" alt="Eng. Gepeto" width="120">
</div>

A **IA Eng. GePeTo** (implementada em `server/N01_RASP4_LAB/server01IA.py` utilizando o modelo GPT-4o na versão atual) atua como consultor agrícola virtual:

- 📝 **Relatórios automáticos** com interpretação técnica dos dados coletados no InfluxDB
- 🧠 **Análises inteligentes** em linguagem prática e acessível
- 💡 **Recomendações personalizadas** para acompanhamento de clima, reservatório e solução nutritiva
- 🔮 **Modelos preditivos** para previsão de necessidades (em desenvolvimento)

---

## 🏗️ Arquitetura do Sistema

### 🔌 Cliente (Hardware IoT)

Soluções modulares baseadas em microcontroladores **ESP32** e sensores dedicados para diferentes etapas do cultivo:

<div align="center">

| Solução | 📋 Descrição | 🔧 Hardware e Firmware |
|:--------|:-------------|:-----------------------|
| **N01** | Germinação — Clima, solo e luz | ESP-IDF (C) · Microcontrolador ESP32-C6 Zero na Placa Mini Estufa (KiCad + base 3D) · Sensores DHT11, DS18B20, HW-072, HD-38 |
| **N02** | Maturação — Clima interno e externo, solo, luz e boias | ESP-IDF (C) · Microcontrolador ESP32-S3 Zero na Placa Mini Estufa (KiCad + base 3D) · Sensores DHT11, DHT22, DS18B20, HW-072, HD-38 e boias |
| **N03** | Câmera Visual — Captura óptica | ESP-IDF (C) · ESP32-CAM · Sensor de imagem OV2640 |
| **N04** | Câmera Térmica — Aquisição visual e termográfica | ESP-IDF (C) · Microcontrolador ESP32-S3 WROOM · Sensor termográfico MLX90640 e câmera OV2640 |

</div>

**🌐 Comunicação**: MQTT/TLS (WSS), HTTP/HTTPS POST, armazenamento local em cartão SD

### 🖥️ Servidor (Backend)

Sistema central em **Python** rodando em **Raspberry Pi 4**:

| Módulo | Funcionalidade |
|:-------|:---------------|
| **server01Full.py** | 🔌 Ingestão MQTT • 🚀 API REST (Flask) • 💾 InfluxDB • 🌡️ Registro incremental de matrizes térmicas em CSV |
| **server01IA.py** | 🤖 Serviço IA (Eng. GePeTo) • 📊 Consulta ao InfluxDB • 📝 Geração e gravação de laudos agronômicos |
| **serverTermica.py** | 🌡️ Variante simplificada focada no recebimento de dados do sensor termográfico |

**🛠️ Stack Tecnológico**: Python 3.x • Flask • InfluxDB • MQTT (paho-mqtt) • OpenAI GPT-4o (implementação atual) • NumPy

---

## 🛠️ Tecnologias Utilizadas

<div align="center">

### 🔩 Hardware

![ESP32-C6](https://img.shields.io/badge/ESP32--C6%20Zero-✓-orange?style=flat-square)
![ESP32-S3](https://img.shields.io/badge/ESP32--S3%20Zero-✓-orange?style=flat-square)
![ESP32-S3](https://img.shields.io/badge/ESP32--S3%20WROOM-✓-orange?style=flat-square)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi%204/5-✓-red?style=flat-square)
![KiCad](https://img.shields.io/badge/KiCad-PCB%20Aberta-314CB0?style=flat-square)
![3D Print](https://img.shields.io/badge/Base%203D-STL-555555?style=flat-square)

**Microcontroladores**: ESP32-C6 Zero • ESP32-S3 Zero • ESP32-S3 WROOM • ESP32-CAM  
**Sensores ambientais e ópticos**: DHT11 • DHT22 • DS18B20 • HW-072 • HD-38 • boias de nível • câmera OV2640  
**Sensor termográfico**: MLX90640 (matriz infravermelha 24×32 px)

### 💻 Software

![C/C++](https://img.shields.io/badge/C/C++-ESP--IDF%20v5.x-blue?style=flat-square&logo=c%2B%2B)
![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square&logo=python)
![Flask](https://img.shields.io/badge/Flask-API%20REST-black?style=flat-square&logo=flask)
![MQTT](https://img.shields.io/badge/MQTT/WSS-TLS-green?style=flat-square)
![InfluxDB](https://img.shields.io/badge/InfluxDB-Time%20Series-22ADF6?style=flat-square&logo=influxdb)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=flat-square&logo=grafana)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-00A67E?style=flat-square&logo=openai)

</div>

---

## 📊 Escalabilidade (Arquitetura de Referência)

<div align="center">

| 🏭 Capacidade Estimada | 💻 Solução | ⚡ Cenário |
|:--------------|:-----------|:---------------|
| **1-20 estufas** | Raspberry Pi 4 | Pequenos produtores e laboratório |
| **21-50 estufas** | Raspberry Pi 5 | Médios produtores |
| **51-1.000 estufas** | Servidor dedicado | Grande escala |
| **1.000+ estufas** | Edge + Cloud | Arquitetura distribuída |

</div>

Os intervalos apresentados constituem estimativas preliminares de dimensionamento arquitetural. A capacidade efetiva depende da frequência de aquisição, do volume de imagens, da retenção de dados e dos recursos computacionais disponíveis, devendo ser determinada mediante ensaios de carga.

---

## 🚀 Início Rápido

### 1️⃣ Clone o Repositório

```bash
git clone https://github.com/marcelinoandrade/greense.git
cd greense
```

### 2️⃣ Explore as Soluções

- 📦 **Hardware**: Explore [`client/`](client/) — cada projeto possui README específico com instruções detalhadas
- 🖥️ **Servidor**: Consulte [`server/`](server/) e `server/N01_RASP4_LAB/` para documentação de instalação e configuração

### 3️⃣ Documentação

Cada módulo cliente possui seu próprio README com:
- 📋 Requisitos de hardware
- 🔧 Instruções de instalação
- ⚙️ Configuração específica
- 🧪 Guia de testes

---

## 📁 Estrutura do Repositório

```
greense/
├── 📦 client/                          # Soluções de hardware e firmware (ESP-IDF / C)
│   ├── greense/                       # Firmware comum da N01 e da N02
│   ├── N01_Estufa_Germinar/           # 🌱 Germinação no ESP32-C6 Zero (+ PCB KiCad e base 3D)
│   ├── N02_Estufa_Maturar/            # 🌿 Maturação no ESP32-S3 Zero
│   ├── N03_Estufa_Camera/             # 📷 Câmera visual (OV2640)
│   └── N04_Estufa_Termica/            # 🌡️ Aquisição visual (OV2640) e termográfica (MLX90640)
├── 🖥️ server/                          # Sistema servidor
│   └── N01_RASP4_LAB/                 # Backend Raspberry Pi 4
├── 🌐 docs/                            # Página web do projeto
└── 📄 README.md                        # Este arquivo
```

---

## 📝 Licença

Este projeto está sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 📧 Contato e Suporte

<div align="center">

| 🌐 Website | 💼 LinkedIn | 🏛️ Instituição |
|:----------|:--------|:---------------|
| [www.greense.com.br](https://www.greense.com.br) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-Prof.%20Marcelino%20Andrade-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/marcelino-andrade-b164b369) | Universidade de Brasília |

**Coordenação**: Prof. Marcelino Monteiro de Andrade  
**Faculdade**: Ciências e Tecnologias em Engenharia (FCTE) – Universidade de Brasília

</div>

---

<div align="center">

### 🌱 Desenvolvido na Universidade de Brasília

**greenSe** - Tecnologia IoT, termografia e inteligência artificial aplicadas a cultivos protegidos

[⬆️ Voltar ao topo](#topo)

</div>
