<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Agenda" width="100%"></a>

# 🎬 Nexora Agenda · Gravações e Escalas de Equipe

![Status](https://img.shields.io/badge/Usado_em_emissora_de_TV-a78bfa?style=for-the-badge&labelColor=0a0720)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white&style=for-the-badge&labelColor=0a0720)
![MySQL](https://img.shields.io/badge/MySQL-SQLAlchemy-4479A1?logo=mysql&logoColor=white&style=for-the-badge&labelColor=0a0720)
![Docker](https://img.shields.io/badge/Docker-Gunicorn-2496ED?logo=docker&logoColor=white&style=for-the-badge&labelColor=0a0720)

> **Repositório vitrine.** O código-fonte é mantido em ambiente privado. Aqui estão o problema resolvido, as funcionalidades e as decisões de engenharia.

---

## 📸 Telas

<img src="docs/telas/escalas.jpg" alt="Agenda de gravações da semana com a escala da equipe (ilustração com dados fictícios)" width="100%">

<sub>Agenda de gravações da semana com a escala da equipe (ilustração com dados fictícios)</sub>

<sub>Imagem ilustrativa do fluxo, com dados fictícios.</sub>

---

## 🏆 Case de sucesso · TV Atalaia

O Nexora Agenda nasceu dentro da **TV Atalaia** (Aracaju/SE), onde organizou na prática as **gravações em estúdio e externas** e as **escalas das equipes técnicas por função**, no lugar da planilha e das mensagens soltas. Cada setor passou a ver quem vai para onde, em qual gravação e com qual equipe.

---

## 🎯 O problema

Numa emissora de TV, cada gravação envolve estúdio ou equipe externa, cinegrafista, técnico, editor, programa e às vezes um cliente externo. Quando isso é combinado por planilha, mensagem e quadro na parede, sobra conflito de horário, equipe escalada duas vezes e ninguém sabe quem vai para onde.

O **Nexora Agenda** foi criado dentro de uma emissora de TV de Aracaju para organizar **as gravações e as escalas das equipes** num só lugar.

> Não confundir com o **[Nexora Studio](https://github.com/heitorfmelo/nexora-studio)**, que é o produto para barbearias e estúdios de tatuagem.

---

## ⚙️ Funcionalidades

### 1. Agenda de gravações
* Gravações **em estúdio e externas**, com data, horário, local, programa e cliente.
* Visão do cronograma para todos os setores envolvidos.

### 2. Equipe técnica inteligente
* A tela **se adapta ao tipo de gravação**: só aparecem as funções e as pessoas que fazem sentido para aquele tipo.
* Evita escalar a mesma pessoa em dois lugares ao mesmo tempo.

### 3. Escalas por setor
* Cadastro de **funcionários, departamentos, programas e clientes externos**.
* Escalas das equipes organizadas por departamento e programa.

---

## 🧠 Arquitetura

* **Camadas separadas:** rotas, serviços e repositórios, para que a regra de negócio não fique presa à tela nem ao banco.
* **Migrações versionadas** do banco com Flask-Migrate (Alembic).
* **Conteinerizado com Docker** e servido com Gunicorn: o mesmo ambiente no desenvolvimento e na produção.

---

## 🛠️ Stack

`Python` • `Flask` • `SQLAlchemy` • `Flask-Migrate` • `MySQL` • `Docker` • `Gunicorn` • `JavaScript`

---

<div align="center">

### 💬 Sua emissora ou produtora ainda organiza gravações na planilha?

Te mostro o Nexora Agenda funcionando com a rotina da sua equipe.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20Nexora%20Agenda%20no%20GitHub%20e%20quero%20saber%20mais."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

**[💬 Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20Nexora%20Agenda%20no%20GitHub%20e%20quero%20saber%20mais.) · [🌐 Abrir o portfólio 3D](https://heitorfmelo.github.io) · [🧊 Ver todos os produtos](https://github.com/heitorfmelo)**

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
