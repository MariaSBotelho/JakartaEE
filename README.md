# Resumo — Jakarta EE, EJB, JAX-RS, JMS e Transações

# Jakarta EE
Jakarta EE é a evolução do antigo Java EE.

É uma plataforma Java voltada para:
- aplicações corporativas;
- APIs;
- sistemas web;
- serviços distribuídos.

Ela fornece várias especificações prontas para facilitar o desenvolvimento.

---

# Servidor de Aplicação
Aplicações Jakarta EE precisam de um servidor de aplicação para funcionar.

Responsável por:
- executar a aplicação;
- gerenciar recursos;
- fornecer serviços da plataforma.

Exemplos:
- WildFly
- GlassFish
- Payara
- Tomcat (parcialmente)

---

# Infraestrutura em Aplicações Corporativas
Sistemas corporativos normalmente precisam de:
- transações;
- pool de conexões;
- filas;
- concorrência;
- segurança;
- gerenciamento de objetos.

O Jakarta EE abstrai essa infraestrutura para o desenvolvedor focar mais nas regras de negócio.

---

# EJB (Enterprise Java Beans)
EJB é uma especificação do Jakarta EE usada para componentes corporativos.

Objetivo:
- delegar responsabilidades ao servidor;
- facilitar desenvolvimento;
- aplicar inversão de controle.

O servidor passa a:
- criar objetos;
- gerenciar ciclo de vida;
- controlar transações;
- fornecer serviços automaticamente.

---

# Inversão de Controle (IoC)
A responsabilidade de criar e gerenciar objetos deixa de ser do desenvolvedor e passa para o container/servidor.

---

# @Stateless
Define um EJB sem estado.

Características:
- não mantém dados entre requisições;
- pode atender vários usuários;
- muito usado para regras de negócio.

---

# JPA com EJB
Quando usamos JPA com EJB:
- o servidor fornece automaticamente o EntityManager;
- não precisamos criar manualmente.

---

# DataSource
DataSource é a configuração da conexão com banco de dados no servidor.

Define:
- banco;
- usuário;
- senha;
- pool de conexões.

---

# Operações com Banco
Com JPA e EntityManager conseguimos:
- salvar;
- atualizar;
- remover;
- buscar dados.

---

# HTTP
HTTP é o protocolo usado para comunicação entre:
- cliente;
- servidor;
- APIs;
- aplicações web.

---

# JAX-RS
JAX-RS é a especificação Jakarta EE para criação de APIs REST.

Objetivo:
- abstrair complexidade do HTTP;
- facilitar criação de serviços web.

Permite definir:
- rotas;
- métodos HTTP;
- formato de dados;
- respostas.

---

# Recursos do JAX-RS

## Métodos HTTP
- GET
- POST
- PUT
- DELETE

---

## Produção e Consumo
Define formatos da API:
- JSON
- XML

---

## Status HTTP
Permite retornar:
- 200
- 201
- 404
- 500

---

# Agendamento com EJB

## @Schedule
Permite executar tarefas automaticamente em horários definidos.

Exemplo:
- processamento automático;
- rotinas agendadas;
- envio de relatórios.

---

# Concorrência
Precisamos analisar se múltiplas execuções simultâneas são permitidas.

---

# @Singleton
Define uma única instância compartilhada da classe em todo sistema.

Usado quando:
- não queremos múltiplas instâncias;
- precisamos controlar concorrência;
- compartilhamos estado global.

---

# JMS (Jakarta Message Service)
JMS é a especificação do Jakarta EE para troca de mensagens assíncronas.

Objetivo:
- desacoplar sistemas;
- processar mensagens em segundo plano.

---

# Comunicação Assíncrona
A aplicação envia mensagem sem esperar processamento imediato.

Vantagens:
- desempenho;
- desacoplamento;
- processamento paralelo.

---

# Fila JMS
Fila usada para armazenar mensagens até serem consumidas.

---

# Producer
Classe responsável por:
- enviar mensagens para fila.

---

# Consumer
Classe responsável por:
- consumir;
- processar mensagens da fila.

---

# Transações
Transações garantem integridade dos dados.

Exemplo:
- todas operações funcionam;
- ou tudo é desfeito.

---

# CMT (Container Managed Transaction)
O servidor controla automaticamente as transações.

Padrão do EJB.

---

# BMT (Bean Managed Transaction)
O desenvolvedor controla manualmente as transações.

---

# REQUIRED
Comportamento transacional padrão do EJB.

Se existir transação:
- reutiliza.

Se não existir:
- cria nova.

---

# NOT_SUPPORTED
Executa método sem transação.

---

# Objetivo Geral do Jakarta EE
Facilitar desenvolvimento corporativo fornecendo:
- persistência;
- APIs REST;
- mensageria;
- transações;
- agendamento;
- gerenciamento de objetos;
- infraestrutura pronta.

---
