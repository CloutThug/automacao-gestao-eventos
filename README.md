# 🤖 Automação de Gestão de Eventos (Indaiá Eventos)

Este projeto é uma solução de **RPA (Robotic Process Automation)** desenvolvida para automatizar o fluxo de cadastro e atualização de eventos entre planilhas de controle e o sistema web corporativo.

## 🚀 O Problema Resolvido
O processo manual exigia buscar links em pastas do Google Drive, logar no sistema, preencher formulários repetitivos e atualizar planilhas manualmente. Isso consumia horas e gerava erros humanos.

## 🛠️ Tecnologias Utilizadas
- **Python 3.13**
- **Selenium WebDriver:** Automação de interface web e interação com DOM.
- **Google Drive API v3:** Busca avançada de arquivos e pastas na nuvem.
- **Google Sheets API v4:** Leitura e escrita de dados em tempo real.
- **OAuth 2.0:** Autenticação segura.

## ⚙️ Funcionalidades
1. **Scanner Inteligente:** Lê a planilha de controle e identifica eventos pendentes.
2. **Busca no Drive:** Localiza pastas contratuais (Contrato, OS, Layout) usando lógica de palavras-chave para evitar erros.
3. **Preenchimento Web:** Acessa o CRM da empresa, preenche os links encontrados e salva as alterações.
4. **Feedback Automático:** Retorna à planilha original e marca o status como "OK" após o sucesso.

## 📦 Como rodar este projeto
1. Clone o repositório.
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

---

## 🇺🇸 English version

**Event Management RPA (Indaiá Eventos).** A Python RPA bot that automates event registration and updates between a control spreadsheet and the company's web CRM.

**Problem.** Staff had to find links in Google Drive folders, log in to the CRM, fill in the same forms over and over and update the spreadsheet by hand. Each batch took 1.5–2 hours and was prone to human error.

**Result.** The same batch now runs in 10–15 minutes (over 80% faster).

**Stack.** Python 3.13 · Selenium WebDriver · Google Drive API v3 · Google Sheets API v4 · OAuth 2.0

**How it works**
1. Reads the control sheet and finds pending events.
2. Searches Google Drive for each event's contract, work-order and layout folders, using keyword rules to avoid mismatches.
3. Opens the CRM, fills in the links found and saves.
4. Writes "OK" back to the spreadsheet after each successful run.
