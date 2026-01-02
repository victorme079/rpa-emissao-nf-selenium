Automação de Emissão de Notas Fiscais com Selenium
Descrição do Projeto
Este projeto consiste em um robô de automação (RPA) que realiza a emissão em lote de Notas Fiscais Eletrônicas (NFe). O sistema automatiza todo o fluxo de trabalho: desde a autenticação em um portal web até o preenchimento de formulários complexos a partir de uma base de dados em Excel, finalizando com o download automático dos arquivos XML gerados.

Problema Resolvido
Processos manuais de emissão de notas fiscais são repetitivos e propensos a erros de digitação. Esta automação elimina o trabalho manual, garantindo que os dados da planilha (como CPF, CEP e Valores) sejam transferidos com 100% de precisão para o sistema de faturamento em poucos segundos.

Tecnologias Utilizadas
Python 3.13+: Linguagem de programação principal.

Selenium Webdriver: Automação da interação com o navegador.

Pandas: Manipulação e leitura da base de dados Excel.

WebDriver Manager: Gerenciamento automático de versões do driver do Chrome.

HTML/JavaScript: Utilizados para a criação do ambiente de simulação do sistema de faturamento.

Diferenciais Técnicos desta Implementação
Explicit Waits: Uso de WebDriverWait em vez de time.sleep, garantindo que o robô seja mais rápido e resiliente a oscilações de velocidade da internet.

Tratamento de Exceções: Implementação de blocos try-except para que o robô registre erros em linhas específicas da planilha sem interromper a execução total do processo.

Gestão Dinâmica de Diretórios: O código identifica automaticamente o local de execução e organiza os downloads em uma pasta específica do projeto, facilitando a portabilidade.

Limpeza de Dados: Tratamento automático de strings para remoção de caracteres especiais em campos de documentos (CPF/CNPJ).

Como Executar o Projeto
Pré-requisitos: Certifique-se de ter o Chrome instalado.

Instalação de Dependências:

Bash

pip install selenium pandas webdriver-manager openpyxl
Execução:

Mantenha os arquivos login.html, index.html e NotasEmitir.xlsx na mesma pasta do script.

Execute o arquivo Emissao.ipynb através do Jupyter Notebook ou VS Code.

Estrutura de Arquivos
Emissao.ipynb: Script principal da automação.

NotasEmitir.xlsx: Base de dados dos clientes e produtos.

login.html / index.html: Interface web simulada para o processo de emissão.

/downloads: Pasta criada automaticamente para armazenar os XMLs emitidos.