# Manual 

Este manual fornece informações necessárias para permitir que um novo desenvolvedor configure o ambiente de desenvolvimento e realize o deploy da aplicação Achados & Perdidos.

## 1. Visão Geral da Aplicação

Achados & Perdidos é uma plataforma digital para registrar objetos achados e perdidos, facilitando a devolução ao dono. A aplicação é composta por vários subsistemas:
* **Frontend:** Interface de usuário construída com React e Vite;
* **Backend:** API principal construída com Java e Spring Boot;
* **Banco de Dados:** PostgreSQL para armazenamento de dados relacionais (usuários, itens, categorias, matches). O MongoDB também estará presente para armazenamento das mensagens dos chats;
* **API de Match:** API Python/Flask responsável por interagir e calcular a similaridade entre itens retornados pelo modelo de linguagem (LLM) via Ollama;
* **Ollama:** Aplicação responsável por rodar o modelo LLM localmente.

## 2. Diagrama de Implantação
<img width="1140" height="567" alt="image" src="https://github.com/user-attachments/assets/d8bac89c-d399-463f-98f1-92c4b85e0de4" />

O **Frontend** interage com o **Backend** via HTTP. Para persistência dos dados foi utilizado o PostgreSQL. O **Backend** também se comunica com a **API de Match** para encontrar correspondências entre itens. A **API de Match** utiliza o serviço **Ollama** para processamento de linguagem natural (cálculo de similaridade).



## 3. Modelo Lógico
<img width="1071" height="1081" alt="image" src="https://github.com/user-attachments/assets/9c0b5497-f8ba-4fe6-9c64-f10bb3414e05" />

## 4. Estruturação dos diretórios da aplicação

### Backend

O backend do Achados & Perdidos segue uma arquitetura em camadas comum em aplicações Spring Boot:

* **Controllers:** Contém classes que definem os endpoints da API REST. Elas recebem as requisições HTTP, delegam o processamento para os serviços e retornam as respostas;
* **Services:** Implementa a lógica de negócio da aplicação. As classes desta pasta orquestram as operações, acessam os repositórios e podem interagir com outros serviços;
* **Repositories:** Define as interfaces para interação com o banco de dados. Elas abstraem as operações de persistência de dados;
* **Domain:** Contém as entidades (modelos) que representam as tabelas do banco de dados e os enums utilizados pelos modelos;
* **DTO:** Define as classes usadas para transferir dados entre as camadas da aplicação como um todo, especialmente entre controllers e services, e na comunicação com o frontend;
* **Mappers:** Armazena classes responsáveis por converter Entidades em DTOs e vice-versa;
* **Config:** Armazena classes de configuração da aplicação, como segurança, WebClient, …;
* **Exception:** Define classes de exceção personalizadas e handlers globais para tratar erros específicos da aplicação.

### Frontend

O frontend do Achados & Perdidos utiliza um padrão de estrutura comum em projetos React modernos:

* **Pages:** Contém os componentes que apresentam as páginas completas da aplicação;
* **Components:** Armazena os componentes reutilizáveis da interface do usuário;
* **Store:** Contém os “stores” do Zustand para gerenciamento de estados globais;
* **Api:** Relacionado a configuração da instância Axios para realizar chamadas à API do backend;
* **Utils:** Utilitários diversos;
* **Validation:** Esquemas de validação Yup para formulários.

### API de Match

A API de Match do Achados & Perdidos possui uma estruturação simples e organizada:

* **Controllers:** Define os blueprints e rotas do Flask que recebem as requisições HTTP;
* **Services:** Contém toda a regra de negócio, no caso, o cálculo de similaridade utilizando o Ollama;
* **Utils:** Funções utilitárias;
* **/__init__.py:** Arquivo de inicialização do Flask, onde a aplicação é criada, o blueprint é registrado e a verificação da chave de API é configurada.

## 5. Configuração da Aplicação e Deploy

### Principais tecnologias:

* Docker;
* Git;
* Java Development Kit (JDK);
* Python 3.14;
* Ollama;
* NPM.

### Passos para execução da aplicação:

 #### I.	Clonar o repositório: `git clone git@github.com:maceloareas/AchadosPerdidos.git `
 #### II. Criar um arquivo .env na raiz do projeto, segue o exemplo:
```.env
DB_HOST=localhost
DB_NAME=achados-perdidos
DB_USER=achados-admin
DB_PORT=5432
DB_PASSWORD=senhaAchados

MONGO_USER=achados-perdidos-MONGO_USER
MONGO_PASSWORD=$2a$10$BNWc4Bg7nH7rhUJideryJO4x0KmsS.zmeo5A/Ue6TIdYjpvpBv4k2

SENHA=senhaachadosperdidos

SECRET=321cnog910dbjksap

MATCH_API_KEY=2c1f4c46b0a8d8cf4abc3be95bca89a7f76712f54de305d0c2e82b07b4f5c53d
```
#### III. Subir os containers do docker. Na raiz do projeto, abra o terminal e rode o comando `docker-compose up --build` 
Após rodar o comando, o docker vai começar a baixar as imagens configuradas do docker hub. O processo poder levar em torno de 8 - 10 minutos.

#### IV.	Após baixado as imagens, os containers vão começar a iniciar suas aplicações. Considere esperar mais um pouco até que isso aconteça. Verifique se algum log de erro foi gerado dentro dos containers.


