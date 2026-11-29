# CloudFiles ☁️

**Projeto de Sistemas Distribuídos**

**Integrantes:** Monique da Silva Nascimento e Júlio Soares da Silva

## 1. Visão geral do projeto

O CloudFiles é uma aplicação que permite o armazenamento e o gerenciamento de arquivos utilizando serviços de computação em nuvem.

O frontend foi desenvolvido com **React** e **Vite**, sendo responsável pela interação com o usuário e pela comunicação com o backend.

Por meio da interface, é possível enviar arquivos, consultar os arquivos armazenados e realizar operações de gerenciamento.

## 2. Tecnologias utilizadas

| Tecnologia | Descrição |
|---|---|
| React | Biblioteca JavaScript utilizada para construção da interface. |
| Vite | Ferramenta utilizada para inicialização e execução do projeto. |
| JavaScript | Linguagem utilizada na implementação das funcionalidades. |
| CSS | Responsável pela estilização e responsividade da interface. |
| Fetch API | Utilizada para realizar requisições HTTP ao backend. |

## 3. Funcionalidades

O frontend disponibiliza as seguintes funcionalidades:

- **Envio de arquivos:** permite selecionar arquivos do computador ou arrastá-los para a área de envio.
- **Listagem de arquivos:** apresenta os arquivos armazenados na nuvem.
- **Visualização:** permite acessar os arquivos por meio dos links disponibilizados pelo backend.
- **Renomeação:** permite alterar o nome dos arquivos.
- **Exclusão:** permite remover arquivos armazenados.
- **Feedback visual:** apresenta mensagens de carregamento, sucesso e erro durante as operações.

## 4. Integração com o backend

O frontend realiza a comunicação com o backend por meio de requisições HTTP, utilizando a API REST do CloudFiles.

A URL base da API está configurada no serviço responsável pelas requisições:

```javascript
const API_URL = "http://3.141.192.172:8081/api/arquivos";
```

As operações disponíveis para a interface são:

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/arquivos` | Lista os arquivos armazenados. |
| POST | `/api/arquivos` | Envia um novo arquivo. |
| GET | `/api/arquivos/{id}` | Consulta um arquivo pelo identificador. |
| PUT | `/api/arquivos/{id}` | Renomeia um arquivo. |
| DELETE | `/api/arquivos/{id}` | Exclui um arquivo. |

**Importante:** para que as funcionalidades funcionem corretamente, o backend precisa estar em execução e acessível pelo frontend.

Quando frontend e backend são executados em origens diferentes, o backend deve permitir a origem do frontend por meio da configuração de CORS.

Para mais informações sobre os endpoints, validações e infraestrutura, consulte o README do backend. ``OBS: o link do repositório Backend está no final dessa descrição!``

## 5. Pré-requisitos

Antes de executar o projeto, é necessário ter instalado:

- Node.js (versão 20 ou superior).
- npm.
- Git.

## 6. Como executar o projeto

### 6.1. Clonar o repositório

```bash
git clone https://github.com/MoniqueeSilva/cloudfiles-frontend.git
```

### 6.2. Acessar a pasta do projeto

```bash
cd cloudfiles-frontend/cloudfiles
```

### 6.3. Instalar as dependências

```bash
npm install
```

### 6.4. Executar a aplicação

```bash
npm run dev
```

Após a inicialização, o Vite disponibilizará o endereço local da aplicação:

```text
http://localhost:5173
```

Acesse o endereço pelo navegador para utilizar o CloudFiles.

## 8. Objetivo acadêmico

O desenvolvimento do frontend faz parte do projeto CloudFiles, cujo objetivo é aplicar conceitos de Sistemas Distribuídos por meio da integração entre uma interface web, uma API REST e serviços de computação em nuvem.

A aplicação demonstra a comunicação entre diferentes componentes de um sistema e oferece ao usuário uma interface para interagir com os recursos disponibilizados pela infraestrutura.

## 9. Repositório relacionado

**CloudFiles — Backend**

[https://github.com/MoniqueeSilva/cloudfiles-backend](https://github.com/MoniqueeSilva/cloudfiles-backend)

Consulte a documentação do backend para conhecer seu funcionamento, endpoints, configurações e serviços AWS utilizados no projeto.
