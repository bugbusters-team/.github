<div align="center">
  <img src="./logo-zelo.png" alt="Logo Zelo" height="56" />
  <p>
    <strong>Gestão inteligente de manutenção e ocorrências condominiais via WhatsApp e web.</strong>
  </p>
</div>

---

## Sobre o Zelo

O **Zelo** automatiza a triagem, priorização e acompanhamento de demandas prediais em condomínios residenciais, combinando atendimento conversacional no WhatsApp com painéis web dedicados para cada perfil da operação:

- **Morador:** abre chamados por texto ou áudio no WhatsApp e acompanha o andamento e a fila pública do condomínio pelo link pessoal.
- **Triagem Inteligente:** classifica cada ocorrência segundo critérios técnicos (**ABNT NBR 5674** e **Matriz GUT**), calcula prazos de atendimento conforme a escala da equipe e dispara alertas imediatos para casos **Graves**.
- **Zelador / Manutenção:** recebe ordens de serviço no WhatsApp, conclui o atendimento com **foto obrigatória** (sem metadados EXIF) ou devolve demandas fora de escopo com motivo registrado.
- **Síndico:** acompanha indicadores em tempo real, ocorrências críticas, pendências da equipe, histórico completo e exportação de relatórios em **PDF**.

---

## Repositórios e Documentação

| Repositório | Descrição | Stack Principal |
| :--- | :--- | :--- |
| [**`zelo-backend`**](https://github.com/bugbusters-team/zelo-backend) | API REST, motor de triagem com IA, webhook WhatsApp, controle de turnos, links assinados e geração de PDFs. | Python 3.12+, FastAPI, PostgreSQL (`psycopg`), Groq / OpenAI / Gemini / OpenRouter, Evolution API, ReportLab |
| [**`zelo-frontend`**](https://github.com/bugbusters-team/zelo-frontend) | Interface web responsiva com painéis do Síndico, Zelador e Morador autenticados via cookie `HttpOnly`. | Next.js 16 (App Router), React 19, TypeScript, HeroUI, Tailwind CSS 4 |

### Atalhos Rápidos

- [**Arquitetura e Fluxos**](https://github.com/bugbusters-team/zelo-backend/blob/develop/docs/arquitetura.md)
- [**Guia de Implantação do Piloto**](https://github.com/bugbusters-team/zelo-backend/blob/develop/docs/guia-piloto.md)
- [**Guia de Contribuição**](https://github.com/bugbusters-team/zelo-backend/blob/develop/CONTRIBUTING.md)

---

## Equipe e Revisão

Projeto de aprendizagem desenvolvido durante o **Bootcamp Orion AI Engineering 2026**, promovido pela New Rizon. Não se trata de um produto ou trabalho da empresa.

### Squad BugBusters

| Pessoa | Papel |
| --- | --- |
| **Rayssa Gabrielle** | Product Builder |
| **Erika Sayuri** | AI Engineer |
| **Gremis Tovar** | AI Engineer |
| **Rafael Montreuil** | AI Engineer |
| **Sueli da Hora** | AI Engineer |

### Colaboração pontual (Sprints 1 e 2)

| Pessoa | Papel |
| --- | --- |
| **Wendell Barbosa Costa** | AI Engineer |

### Mentoria e Revisão Técnica · Bootcamp Orion 2026 (New Rizon)

| Pessoa | Papel |
| --- | --- |
| **Alan Rocha** | Mentor |
| **Daniela Losekan** | Mentora |
