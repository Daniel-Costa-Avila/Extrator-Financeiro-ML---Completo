# Extrator-Financeiro-ML---Completo

Ferramenta para extrair informações financeiras e comerciais de anúncios em plataformas de e-commerce utilizando a extensão **Tampermonkey**.

A versão atual foi desenvolvida para funcionar nas páginas de anúncios do **Mercado Livre**, coletando dados dos anúncios e gerando automaticamente um arquivo em formato **XLSX**.

---

## 📌 O que o sistema faz

O script adiciona controles diretamente na página de anúncios do vendedor e permite:

- Extrair informações dos anúncios exibidos na conta.
- Percorrer múltiplas páginas de anúncios automaticamente.
- Evitar registros duplicados durante a coleta.
- Complementar informações dos anúncios quando possível.
- Identificar características do tipo de anúncio.
- Exportar os dados coletados para uma planilha Excel (`.xlsx`).
- Agendar extrações recorrentes por dia da semana e horário.

---

## 📋 Requisitos

Antes de instalar, você precisa ter:

- Um navegador compatível com extensões, como Google Chrome, Microsoft Edge ou Firefox.
- A extensão **Tampermonkey** instalada no navegador.
- Acesso à conta de vendedor da plataforma.
- Permissão para acessar a página de anúncios da conta.

> O script depende da página estar aberta no navegador e da sessão do usuário estar autenticada.

---

## 🚀 Instalação passo a passo

### 1. Instale o Tampermonkey

Instale a extensão **Tampermonkey** no seu navegador.

Depois da instalação, o ícone da extensão deverá aparecer na barra de extensões do navegador.

---

### 2. Abra o painel do Tampermonkey

Clique no ícone do Tampermonkey e selecione:

**Painel / Dashboard**

Em seguida, clique em:

**Criar um novo script**

---

### 3. Apague o código padrão

O Tampermonkey abrirá um editor com um código de exemplo.

Apague todo o conteúdo existente.

---

### 4. Cole o código do Extrator Financeiro

Copie todo o conteúdo do arquivo do script do projeto e cole dentro do editor do Tampermonkey.

O início do script deve conter o bloco de configuração do UserScript, semelhante a:

```javascript
// ==UserScript==
// @name         Extrator Financeiro ML - Completo
// @namespace    http://tampermonkey.net/
// @version      3.5
// @run-at       document-idle
// @grant        none
// ==/UserScript==
```

---

### 5. Salve o script

Pressione:

**Ctrl + S**

ou utilize a opção **Arquivo → Salvar** dentro do editor.

Depois disso, confirme que o script está marcado como **ativado** no painel do Tampermonkey.

---

## ▶️ Como utilizar

### 1. Acesse a página de anúncios

Entre na conta de vendedor e abra a página de gerenciamento de anúncios.

Na versão atual, o script foi preparado para páginas de anúncios do Mercado Livre.

É importante estar autenticado na conta antes de iniciar a extração.

---

### 2. Aguarde o carregamento da página

Espere a página terminar de carregar completamente.

Quando o script for carregado corretamente, serão exibidos botões adicionais na tela.

Os principais controles são:

- **📊 Extrair Financeiro (XLSX)**
- **⏰ Agendar Extração**

---

### 3. Execute uma extração manual

Clique em:

**📊 Extrair Financeiro (XLSX)**

O sistema começará a analisar os anúncios disponíveis.

Durante o processo, o texto do botão poderá mudar para indicar etapas como:

- consulta dos dados;
- leitura das páginas;
- complementação das informações;
- quantidade de anúncios encontrados.

Evite fechar a aba enquanto a extração estiver sendo executada.

---

### 4. Aguarde a paginação

O sistema tentará coletar os anúncios disponíveis e também percorrer as páginas da listagem.

Durante esse processo, ele poderá rolar a página e navegar automaticamente entre as páginas dos anúncios.

Não interaja com a paginação manualmente enquanto a extração estiver acontecendo.

---

### 5. Download da planilha

Ao finalizar a coleta, o navegador fará o download automático do arquivo:

```text
Relatorio_Financeiro.xlsx
```

A planilha é gerada com uma aba chamada:

```text
Financeiro
```

---

## 📊 Informações exportadas

Na configuração original do sistema, a planilha contém informações como:

| Campo | Descrição |
|---|---|
| ID do anúncio | Identificador do anúncio dentro da plataforma |
| Código interno | SKU ou código interno cadastrado pelo vendedor |
| Canal | Identificação do canal e/ou tipo do anúncio |
| Título | Título do produto anunciado |
| Preço | Valor identificado pelo extrator |
| Link | Endereço do anúncio |

> Em versões personalizadas do script, os nomes das colunas podem ser alterados.

---

## ⏰ Como agendar uma extração

O sistema também possui uma função de agendamento local.

### 1. Clique em

**⏰ Agendar Extração**

Será aberto um painel de configuração.

---

### 2. Escolha o horário

Informe o horário desejado para a execução.

Exemplo:

```text
08:00
```

---

### 3. Escolha os dias da semana

Marque um ou mais dias:

- Domingo
- Segunda
- Terça
- Quarta
- Quinta
- Sexta
- Sábado

---

### 4. Salve o agendamento

Clique em:

**Salvar**

O painel exibirá a próxima execução programada.

---

## ⚠️ Importante sobre o agendamento

O agendamento utiliza recursos do próprio navegador.

Para que a execução automática funcione corretamente:

- o navegador deve estar aberto;
- a página compatível com o script deve permanecer disponível;
- o usuário deve continuar autenticado;
- o Tampermonkey deve permanecer ativado;
- o computador não deve estar desligado no horário programado.

O agendamento não funciona como um serviço executado em servidor.

---

## ❌ Como cancelar um agendamento

Clique em:

**⏰ Extração Agendada**

e depois escolha:

**Cancelar agendamento**

A configuração armazenada será removida.

---

## 🔍 Como verificar se o script está funcionando

Se os botões do extrator aparecerem na página, o script foi carregado.

Caso eles não apareçam, verifique:

1. Se o Tampermonkey está instalado.
2. Se o script está ativado.
3. Se você está na página correta.
4. Se a página terminou de carregar.
5. Se o endereço acessado corresponde aos endereços configurados no bloco `@match`.
6. Se existe algum erro no console do navegador.

---

## 🛠️ Solução de problemas

### Os botões não aparecem

Atualize a página usando:

```text
Ctrl + F5
```

Depois confirme se o script está habilitado no Tampermonkey.

---

### O sistema encontrou 0 anúncios

Verifique se:

- você está logado;
- existem anúncios disponíveis na conta;
- a listagem terminou de carregar;
- filtros da plataforma não estão ocultando os anúncios;
- a estrutura da página não foi alterada pela plataforma.

---

### O arquivo XLSX não foi gerado

O sistema utiliza a biblioteca **SheetJS/XLSX** para criar a planilha.

Se houver erro no carregamento da biblioteca:

1. Abra o Tampermonkey.
2. Edite o script.
3. Salve novamente.
4. Atualize a página.
5. Execute uma nova extração.

---

### A extração parou antes da última página

Isso pode acontecer se:

- o botão de próxima página não for identificado;
- a página demorar demais para carregar;
- a plataforma alterar o HTML da listagem;
- a API utilizada pela página mudar;
- a sessão do usuário expirar.

Atualize a página e tente novamente.

---

## 🧪 Console de diagnóstico

Para analisar possíveis erros:

1. Pressione `F12`.
2. Abra a aba **Console**.
3. Execute novamente a extração.
4. Observe mensagens iniciadas pelo extrator ou mensagens de erro.

Essas informações são úteis para identificar mudanças na estrutura da plataforma.

---

## 🔄 Atualizações da plataforma

Plataformas de e-commerce alteram constantemente:

- HTML;
- APIs internas;
- componentes;
- URLs;
- paginação;
- nomes de campos.

Por esse motivo, o extrator pode precisar de manutenção quando a plataforma modificar sua estrutura.

---

## 🔐 Segurança e privacidade

O script é executado localmente no navegador por meio do Tampermonkey.

Recomendações:

- revise o código antes de instalar;
- não compartilhe cookies ou credenciais;
- não adicione senhas diretamente ao script;
- mantenha o Tampermonkey atualizado;
- utilize o extrator apenas em contas às quais você possui acesso autorizado.

---

## 📁 Estrutura sugerida do projeto

```text
Extrator-Financeiro-ML---Completo/
│
├── README.md
├── extrator-financeiro.user.js
└── docs/
```

O nome do arquivo principal pode variar conforme a organização do projeto.

---

## 🧩 Personalização

O script pode ser adaptado para alterar:

- nomes das colunas;
- nome do arquivo XLSX;
- nome da aba;
- campos coletados;
- regras de preço;
- URLs permitidas;
- seletores da página;
- lógica de paginação;
- canais;
- horários de execução.

Ao adaptar para outra plataforma, revise principalmente:

```javascript
// @match
```

e as funções responsáveis por:

- localizar anúncios;
- identificar IDs;
- localizar preços;
- obter links;
- navegar entre páginas;
- consultar APIs.

---

## ⚖️ Uso responsável

Utilize a ferramenta respeitando:

- os termos de uso da plataforma;
- as permissões da conta utilizada;
- políticas internas da empresa;
- legislação aplicável;
- limites técnicos da plataforma.

Este projeto automatiza a coleta de informações disponíveis para o usuário autenticado e pode deixar de funcionar caso a plataforma altere sua estrutura.

---

## 📌 Resumo rápido

```text
1. Instale o Tampermonkey.
2. Crie um novo UserScript.
3. Cole o código do extrator.
4. Salve e ative o script.
5. Entre na página de anúncios.
6. Clique em "Extrair Financeiro (XLSX)".
7. Aguarde a coleta.
8. Abra o arquivo Relatorio_Financeiro.xlsx.
```

**Extrator Financeiro ML — Completo**

Automação local via Tampermonkey para facilitar a coleta e exportação de informações de anúncios.
