# 🏗️ Elevador Automatizado com Arduino v1.0 — PROSAMI 2025

Protótipo funcional de elevador automatizado desenvolvido como projeto técnico no **Colégio São Miguel** (Passa Quatro – MG) para a mostra científica **PROSAMI 2025**.

Este projeto estabeleceu a estrutura mecânica, eletrônica e lógica de controle que serviu de base para o desenvolvimento posterior do **[Elevador de Alta Segurança 2.0](https://github.com/henriqueoliveira111/elevador-alta-seguranca-2.0)** (vencedor do 1º lugar na PROSAMI 2026).

---

## 🎯 Objetivo e Escopo

Validar a integração entre sensores de posicionamento, acionamento de motor e lógica embarcada em C++ para simular o funcionamento real de um elevador multipavimentos, garantindo paradas precisas em cada andar e atendimento ordenado às chamadas.

---

## ⚙️ Funcionalidades Implementadas

* **Detecção de Posição por Andar:** Leitura de sensores magnéticos (*Reed Switches*) instalados na estrutura para identificar com precisão a chegada da cabine em cada pavimento.
* **Lógica de Chamadas e Movimentação:** Processamento de botões de chamada, definição automática do sentido de deslocamento (subida/descida) e parada controlada no andar de destino.
* **Sinalização e Feedback:** Indicação visual/sonora de movimentação e chegada de andar durante a operação do protótipo.

---

## 🛠️ Hardware Utilizado

* **Microcontrolador:** Arduino UNO R3 (programação em C++ via Arduino IDE)
* **Sensores:** Chaves magnéticas (*Reed Switches*) + ímã acoplado à cabine
* **Atuadores:** Motor para tração da cabine
* **Interface:** Botões de chamada (*push-buttons*) e componentes de sinalização em protoboard/bancada

---

## 📈 Evolução do Projeto

A partir da experiência e dos testes realizados nesta primeira versão (2025), o sistema foi completamente refatorado em 2026 para a versão **[Elevador de Alta Segurança 2.0](https://github.com/henriqueoliveira111/elevador-alta-seguranca-2.0)**, incorporando:
* Arquitetura em Máquina de Estados Finitos (FSM) e algoritmo SCAN;
* Supervisão remota em tempo real (SCADA) via Wi-Fi com módulo **ESP-01S**;
* Sensor de incêndio por interrupção externa, persistência em memória **EEPROM** e display **LCD 16x2 I2C**.

---

## 👨‍💻 Autor
**Henrique Roldão de Oliveira**  
Técnico em Eletrônica — Colégio São Miguel  
[LinkedIn](https://www.linkedin.com/in/henrique-roldao-de-oliveira)
**Henrique Roldão de Oliveira**  
Técnico em Eletrônica — Colégio São Miguel  
[LinkedIn](https://www.linkedin.com/in/henrique-roldao-de-oliveira)
