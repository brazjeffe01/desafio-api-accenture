# Desafio Técnico Accenture — QA Automation (API)

![Bruno](https://img.shields.io/badge/Bruno-API_Testing-F4AA41)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![API](https://img.shields.io/badge/API-REST-009688)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)

## 1. Sobre o projeto

Este projeto foi desenvolvido como parte do desafio técnico de QA Automation da Accenture, como parte do processo seletivo para a oportunidade de Analista de Automação de Testes | QA, e com o objetivo de demonstrar conhecimentos em automação de testes de API REST, utilizando a API Book Store da aplicação [DemoQA](https://demoqa.com/).

A automação foi desenvolvida utilizando o Bruno, contemplando requisições HTTP, autenticação, autorização, gerenciamento de dados dinâmicos e validação das respostas da API.

A documentação dos endpoints utilizados está disponível através do [Swagger da DemoQA](https://demoqa.com/swagger/).

## 2. Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Bruno | Criação e organização das requisições e testes de API |
| Bruno CLI | Execução automatizada dos testes via terminal |
| JavaScript | Implementação de scripts e validações |
| JSON | Formato dos dados utilizados nas requisições e respostas |
| Node.js | Ambiente de execução |
| npm | Gerenciamento de dependências |
| Git e GitHub | Controle de versão |

## 3. Cobertura de testes

A collection foi estruturada para contemplar o fluxo de utilização da API Book Store, desde a criação e autenticação de um usuário até a associação e consulta dos livros vinculados à sua conta.

| Etapa | Funcionalidade |
|---|---|
| 1 | Criação de um novo usuário |
| 2 | Geração do token de autenticação |
| 3 | Validação da autorização do usuário |
| 4 | Consulta dos livros disponíveis |
| 5 | Associação de dois livros à conta do usuário |
| 6 | Consulta dos detalhes do usuário e validação dos livros associados |

### Fluxo de execução

```text
Criação do usuário
        |
        v
Geração do token
        |
        v
Validação da autorização
        |
        v
Consulta dos livros disponíveis
        |
        v
Associação dos livros ao usuário
        |
        v
Validação dos dados do usuário
```

Os dados retornados pelas requisições são utilizados nas etapas seguintes, permitindo a execução contínua do fluxo sem a necessidade de preenchimento manual dos identificadores gerados pela API.

## 4. Estrutura do projeto

```text
desafio-api-accenture/
├── Book Store/
│   ├── opencollection.yml
│   └── ... (pastas e arquivos de requisições)
├── .gitignore
├── package.json
└── README.md
```

### Responsabilidades

- **Book Store:** collection contendo as requisições, scripts e validações automatizadas.
- **opencollection.yml:** arquivo de configuração da collection do Bruno.
- **.env:** armazenamento local das variáveis utilizadas durante a execução.
- **package.json:** gerenciamento das dependências e scripts de execução.
- **package-lock.json:** registro das versões das dependências utilizadas.
- **.gitignore:** definição dos arquivos que não devem ser versionados.

## 5. Pré-requisitos

Antes de executar o projeto, certifique-se de possuir:

- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org/) — versão LTS compatível
- npm

A instalação do [Bruno Desktop](https://www.usebruno.com/downloads) é opcional, sendo necessária apenas caso deseje visualizar e executar as requisições através da interface gráfica.

Não é necessário instalar o Bruno CLI globalmente, pois ele está declarado como dependência de desenvolvimento do projeto.

## 6. Instalação e configuração

### 6.1. Clonar o repositório

```bash
git clone https://github.com/brazjeffe01/desafio-api-accenture.git
```

### 6.2. Acessar o diretório do projeto

```bash
cd desafio-api-accenture
```

### 6.3. Instalar as dependências

```bash
npm install
```

### 6.4. Configurar as variáveis de ambiente

Crie um arquivo `.env` dentro do diretório `Book Store`, contendo as variáveis necessárias para a execução das requisições.

Exemplo de configuração da URL base:

```dotenv
url=https://demoqa.com
```

Preencha também as demais variáveis exigidas pela collection, utilizando exclusivamente dados destinados ao ambiente de testes.

O arquivo `.env` não é versionado no repositório, evitando a exposição de informações sensíveis.

As variáveis são referenciadas nas requisições através dos recursos disponibilizados pelo Bruno, permitindo centralizar as configurações utilizadas durante os testes.

## 7. Execução dos testes

### Executar a collection completa

Na raiz do repositório, execute:

```bash
npm test
```

Ou:

```bash
npm run test:api
```

O Bruno CLI executará as requisições da collection e apresentará no terminal um resumo contendo os resultados das requisições, testes e assertions.

### Executar diretamente pelo Bruno CLI

Também é possível acessar o diretório da collection:

```bash
cd "Book Store"
```

E executar:

```bash
npx bru run
```

Recomenda-se executar a collection completa, respeitando a sequência das requisições, uma vez que determinadas etapas utilizam dados gerados pelas requisições anteriores.

### Executar através da interface gráfica

1. Abra o Bruno Desktop.
2. Selecione a opção de abertura de uma collection existente.
3. Selecione o diretório `Book Store`.
4. Configure as variáveis necessárias.
5. Execute a collection através do Collection Runner.

## 8. Relatório de execução

Além dos resultados apresentados diretamente no terminal, é possível gerar um relatório HTML utilizando o Bruno CLI.

Para executar os testes e gerar o relatório:

```bash
npm run test:api:report
```

O relatório será disponibilizado no seguinte caminho:

```text
Book Store/report.html
```

O arquivo pode ser aberto diretamente em um navegador.

No Windows, utilizando o PowerShell:

```powershell
Invoke-Item ".\Book Store\report.html"
```

No Linux:

```bash
xdg-open "Book Store/report.html"
```

O relatório permite consultar os resultados das requisições e validações realizadas durante a execução da collection.

## 9. Estratégias de automação e boas práticas

Durante o desenvolvimento do projeto, foram utilizadas estratégias voltadas à organização, manutenção e reutilização dos testes.

### Organização das requisições

As requisições foram organizadas em pastas conforme suas respectivas funcionalidades, facilitando a identificação e manutenção dos testes.

### Encadeamento de requisições

Informações retornadas pela API são armazenadas em variáveis e reutilizadas nas etapas seguintes do fluxo.

Essa estratégia permite utilizar dados como:

- Identificadores de usuários.
- Tokens de autenticação.
- Identificadores dos livros disponíveis.

### Manipulação dinâmica de dados

Os dados retornados pela consulta de livros podem ser armazenados em arrays e utilizados nas requisições posteriores, evitando a dependência exclusiva de identificadores fixos.

### Validação das respostas

A utilização de testes e assertions permite verificar os resultados retornados pela API, incluindo códigos de status HTTP e informações presentes no corpo das respostas.

### Gerenciamento de dependências

O Bruno CLI foi configurado como dependência de desenvolvimento do projeto, permitindo a instalação e execução dos testes sem depender de ferramentas instaladas globalmente.

### Gerenciamento de variáveis

As configurações locais são separadas da implementação das requisições, utilizando variáveis de ambiente e evitando o armazenamento de informações sensíveis no controle de versão.

## 10. Informações adicionais

A execução dos testes depende da disponibilidade da API pública da DemoQA.

Por se tratar de uma aplicação externa destinada à prática de testes, eventuais alterações em suas regras, dados ou disponibilidade podem impactar os resultados das execuções.

Os testes de API e os testes automatizados de Frontend foram organizados em repositórios independentes, considerando suas diferentes tecnologias, dependências e abordagens de automação.

O projeto complementar de testes E2E está disponível em:

[Desafio Técnico Accenture — Frontend](https://github.com/brazjeffe01/desafio-frontend-accenture)

## 11. Autor

**Jefferson Braz**

Analista de Testes / QA

- [GitHub](https://github.com/brazjeffe01)
- [LinkedIn](https://www.linkedin.com/in/brazjeffe01/)
