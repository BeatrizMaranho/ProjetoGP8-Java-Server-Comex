# Projeto Integrador - 4° Semestre

# Mouss&Track - API Gateway & Logística Integrada 

Este projeto é uma plataforma de gestão para comércio exterior que utiliza uma arquitetura de microsserviços e um **API Gateway customizado**, desenvolvido em Java puro. O objetivo principal é centralizar documentos e automatizar a comunicação entre agentes de carga e clientes finais.

---

## 🛠️ Destaques da Engenharia (The "Hard Stuff")

Para este projeto, decidimos não delegar toda a infraestrutura ao Spring Boot a pedido de nosso orientador. Em vez disso, desenvolvemos um **Proxy Server (API Gateway)** nativo para gerenciar o tráfego da aplicação.

### 1. API Gateway / Proxy Reverso (Java Nativo)
Implementado utilizando `com.sun.net.httpserver`, o servidor atua como o ponto único de entrada da aplicação, gerenciando:
* **Roteamento Dinâmico:** Direcionamento de tráfego para o backend Spring Boot ou para o serviço de arquivos estáticos.
* **Custom Handlers:** Criação de `ProxyHandler` para interceptação e encaminhamento de requisições.
* **Gestão de Concorrência:** Implementação de um **Thread Pool** fixo (`Executors.newFixedThreadPool(8)`) para suportar múltiplas requisições simultâneas.
* **CORS Management:** Controle manual de headers de segurança (`Access-Control-Allow-Origin`) para permitir a comunicação entre domínios.

### 2. Manipulação de Protocolo HTTP
O projeto demonstra domínio sobre o ciclo de vida de uma requisição:
* **Header Forwarding:** Lógica para copiar e filtrar headers sensíveis (Host, Content-Length, Connection) entre o cliente e o backend.
* **Mocks e Fallbacks:** Implementação de respostas simuladas (Mock JSON) e tratamento de erro 502 (Bad Gateway) caso o serviço de destino esteja offline.
* **Status Codes:** Gerenciamento preciso de retornos (200 OK, 204 No Content para preflight, 404 Not Found e 502).

### 3. Backend (Spring Boot & JSON)
* Uso de **Jackson (ObjectMapper)** para serialização e desserialização eficiente de dados.
* Arquitetura limpa para processamento de regras de negócio de comércio exterior.

---

## 🏗️ Estrutura do Projeto

* `server.MainServer`: Ponto de entrada que configura as rotas e o pool de execução.
* `server.handler.ProxyHandler`: O "cérebro" do gateway, responsável pelo redirecionamento via `HttpClient`.
* `server.util.JsonUtil`: Abstração para manipulação de dados JSON.

## 🚀 Como Executar

1.  Clone o repositório.
2.  Configure a variável de ambiente `BACKEND_BASE` (padrão: `http://localhost:8080`).
3.  Execute o Maven para gerar o JAR: `mvn clean package`.
4.  Rode o servidor: `java -jar target/proxy-server-1.0.0.jar`.

---

## 👫 Autores
* **Ana Beatriz Maranho** (Eu)
* Eduardo Sanvido
* Juliana Prado
* Laura Nogueira Pereira
* Nando Balzaneli