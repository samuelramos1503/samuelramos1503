<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Samuel Ramos — Desenvolvimento Web, Automação de Processos e Integrações" src="./assets/hero-dark.svg" width="100%">
</picture>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Samuel%20Ramos-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/samuel-ramos-dionisio-6943a6420/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-(33)%2098710--9757-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5533987109757)
[![Gmail](https://img.shields.io/badge/E--mail-ramosbrgv1%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ramosbrgv1@gmail.com)
[![Currículo PDF](https://img.shields.io/badge/Curr%C3%ADculo_PDF-Download-c5f277?style=for-the-badge&logo=readthedocs&logoColor=101314)](./assets/curriculo-samuel-ramos.pdf)

</div>

---

### Sobre Mim & Atuação Atual

Sou estudante de **Análise e Desenvolvimento de Sistemas** na **Faculdade IMES** (Governador Valadares, MG) e atuo na prática com **Automação de Processos (RPA), Integração de Sistemas e Desenvolvimento Web**.

- **No dia a dia:** Desenvolvo e mantenho rotinas em **Python** e **Playwright** na **Faculdade IMES** que integram o sistema de gestão acadêmica (**Solis/Sagu2**), repositórios documentais (**GED / Google Drive**) e o ambiente virtual (**Moodle LMS via API REST**), eliminando tarefas manuais repetitivas em larga escala.
- **No desenvolvimento web:** Crio sites institucionais, catálogos interativos e portais protegidos com identidade visual autoral, foco em performance mobile e conversão direta.
- **Metodologia:** `01. Entender` (mapear regras de negócio e gargalos) ➔ `02. Desenvolver` (arquitetura modular e código assistido por IA com revisão rigorosa) ➔ `03. Validar` (testes de ponta a ponta e tratamento de exceções).

---

### Stack & Ferramentas

| Camada | Tecnologias em Uso Prático |
| :--- | :--- |
| **Automação, RPA & Dados** | ![Python](https://img.shields.io/badge/Python-101314?style=flat-square&logo=python&logoColor=c5f277) ![Playwright](https://img.shields.io/badge/Playwright-101314?style=flat-square&logo=playwright&logoColor=c5f277) ![SQLite](https://img.shields.io/badge/SQLite-101314?style=flat-square&logo=sqlite&logoColor=c5f277) ![RapidOCR](https://img.shields.io/badge/RapidOCR_%2F_PDF-101314?style=flat-square) ![Regex](https://img.shields.io/badge/Regex-101314?style=flat-square) ![XML](https://img.shields.io/badge/XML_%2F_DOCX-101314?style=flat-square) |
| **APIs & Integrações** | ![REST APIs](https://img.shields.io/badge/APIs_REST-101314?style=flat-square&logo=fastapi&logoColor=c5f277) ![Moodle API](https://img.shields.io/badge/Moodle_Web_Services-101314?style=flat-square&logo=moodle&logoColor=c5f277) ![Google Drive API](https://img.shields.io/badge/Google_Drive_API-101314?style=flat-square&logo=googledrive&logoColor=c5f277) ![Google Sheets API](https://img.shields.io/badge/Google_Sheets_API-101314?style=flat-square&logo=googlesheets&logoColor=c5f277) ![SMTP](https://img.shields.io/badge/SMTP_Automations-101314?style=flat-square) |
| **Desenvolvimento Web** | ![HTML5](https://img.shields.io/badge/HTML5-101314?style=flat-square&logo=html5&logoColor=c5f277) ![CSS3](https://img.shields.io/badge/CSS3-101314?style=flat-square&logo=css3&logoColor=c5f277) ![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-101314?style=flat-square&logo=javascript&logoColor=c5f277) ![Node.js](https://img.shields.io/badge/Node.js-101314?style=flat-square&logo=nodedotjs&logoColor=c5f277) ![Web Crypto](https://img.shields.io/badge/AES--256_%2F_Web_Crypto-101314?style=flat-square) ![Git](https://img.shields.io/badge/Git_%26_GitHub-101314?style=flat-square&logo=git&logoColor=c5f277) |

---

### Automação de Processos & Integrações (Estudos de Caso Reais)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/pipeline-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/pipeline-light.svg">
  <img alt="Arquitetura dos fluxos de automação em Python" src="./assets/pipeline-dark.svg" width="100%">
</picture>

<br/>

> Os sistemas internos abaixo operam sobre dados acadêmicos reais e, por conformidade e segurança institucional (LGPD), possuem código-fonte privado. Abaixo detalho a arquitetura e o problema resolvido em cada projeto:

<details open>
<summary><strong>01. Suspensão e Reativação Automatizada de Disciplinas</strong> — <code>Python · APIs REST · SQLite · GED · Moodle · SMTP</code></summary>
<br/>

- **Desafio:** Acompanhar entregas pendentes de documentos de centenas de alunos, respeitar janelas de prazo (120 dias) e bloquear/liberar o acesso às disciplinas sem depender de conferência manual diária.
- **Solução:** Rotina integrada que consulta pendências no **Solis**, audita os arquivos entregues no **GED**, aplica automaticamente a suspensão ou reativação no **Moodle via API REST**, registra o ciclo de vida em **SQLite** e notifica o aluno por e-mail.
- **Fluxo:** `Consultar pendências no Solis` ➔ `Conferir GED` ➔ `Aplicar regras de prazo` ➔ `Atualizar Moodle & notificar por SMTP`.
</details>

<details>
<summary><strong>02. Robô de Gestão de Dependências Acadêmicas</strong> — <code>Python · Playwright · APIs REST · Moodle</code></summary>
<br/>

- **Desafio:** Atender solicitações de dependência exigia cruzar histórico escolar no ERP, criar salas virtuais, matricular alunos e recriar questionários/provas manualmente entre sistemas distintos.
- **Solução:** Scripts modulares que conectam o **Solis** ao **Moodle**, automatizando a criação de turmas, matrículas em lote e migração/raspagem estruturada de bancos de questões e avaliações, com tratamento de exceções e pontos assistidos de revisão.
- **Fluxo:** `Consultar solicitação` ➔ `Conferir histórico` ➔ `Criar sala e matricular` ➔ `Migrar provas e atividades`.
</details>

<details>
<summary><strong>03. Régua Inteligente de Cobrança Documental (Pós-Graduação)</strong> — <code>Python · Google Drive & Sheets API · SQLite · RapidOCR · SMTP</code></summary>
<br/>

- **Desafio:** Cobrar documentos pendentes sem enviar mensagens repetidas para quem já regularizou a situação e detalhando exatamente quais itens faltam para cada aluno.
- **Solução:** Cruzamento automático entre **Solis**, pastas no **Google Drive** e planilhas de controle no **Google Sheets**. Dispara e-mails personalizados em **3 etapas com intervalos de 10 dias**, rastreados em **SQLite**, interrompendo automaticamente a régua assim que a regularização é detectada.
- **Fluxo:** `Identificar aluno` ➔ `Cruzar Drive e Sheets` ➔ `Validar etapa no SQLite` ➔ `Disparar e-mail personalizado`.
</details>

<details>
<summary><strong>04. Análise de Horas Complementares com OCR</strong> — <code>Python · RapidOCR · Playwright · Google Drive API</code></summary>
<br/>

- **Desafio:** Conferir certificados em múltiplos layouts (PDFs nativos e imagens escaneadas), validando titularidade do aluno, datas, carga horária, regras de teto institucional e possíveis duplicidades.
- **Solução:** Motor heurístico multicamadas com extração textual e **OCR visual**, validação de regras acadêmicas, arquivamento organizado no **Google Drive** e preenchimento assistido do parecer técnico no sistema acadêmico.
- **Fluxo:** `Obter certificado` ➔ `Extrair via texto/OCR` ➔ `Validar critérios e duplicidade` ➔ `Gerar parecer acadêmico`.
</details>

<details>
<summary><strong>05. Geração em Lote de Históricos Acadêmicos</strong> — <code>Python · Playwright · python-docx · PowerShell · Word/PDF</code></summary>
<br/>

- **Desafio:** Coletar dados cadastrais, notas, cargas horárias e períodos cursados de múltiplos alunos e transcrever tudo manualmente para documentos formais sem erros de digitação.
- **Solução:** Automação que extrai os registros acadêmicos completos via **Playwright**, popula matrizes padronizadas em **Word (`python-docx`)** organizadas por curso e converte os lotes finais em **PDF** utilizando automação local do Microsoft Word.
</details>

<details>
<summary><strong>06. Controle de Diplomas Registrados via XML</strong> — <code>Python · ElementTree XML · Google Sheets API · LGPD</code></summary>
<br/>

- **Desafio:** Consolidar remessas de diplomas registrados em XML em uma planilha central sem duplicar lançamentos e preservando o padrão visual e de privacidade.
- **Solução:** Leitura automatizada de diretórios de remessas e parse de **XMLs** de diplomas/históricos, identificação de códigos MEC por curso, mascaramento automático de CPF (`***.000.000-**`), verificação anti-duplicidade e inserção formatada via **Google Sheets API**.
</details>

---

### Projetos Web & Experiências Digitais (Ao Vivo)

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://simaraalmeida.netlify.app/" target="_blank">
        <img src="./assets/simara-almeida-preview.jpg" alt="Dra. Simara Almeida — Site e Portal de Receitas" width="100%" />
      </a>
      <h4>Dra. Simara Almeida — Clínica & Portal VIP</h4>
      <p>Presença digital para nutricionista funcional com apresentação clínica, planos, integração de agendamento via WhatsApp e <strong>Portal de Receitas VIP protegido por criptografia</strong>, busca instantânea e filtros por protocolo clínico.</p>
      <p><code>HTML5</code> · <code>CSS3</code> · <code>JavaScript</code> · <code>Netlify Functions</code> · <code>AES-256-GCM</code></p>
      <p><a href="https://simaraalmeida.netlify.app/"><strong>Visitar projeto online ↗</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://estacaodasflores.page-online.workers.dev/" target="_blank">
        <img src="./assets/estacao-das-flores-preview.png" alt="Estação das Flores — Catálogo Digital" width="100%" />
      </a>
      <h4>Estação das Flores — Catálogo & Montador</h4>
      <p>Catálogo digital responsivo por coleções com carrosséis fluidos e um <strong>montador interativo de presentes</strong> onde o cliente escolhe ocasião, estilo e acompanhamentos para gerar o pedido estruturado direto no WhatsApp da loja.</p>
      <p><code>HTML5</code> · <code>CSS3</code> · <code>JavaScript</code> · <code>Cloudflare Workers</code> · <code>WhatsApp</code></p>
      <p><a href="https://estacaodasflores.page-online.workers.dev/"><strong>Visitar projeto online ↗</strong></a></p>
    </td>
  </tr>
</table>

---

<div align="center">
  <sub>Governador Valadares, MG · Aberto a oportunidades em Desenvolvimento, Automação de Processos (RPA) e Integrações.</sub><br/>
  <sub>Contato direto: <a href="mailto:ramosbrgv1@gmail.com">ramosbrgv1@gmail.com</a> · <a href="https://wa.me/5533987109757">(33) 98710-9757</a></sub>
</div>
