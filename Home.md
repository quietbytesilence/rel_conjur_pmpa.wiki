_Welcome to the rel_conjur_pmpa wiki!_

# **Wiki do Projeto: Sistema de Levantamento Estatístico e Acompanhamento de Documentos**

Bem-vindo à Wiki do projeto **Sistema de Levantamento Estatístico e Acompanhamento de Documentos**. Este projeto foi desenvolvido para automatizar a análise de planilhas de registros de chegada de documentos na Consultoria Jurídica da Polícia Militar do Pará (Conjur/PMPA). Ele filtra, trata e gera relatórios imprimíveis com base nos dados processados.

---

## **Índice**
1. [Descrição do Projeto](#descrição-do-projeto)
2. [Funcionalidades](#funcionalidades)
3. [Tecnologias Utilizadas](#tecnologias-utilizadas)
4. [Instalação e Configuração](#instalação-e-configuração)
5. [Como Usar](#como-usar)
6. [Estrutura do Código](#estrutura-do-código)
7. [Contribuição](#contribuição)
8. [Licença](#licença)
9. [Contato](#contato)

---

## **Descrição do Projeto**
O sistema foi criado para auxiliar a Consultoria Jurídica da PMPA no gerenciamento de documentos. Ele analisa planilhas de registros de chegada de processos, filtra os dados e gera relatórios detalhados e imprimíveis. O objetivo é otimizar o processo de acompanhamento de prazos e pendências, garantindo maior eficiência e organização.

---

## **Funcionalidades**
- **Análise de Planilhas:** O sistema lê e processa dados de planilhas do Google Sheets.
- **Filtragem de Dados:** Filtra processos com base em critérios como prazos e pendências.
- **Geração de Relatórios:** Produz relatórios em HTML que podem ser impressos ou exportados.
- **Detecção de Pendências:** Identifica processos que estão fora do prazo ou que precisam de atenção.
- **Interface Simples:** Gera uma interface amigável para visualização e impressão dos relatórios.

---

## **Tecnologias Utilizadas**
- **Google Apps Script:** Linguagem de script baseada em JavaScript para automação de tarefas no Google Workspace.
- **Google Sheets:** Armazenamento e manipulação de dados em planilhas.
- **HTML/CSS:** Geração de relatórios estilizados e imprimíveis.
- **JavaScript:** Lógica de programação para manipulação de dados e funcionalidades.

---

## **Instalação e Configuração**
### **Pré-requisitos**
1. Uma conta Google com acesso ao Google Sheets e Google Drive.
2. Uma planilha do Google Sheets com os dados de registros de chegada de documentos.

### **Passos para Configuração**
1. **Crie uma Planilha:**
   - Crie uma planilha no Google Sheets com as colunas necessárias (ex.: Data de Chegada, PAE, Prazo, etc.).
   - Compartilhe a planilha com o script (se necessário).

2. **Crie um Projeto no Google Apps Script:**
   - Acesse [Google Apps Script](https://script.google.com/).
   - Crie um novo projeto e cole o código fornecido.

3. **Configure o Script:**
   - Substitua o valor de `spreadsheetId` no código pelo ID da sua planilha.
   - Defina as abas e colunas corretas no código.

4. **Execute o Script:**
   - Execute a função `gerar_Relatorio` para gerar o relatório.

---

## **Como Usar**
### **Funções Principais**
1. **`pegador(range, aba)`:** Retorna o valor de uma célula específica na planilha.
2. **`encontrarUltimaLinhaPreenchida(aba, coluna)`:** Encontra a última linha preenchida em uma coluna específica.
3. **`data_chegada(aba, coluna)`:** Retorna a última data de chegada de processos em uma aba.
4. **`pendencia(aba)`:** Verifica se há pendências na aba especificada.
5. **`gerar_Relatorio()`:** Gera o relatório final em HTML.

### **Exemplo de Uso**
1. Abra o Google Apps Script.
2. Execute a função `gerar_Relatorio`.
3. Uma janela modal será aberta com o relatório gerado.
4. Clique em "IMPRIMIR RELATÓRIO" para imprimir ou salvar o relatório.

---

## **Estrutura do Código**
O código está organizado em funções modulares, cada uma responsável por uma tarefa específica. Abaixo está uma visão geral da estrutura:

### **Funções de Acesso aos Dados**
- **`pegador(range, aba)`:** Acessa valores específicos na planilha.
- **`encontrarUltimaLinhaPreenchida(aba, coluna)`:** Encontra a última linha com dados.

### **Funções de Processamento**
- **`datador(data)`:** Formata datas para exibição.
- **`subtrairDatas(data1, data2)`:** Calcula a diferença entre duas datas.
- **`somarDias(data, dias)`:** Adiciona dias a uma data.

### **Funções de Relatório**
- **`linha_relatorio(aba)`:** Gera uma linha de relatório para uma aba específica.
- **`gerarPaginaHTML(jur1, jur2, jur3, jur4)`:** Cria o HTML do relatório.
- **`gerarTabelaHTML(parametros, titulo)`:** Gera tabelas HTML para cada aba.

### **Funções de Interface**
- **`gerar_Relatorio()`:** Exibe o relatório em uma janela modal.

---

## **Contribuição**
Contribuições são bem-vindas! Siga estas etapas para contribuir:

1. Faça um **fork** do repositório.
2. Crie uma **branch** para sua feature (`git checkout -b feature/nova-feature`).
3. Faça commit das suas alterações (`git commit -m 'Adiciona nova feature'`).
4. Faça push para a branch (`git push origin feature/nova-feature`).
5. Abra um **Pull Request**.

### **Padrões de Código**
- Use nomes descritivos para variáveis e funções.
- Comente o código sempre que necessário.
- Mantenha o código modular e reutilizável.

---

## **Contato**
- **Autor:** Gustavo Maciel
- **GitHub:** [@quietbytesilence](https://github.com/quietbytesilence)
- **Telegram:** [t.me/lievasomal](https://t.me/lievasomal)

---

