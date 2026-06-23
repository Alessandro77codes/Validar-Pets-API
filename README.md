# 🚀 Hub Avançado de Automação de APIs com Postman & Newman CLI

Bem-vindo ao meu repositório centralizado de engenharia de QA focado em automação de testes de API Rest. Este projeto demonstra a aplicação prática de estratégias de testes modernos, validação robusta de ponta a ponta e a estruturação de relatórios executivos protegidos contra vazamento de dados confidenciais.

---

## 📁 Jornada do Projeto, Temas & Evidências Visuais

### 1. Início do Projeto Postman com CRUD
Configuração inicial do ambiente de testes estruturando uma Collection dedicada e limpa para organizar os fluxos de automação do ciclo de vida dos dados.

![Início do CRUD](inicio%20do%20projeto%20postan%20com%20crud%20.gif)
<img width="800" height="423" alt="inicio do projeto postan com crud  " src="https://github.com/user-attachments/assets/b8be6233-a057-4a77-a9fc-d366108cf4b7" />


---

### 2. Criando Dados com POST (Criar Novo Pet)
Inserção de novos registros na API usando payloads padronizados, validando respostas corretas do servidor e iniciando as bases de asserções da suíte.

![POST Criar Dado](criando%20da%20com%20post%20no%20postman.gif)


---<img width="800" height="402" alt="criando da com post no postman" src="https://github.com/user-attachments/assets/201358a7-d2d3-4410-89ac-ade601c510de" />


### 3. Trabalhando com Métodos de Leitura (GET Listagem)
Mapeamento e validação de requisições de consulta em lote (Filtros por Status), garantindo que a estrutura e o status da resposta retornem com sucesso.

![GET por Status](trabalhando%20com%20get%20no%20postmam.gif)
<img width="800" height="419" alt="trabalhando com get no postmam" src="https://github.com/user-attachments/assets/8bd86135-5e42-4801-8fb8-9e4d4f3c3965" />


---

### 4. Executando Consultas Isoladas (GET por ID)
Validação de integridade de dados e isolamento de escopo técnico, testando se a API retorna com precisão os dados exatos do registro dinâmico criado anteriormente.

![GET por ID Isolado](GET%20para%20buscar%20o%20pet%20de%20forma%20isolada%20.gif)

<img width="800" height="468" alt="GET para buscar o pet de forma isolada " src="https://github.com/user-attachments/assets/c9bc101c-4080-4615-8f11-5fba36e60b20" />

---

### 5. Atualização de Registros com o Método PUT
Submissão de alterações estruturais em registros existentes para validar a persistência correta das modificações e estabilidade da rota de edição.

![PUT Atualizar](PUT%20para%20atualizar%20um%20registro%20existentee.gif)


---<img width="800" height="507" alt="PUT para atualizar um registro existentee" src="https://github.com/user-attachments/assets/b8579a92-e22d-428f-a77f-910f03800bf5" />


### 6. Exclusão de Recursos (Deletando Dados)
Cenários específicos para validar o fluxo de remoção segura de registros, garantindo o isolamento da base e a limpeza pós-execução da suíte de testes.

![DELETE Deletar](deletando%20dados.gif)

<img width="800" height="507" alt="PUT para atualizar um registro existentee" src="https://github.com/user-attachments/assets/31ddaa66-ef09-43d7-ab57-f7d48db0fdb5" />

---

### 7. Encadeamento de Requests e Massa de Dados Dinâmica
Implementação de engenharia de dados dinâmica através do uso de variáveis globais e de ambiente (`pm.environment.set`). O fluxo captura IDs gerados em tempo de execução pelas requisições de criação para alimentar organicamente os próximos testes.

![Encadeamento Dinâmico](Encadeamento%20de%20Requests%20e%20Massa%20de%20Dados%20D.gif)


---<img width="800" height="507" alt="PUT para atualizar um registro existentee" src="https://github.com/user-attachments/assets/1ed5659c-82ed-44be-9480-6cfcf12fe087" />


### 8. Testes Inteligentes de Contrato e Massa de Dados Avançada
Validação estrutural minuciosa de tipos (JSON Schema) para garantir a integridade dos contratos de software, blindando a aplicação contra alterações inesperadas de layout no back-end.

![Testes de Contrato](Testes%20Inteligentes%20de%20Contrato%20e%20Massa%20d.gif)

<img width="800" height="453" alt="Testes Inteligentes de Contrato e Massa de Dados " src="https://github.com/user-attachments/assets/b272ca31-99c3-4142-8dfc-35a3323c72b7" />

---

### 9. Fazendo Upload de Arquivos via API
Cenário avançado que simula o comportamento de envio de imagens e anexos em formato binário (`multipart/form-data`) para o servidor.

![Upload de Arquivos](fazendo%20uploud%20de%20arquivo.gif)

<img width="800" height="466" alt="fazendo uploud de arquivo" src="https://github.com/user-attachments/assets/29e0d49e-812f-43ad-a87f-9b029b66b3be" />

---

### 10. Execução Nativa via Linha de Comando (Newman CLI)
Migração da suíte de testes do ambiente gráfico para execução otimizada via terminal pelo **Newman CLI**, preparando o ecossistema para futuras integrações CI/CD.

![Newman CLI](Automacao%20de%20API%20de%20Ponta%20a%20Ponta%20co.gif)


<img width="800" height="530" alt="Automação de API de Ponta a Ponta com Newman (CLI)" src="https://github.com/user-attachments/assets/555f78e4-a219-4f4e-8d78-bd3ff4b523ff" />

---

### 11. Dashboards Avançados em HTML com Newman (htmlextra)
Geração de painéis visuais interativos e relatórios completos utilizando a extensão `htmlextra`. O comando bloqueia o vazamento de tokens de autenticação `Authorization` e payloads confidenciais do documento compartilhado.

![Relatório HTML Newman](Como%20Gerar%20Relatorios%20Visuais%20em%20HTML%20.gif)

<img width="800" height="545" alt="Como Gerar Relatórios Visuais em HTML com Newman C" src="https://github.com/user-attachments/assets/2819c3c7-878e-441f-8543-4d427a055c07" />

---

## 🧠 Engenharia de QA — Guia Definitivo de Status Codes HTTP

Compreender e validar as respostas do servidor é uma das disciplinas mais críticas de um Analista de Testes. Mapeamos toda a arquitetura de códigos do projeto neste painel instrutivo:

![Guia de Status Codes](status%20code.png)

---

## 🛠️ Como Executar Este Projeto Localmente

1. Prepare o seu ambiente global do Node.js rodando o instalador das dependências do Newman:
```bash
   npm install -g newman newman-reporter-htmlextra
