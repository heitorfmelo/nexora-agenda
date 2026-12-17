<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Agenda" width="100%"></a>

# 🎬 Nexora Agenda · Gravações e Escalas de Equipe

![Status](https://img.shields.io/badge/Dispon%C3%ADvel-22ff88?style=for-the-badge&labelColor=0a0720)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white&style=for-the-badge&labelColor=0a0720)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white&style=for-the-badge&labelColor=0a0720)
![Testes](https://img.shields.io/badge/212_testes-a78bfa?style=for-the-badge&labelColor=0a0720)

> **Repositório vitrine.** O código-fonte é mantido em ambiente privado. Aqui estão o produto, as telas, a origem como case de sucesso e as decisões de engenharia.

---

## 📸 Telas

<table>
<tr><td width="50%" valign="top"><img src="docs/telas/agenda_lista.jpg" alt="Agenda da semana" width="100%"><br><sub>Agenda da semana com horário, tipo, local e a equipe de cada gravação</sub></td>
<td width="50%" valign="top"><img src="docs/telas/agenda_gravacao.jpg" alt="Nova gravação recusando escala dupla" width="100%"><br><sub>Nova gravação: o sistema recusa quem já está em outra gravação no mesmo horário</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/agenda_quadro.jpg" alt="Quadro do dia na TV" width="100%"><br><sub>Quadro do dia na TV do corredor, com relógio e a luz de "no ar"</sub></td>
<td width="50%" valign="top"><img src="docs/telas/agenda_relatorios.jpg" alt="Relatórios" width="100%"><br><sub>Relatórios de gravações e horas por pessoa, com exportação em Excel</sub></td></tr>
<tr><td width="50%" valign="top" align="center"><img src="docs/telas/agenda_lista_m.jpg" alt="Agenda no celular" width="60%"><br><sub>Agenda no celular</sub></td>
<td width="50%" valign="top" align="center"><img src="docs/telas/agenda_quadro_m.jpg" alt="Quadro no celular" width="60%"><br><sub>Quadro do dia no celular</sub></td></tr>
</table>

<sub>Emissora fictícia de demonstração (TV Horizonte), com dados inventados.</sub>

---

## 🏆 Case de sucesso · TV Atalaia

O Nexora Agenda nasceu como o sistema interno de **agendamento de funções da TV Atalaia** (Aracaju/SE), onde organizou na prática as gravações ao vivo, de estúdio e externas e as escalas das equipes técnicas, no lugar da planilha e das mensagens soltas.

A versão produto (2.0) mantém todas as funções, **sem nenhum dado da emissora**, e foi reconstruída com segurança, LGPD, testes e visual novo.

> Não confundir com o **[Nexora Studio](https://github.com/heitorfmelo/nexora-studio)**, que é o produto para barbearias e estúdios de tatuagem.

---

## ⚙️ O que o sistema faz

### 🗓️ Agenda
* Gravações por período, agrupadas por dia, com horário grande, tipo, local, observação e a equipe de cada uma. Filtro por tipo e data e busca por programa, local, pessoa ou função.
* **Ao vivo:** escolhe o programa e entra na agenda e no quadro sem escala, porque a equipe é fixa.
* **Estúdio:** escolhe a produção e monta a equipe pessoa por pessoa, com a função de cada uma, filtrando pelo setor.
* **Externa:** escolhe o cliente ou a pauta e monta a equipe; duas pessoas da mesma função na mesma equipe são recusadas.
* **Ninguém é escalado em dois lugares ao mesmo tempo:** se alguém já está em outra gravação no mesmo horário, o sistema recusa e diz onde a pessoa está.
* Repetir uma gravação na semana seguinte com um clique, e registro de quem criou e quem alterou por último.

### 📺 Quadro do dia (TV do corredor)
* Estúdio e ao vivo de um lado, externas do outro, com relógio grande e a luz vermelha de **no ar** no que está acontecendo agora.
* Depois das 16h (ajustável), mostra também as gravações de amanhã.
* Atualiza a cada 15 segundos e avisa "A programação foi atualizada" quando algo é criado, alterado **ou excluído**, com som se for ligado.
* Abre sem login por um **endereço secreto**, que pode ser trocado se vazar.

### 📊 Relatórios e cadastros
* Gravações e horas por mês, por programa ou pauta, e **horas trabalhadas por pessoa**, com exportação em **Excel e CSV**.
* Programas ao vivo, produções de estúdio, clientes e pautas, funções, funcionários e setores. Cada setor diz se trabalha no estúdio e/ou sai para externas.
* O que já foi usado em gravações é desativado em vez de apagado, para o histórico continuar certo.

### 👥 Perfis e marca do cliente
| Perfil | Pode |
|---|---|
| **Consulta** | Ver a agenda, o quadro e os relatórios |
| **Programação** | Também agendar, montar equipes e manter os cadastros |
| **Administrador** | Também usuários, setores, dados da empresa e o endereço do quadro da TV |

Nome, CNPJ, logo e cor da emissora aparecem no menu, na entrada e no quadro da TV.

---

## 🔐 Segurança e LGPD

* Senhas criptografadas, proteção CSRF, perfis de acesso e relatórios e exportações só com login.
* Nomes e textos nunca viram código na tela (proteção contra injeção no cronograma).
* Nenhuma senha no código; licença acompanhada pela **[Nexora Licenças](https://github.com/heitorfmelo/nexora-licencas)**.
* Páginas de Privacidade, Termos de uso e Acessibilidade, com a emissora cliente como dona dos dados.

---

## 🛠️ Stack

`Python` • `Flask` • `Flask-SQLAlchemy` • `Flask-Migrate (Alembic)` • `Flask-Login` • `Flask-WTF` • `MySQL` (ou SQLite para testar) • `openpyxl` • `cryptography (Ed25519)` • `Flask-Compress` • `Gunicorn` (Linux) • `Waitress` (Windows) • `Pytest`

---

## ✅ Qualidade

**220 testes automatizados**, revisados em dezembro de 2026. Cada tela é aberta com cada perfil (consulta, programação e administrador) para conferir quem entra e quem é barrado, e a regra de escala dupla é testada nos três tipos de gravação.

### 🆕 Novidades (dezembro de 2026)

- Excluir agora é excluir de verdade (usuários, pessoas, programas, funções e setores). Quem tem histórico some das escolhas e aparece como "(excluído)" nas gravações antigas.
- Teste de carga com 60 mil gravações e 130 mil escalas: relatórios de 2,6 s para 0,3 s e a semana da agenda em cerca de 0,1 s.
- Alerta de tela lenta: se alguma tela demorar, o responsável é avisado antes de o cliente reclamar.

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
