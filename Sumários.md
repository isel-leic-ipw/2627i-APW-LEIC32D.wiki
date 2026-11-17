# Apresentação (8-9-2026)

- Apresentação da disciplina Introdução à Programação na Web - IPW
- Modo de funcionamento da UC
- Moodle
  - Informação institucional  
  - Divulgação de Mensagens
  - Publicação de notas
- Regras de avaliação
- Bibliografia

---

# Git, GitHub (10-9-2026)

- Comandos - init, status, add, commit, push, pull 
- Introdução ao Javascript e ao Node.js

---

# Enquadramento da UC de APW. Linguagem JavaScript (15-9-2026)

- World Wide Web (WWW)
  - História
  - Arquitetura
    - Cliente (*browser*)
    - Servidor de hipertexto
    - Protocolo de interação entre cliente e servidor (*Hypertext Transfer Protocol*)

- Arquitetura Cliente <=> Servidor
- Distinção entre tecnologias Web de cliente (browser) e servidor.
  - Cliente: HTML, CSS, JavaScript
  - Servidor: **Node.js**, PHP, Java, .NET, C/C++, etc.
- Evolução histórica de IPW e crescendo da importância do Javascript. 
- Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objetivo inicial de uma linguagem de scripting para o browser, até à versão EcmaScript 6

- Análise das características da linguagem de programação Javascript:

- Scopes:
  - `let` e `const` – variáveis que **NÃO** podem ser usadas fora do bloco em que foram declaradas. _Temporal Dead Zone_
  - `var` - scope da função onde é declarada. Recomendação de **NÃO** usar.
- Sistema de tipos EcmaScript edição 6: `Object` e **Primitivos** (todos os outros que não são `Object`)
- Tipos Primitivos: `Undefined`, `Null`, `Boolean`, `Number`, `String`.
- operador `typeof` 
- Objetos
  - Um **objeto** em JavaScript é um contentor de pares nome-valor!
  - **Objeto Literal**: `{ prop1: valor1, prop: valor2, …}`
  - **propriedades** são membros de um objeto que armazenam valores.
  - Uma propriedade que armazena uma função é um **método**
  - 2 sintaxes para acesso a propriedades:
    - *Dot notation*: - `obj.propName`
      - Apenas pode ser usada para acesso a propriedades com nomes que são identificadores válidos
    - *Subscript notation*
      - Aceder a uma **propriedade** com nome dado por uma expressão: `obj[exp]`
      - Pode ser usada para acesso a propriedades cujo nome não é um identificador válido
      - Chamar um método com nome dado por uma expressão: `obj[exp]()`
  - Introspeção sobre objetos em Javascript  :
    - Enumeração sobre nomes das propriedades  de um objeto – `for(let key in objRef)`
- Arrays
  - Arrays literais: [“elem1”, , “elem2”] -- a posição 1 fica com o elemento undefined
  - Não são tipificados, logo são heterogéneos.
  - Os elementos são obtidos por uma chave numérica, ou em string, tal como para as outras propriedades
  - A principal diferença para os objetos é que têm uma propriedade length.
---
## Recursos

[Eloquent Javascript - Capitulo 1](https://eloquentjavascript.net/01_values.html)

[Eloquent Javascript - Capitulo 2](https://eloquentjavascript.net/02_program_structure.html)

[Eloquent Javascript - Capitulo 4](https://eloquentjavascript.net/04_data.html)


# Linguagem JavaScript: Funções
---

- As funções são declaradas como literais que criam um valor função. 2 formas (existe uma 3ª forma):
  - função sem nome - definição de função - e.g. `function () {}` (função anónima)
  - função com nome - declaração de função - e.g. `function foo()` {}
- Uma função tem uma propriedade `name` que guarda o nome declarado na função.
- Funções anónimas têm a propriedade `name` igual a _string_ vazia (`""`).
- O número de argumentos, não tem que coincidir com o número de parâmetros
- _Arrow Functions_
- *Closure* de uma função:
  - Criado um novo por cada invocação da função
  - Pode ter um tempo de vida superior à execução dessa chamada à função, se ficarem acessíveis funções criadas nessa chamada

---

## Recursos

[Eloquent Javascript - Capitulo 3](https://eloquentjavascript.net/03_functions.html)

---

# Javascript : Aula prática (17-9-2026)

# Node.js: Introdução (24-9-2026)

- Node.js:  Google's **V8 JavaScript engine** + **event loop** + **low-level I/O API**;

- Node Package Manager (`npm`)
  - É constituído por 3 componentes:
    - [website](https://npmjs.com/)
    - [Command Line Interface (CLI)](https://docs.npmjs.com/cli/npm)
    - [Registry](https://docs.npmjs.com/misc/registry)
  - npm CLI
    - `npm init` -y - Cria um ficheiro package.json

- ECMAScript Modules
   - "type": "module" no ficheiro package.json

---
- Testes unitários com a framework Mocha
   - `npm install mocha chai --save-dev` - instala `mocha` e `chai` como dependência de desenvolvimento.
  - Executar testes
     - "scripts": { "test": "mocha"} no ficheiro package.json
     - npm run test
---

# Node.js: Modelo assíncrono (24-9-2026)

- **Event Loop** para executar **operações** (na forma de **callbacks**) quando um **evento** ocorre.
- _Felix Geisendörfer_: “everything runs in parallel except your code.”
- Os **callbacks NÃO são interrompidos por outros callbacks**, nem correm em paralelo com outros callbacks.
- Do ponto de vista da linguagem JavaScript o Node.js oferece um ambiente _single-threaded_.
- Todas as operações de I/O do Node.js podem ser executadas em paralelo e.g. ler ficheiros; pedidos HTTP,….
- As operações de I/O usam técnicas **non-blocking**.

Distinção entre os modelos:

- single-threaded com IO bloqueante
- _multi-threaded_
- single-threaded com IO não-bloqueante assíncrono

Distinção entre modelo de chamada **síncrono** versus **assíncrono**.

- Esquematização num diagrama de sequência que evidencia a diferença entre o modelo de chamada síncrono vs assíncrono.
- Exemplo de bloqueio da thread principal Node.js
- _callback_ `(err, data) => {...}`

- Modelos assíncronos:
  1. _callback_ `(err, data) => {...}` -- `err` e `data` traduzem os 2 casos de _sucesso_ ou _falha_.
  2. `Promise` é um objecto que encapsula os dois possíveis resultados: _sucesso_ ou _falha_
  3. `async` / `await` -- semelhante ao idioma síncrono.

- Uma `Promise` pode:
  - adicionar um callback a cada caso através de `.then()` ou `.catch()`
  - ter um dos 3 estados: `pending`, `fulfilled `, ou  `rejected`

- Exemplo de leitura dum ficheiro
  - Modo assíncrono com callback
  - Modo assíncrono com `Promise

**Recursos**
 - [Mocha](https://mochajs.org)
 - [Chai](https://www.chaijs.com)
 - [Eloquent Javascript - Capitulo 11](https://eloquentjavascript.net/11_async.html)


# Linguagem JavaScript: Funções Continuação (29-9-2026)

- Higher-Order Functions

- Função Construtora - Chamada realizada com o operador prefixo `new`
  - O operador `new` altera o significado do `this` que refere o objecto criado;
  - O construtor retorna implicitamente o novo objecto (`this`) a não ser que haja retorno explícito;

- 4 formas de chamar uma função:
  1. Como uma função -- this igual ao objeto global ou `undefined` (se em modo `strict`)
  2. Como um método -- this igual ao target e.g. `target.methodName()`
  3. Como construtor -- this igual ao objeto criado e.g. `new funcName()`
  4. com apply() ou call()

- Modo `strict`

---

**Recursos**

- [Eloquent Javascript - Capitulo 3](https://eloquentjavascript.net/03_functions.html)
- [Eloquent Javascript - Capitulo 5](https://eloquentjavascript.net/05_higher_order.html)
- [strict mode](http://devdocs.io/javascript/strict_mode)


# Linguagem JavaScript: Funções Continuação (1-10-2026)

- Revisão da aula anterior
- Pedidos HTTP GET usando Promises   

# URIs e Protocolo HTTP (6-10-2025)

- URI (Uniform Resource Identifier) - Identificador único de um recurso
  - URN (Uniform Resource Name) - Identifica o recurso por nome
  - URL ( Uniform Resource Locator) - Identifica o recurso indicando a forma de acesso e a sua localização

- URL
  - Sintaxe:

  ``` url

  URL = scheme:[//[userinfo@]host[:port]]path[?query][#fragment]

  ```

---

- HTTP (_Hypertext Transfer Protocol_)
  - Características do HTTP:
    - nível aplicacional
    - **_stateless_**
    - pedido-resposta
    - o protocolo subjacente deve suportar entrega fiável – e.g. TCP.

- Demonstração de pedidos GET e resposta HTTP;

- Gamas de códigos de estado HTTP:
  - 1xx - Resposta informativa
    - Mais relevantes: 100
  - 2xx - Sucesso
    - Mais relevantes: 200 e 201
  - 3xx - Redirecionamento
    - Mais relevantes: 301 e 302
  - 4xx - Erro de cliente
    - Mais relevantes: 400, 403 e 404
  - 500 - Erro no servidor
    - 500, 502 e 504


# Node.js - Modelo Assíncrono (8-10-2026)
  - `async` / `await` - semelhante ao idioma síncrono.

# Node.js -Modelo Assíncrono (13-10-2026)

- Promise.resolve() e Promise.reject()
- Fetch override
- Função construtora de Promise


# Módulo Express  (15-10-2026)

- Utilização do módulo 'express' para implementação de um servidor HTTP

- Módulo Express:
  - Módulo que disponibiliza uma *framework web* robusta e extensível
  - _Routing_
    - Determina como a aplicação responde a um pedido para um _endpoint_
    - Registo de rotas/_endpoints_
      - Método HTTP
      - _path_
      - _handler_ - função que é invocada quando há um pedido para a rota registada
 
  - Passagem de parâmetros/dados por:
    - _route parameters_
    - query-string
    - corpo do pedido

  - Acesso ao corpo do pedido HTTP `req.body`
    - É necessário um _middleware_ para cada `content-type`
    - _Built-in middlewares_
      - `express.static` - serve conteúdos estático
      - `express.json` - _parsing_ de _payloads_ JSON
      - `express.urlencoded` - _parsing_ de _URL-encoded payloads_
    - Para outros *content types* são necessários *middlewares* externos

**Recursos**

- [Express](https://expressjs.com)





# World Wide Web, URIs, Protocolo HTTP (Continuação) (20-10-2026)

- _World Wide Web_
  - Perspetiva Histórica
  - Princípios da _World Wide Web_
    - Identificação - URI
    - Interação - HTTP
    - Formatos - HTML, Json, Texto, etc.

- Revisão sobre URIs

- HTTP (_Hypertext Transfer Protocol_)
  - Características do HTTP:
    - nível aplicacional
    - **_stateless_**
    - pedido-resposta
    - o protocolo subjacente deve suportar entrega fiável – e.g. TCP.
  - Sintaxe de um pedido HTTP:
    `<Request Line>\r\n`
    `[<HeaderFields>\r\n]+`
    `\r\n`
    - `Request Line: <RequestMethod> <Uri> <HttpVersion>`
      - RequestMethod: 'GET´| ´POST` | `PUT` | `DELETE`, ...
      - Uri: Uri absoluto para o recurso ou apenas a componente da _path_ e seguintes
      - HTTP/1.1
    - HeaderFields: Pares `<Name>: <Value>`
      - Headers pedido: _Host_, _Accept_, Cookie, etc
      - Headers resposta: _Server_, _Set-Cookie_, _Cache-Control_
      - Headers entidade (podem ser usados nos pedidos e respostas): _Content-Type_, _Content-Length_, _Content_Encoding_
    - Corpo da pedido (aka. *body* or *payload*), caso exista

- Sintaxe de uma resposta HTTP:
  - `Response Line: <HttpVersion> <StatusCode> <StatusMessage>`
  - `[<HeaderFields>\r\n]+`
  - Corpo da resposta (aka. *body* or *payload*), caso exista

- Pedidos e resposta HTTP via _telnet_:
  
``` http
    > set crlf
    > open www.isel.pt 80
    > uma vez crlf 
    > GET / HTTP/1.1
    > Host: www.isel.pt
    > duas vezes crlf

    HTTP/1.1 303 See Other
    Content-Type: text/html; charset=UTF-8
    Location: https://www.isel.pt/
    Server: Microsoft-IIS/8.5
    Date: Mon, 01 Nov 2021 17:48:58 GMT
    Content-Length: 143

    <head><title>Document Moved</title></head>
    <body><h1>Object Moved</h1>This document may be found <a HREF="https://www.isel.pt/">here</a></body>
```

- Demonstração de pedidos e resposta HTTP _browser_ e Rest Client;

- Métodos HTTP 
  - GET 
  - PUT 
  - DELETE 
  - POST 

- Classificação dos métodos HTTP:

|Método   | Seguro   | Idempotente  |
|---------|----------|--------------|
| GET     |    v     |   v          | 
| PUT     |          |   v          |
| DELETE  |          |   v          |
| POST    |          |              |

- Seguro

  _Request methods are considered “safe” if their defined semantics are essentially read-only; i.e., the client does not request, and does not expect, any state change on the origin server as a result of applying a safe method to a target resource._

- Idempotente

  _A request method is considered “idempotent” if the intended effect on the server of multiple identical requests with that method is the same as the effect for a single such request._

- Headers
  - Accept
  - Content-type - text/html, text/plain, application/json, application/x-www-form-urlencoded, etc.
  - Content-Length
  - Authorizaton
  - etc.
---

**Recursos**

- [Information Management: A Proposal](https://www.w3.org/History/1989/proposal.html)
- [Architecture of the World Wide Web, Volume One](https://www.w3.org/TR/webarch/)
- [URI Schemes @ IANA](https://www.iana.org/assignments/uri-schemes/uri-schemes.xhtml)
- [HTTP Status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)

# Desenho e implementação duma Web API (22/26-10-2025)

- Desenho e documentação duma Web API para gestão de listas de compras
- Swagger
- Divisão nos módulos
  - server.js
  - lists-webapi.js
  - lists-services.js
  - lists-data-mem.js
- Implementação em memória - lists-data-mem.js

# Continuação da implementação da Web API( 3-11-2025)
  - Introdução de utilizadores
  - Token Authentication

# Continuação da implementação da Web API (5-11-2025)
  - Tratamento de erros

# Linguagem HTML (10-11-2025)

- _Hypertext Markup Language (HTML)_
  - Define a estrutura e significado (semântica) dos documentos
  - Elementos, marcas (_Tags_) e Atributos
  - Nós de texto
  - Estrutura base de um Documento HTML:
    - `<!DOCTYPE html>`
    - `<html>`
    - `<body>`
    - `<head>`
    - `<meta charset="utf-8">`
  - _self-closing elements_: `<img>`, `<br>`, `<hr>`, etc
  - Elementos sem qualquer significado semântico. Apenas servem como contentores para aplicar estilo : `<div>` e `<span>`
  - Criação de _hyperlinks_: `<a href="http://shayhowe.com">Shay</a>`

- Implementação do módulo lists-web-site.js (1ªversão sem handlebars)

# Handlebars (12-11-2025)

- npm install hbs
- Handlebars templates
  - `view`
  - `model` 
  - Instruções de controlo de fluxo na _view handlebars_ : 
    - `{{#each property-array}} … {{/each}}`
    - `{{#if }} ...{{else }}`
  - Integração com Express - ver módulo server.js

- Implementação do módulo lists-web-site.js (2ª versão com handlebars)

**Recursos**

[Handlebars](https://github.com/pillarjs/hbs)

   
#  Injeção de dependências (17-11-2025)
- Implementação módulo lista-data-elastic.js  

#  Aula prática (19-11-2025)

<!--
# Linguagem HTML (10-11-2025)

- _Hypertext Markup Language (HTML)_
  - Define a estrutura e significado (semântica) dos documentos
  - Elementos, marcas (_Tags_) e Atributos
  - Nós de texto
  - Estrutura base de um Documento HTML:
    - `<!DOCTYPE html>`
    - `<html>`
    - `<body>`
    - `<head>`
    - `<meta charset="utf-8">`
  - _self-closing elements_: `<img>`, `<br>`, `<hr>`, etc
  - Elementos sem qualquer significado semântico. Apenas servem como contentores para aplicar estilo : `<div>` e `<span>`
  - Criação de _hyperlinks_: `<a href="http://shayhowe.com">Shay</a>`

- Implementação do módulo tasks-web-ui.js

# Handlebars (12-11-2025)

- npm install hbs
- Handlebars templates
  - `view`
  - `model` 
  - Instruções de controlo de fluxo na _view handlebars_ : 
    - `{{#each property-array}} … {{/each}}`
    - `{{#if }} ...{{else }}`
  - Integração com Express - ver módulo server.js

- Implementação do módulo tasks-web-ui.js

**Recursos**

[Handlebars](https://github.com/pillarjs/hbs)

# Aula prática (17-11-2


<!--
# Módulo Express e Promises (08-10-2025)

- Promises - Promise.all 

- Utilização do módulo 'express' para implementação de um servidor HTTP

- Módulo Express:
  - Módulo que disponibiliza uma *framework web* robusta e extensível
  - _Routing_
    - Determina como a aplicação responde a um pedido para um _endpoint_
    - Registo de rotas/_endpoints_
      - Método HTTP
      - _path_
      - _handler_ - função que é invocada quando há um pedido para a rota registada
 
  - Passagem de parâmetros/dados por:
    - _route parameters_
    - query-string
    - corpo do pedido

  - Acesso ao corpo do pedido HTTP `req.body`
    - É necessário um _middleware_ para cada `content-type`
    - _Built-in middlewares_
      - `express.static` - serve conteúdos estático
      - `express.json` - _parsing_ de _payloads_ JSON
      - `express.urlencoded` - _parsing_ de _URL-encoded payloads_
    - Para outros *content types* são necessários *middlewares* externos

**Recursos**

- [Express](https://expressjs.com)

# Módulo Express(continuação) e Promises(13-10-2025)

- Função construtora Promise
- Exercícios

# ElasticSearch e Revisões sobre Promises (15-10-2025) 

- ElasticSearch - _schema-free_ + RESTful + NoSQL
- ElasticSearch - Armazena e indexa documentos JSON via HTTP
- _run_: `> elasticsearch`
- RESTFull API
- Elastic - Recursos = Documentos JSON
- Documentos JSON URI = `elastic host``/``indice``/``type`
   - `curl http://localhost:9200/_cat/indices` -- listar índices
   - `curl http://localhost:9200/_all` -- detalhes de todos os índice
   - `curl http://localhost:9200/books` -- detalhes de um índice, e.g. `books`
   - `curl http://localhost:9200/books/_search` -- listar documentos de um índice, e.g. `books`
   - `curl http://localhost:9200/books/_doc/b01` -- detalhes de um documento com `_id` = `b01`
- Manipular: 
  - `curl -X PUT http://localhost:9200/books` -- Criar um índice, e.g. `books`
  - `curl -X DELETE http://localhost:9200/books` -- Apagar índice
  - `curl -X DELETE http://localhost:9200/books/_doc/b01` -- Apagar o documento com `_id` = `b01`
  - `curl -X POST` versus `PUT` para criar um documento.

```curl
> curl -X PUT --data '{ "name" : "Filipe" }' -H "Content-Type: application/json" http://localhost:9200/books/_doc/b01
> curl -X POST --data '{ "name" : "Joao" }' -H "Content-Type: application/json" http://localhost:9200/books/_doc
```
---

**Recursos**

- [Getting started with Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html)

# Express Middlewares (20-10-2025)

- Exercicio 5 
- _Middlewares_
    - São funções que têm acesso ao objeto `Request` (`req`) e `Response` (`res`) e a função `next`, no cíclo de atendimento de um pedido HTTP.
    - função com o descritor `(req, resp, next) => void`
    - Podem realizar as seguintes tarefas:
      - Executar código
      - Alterar os objetos `Request` e `Response`
      - Terminar o pedido (enviando a resposta)
      - Invocar o _middleware_ seguinte


# Desenho e implementação duma Web API (22-10-2025)

- Desenho e documentação duma Web API para gestão de listas de compras
- Swagger
- Divisão nos módulos
  - server.js
  - lists-webapi.js
  - lists-services.js
  - lists-data-mem.js
- Implementação em memória - tasks-data-mem.js


# Aula prática (27-10-2025)

# Continuação da implementação da Web API( 29-10-2025)
  - Introdução de utilizadores
  - Token Authentication

# Continuação da implementação da Web API (3-11-2025)
  - Tratamento de erros
   
#  Aula prática para o trabalho (5-11-2025)

# Linguagem HTML (10-11-2025)

- _Hypertext Markup Language (HTML)_
  - Define a estrutura e significado (semântica) dos documentos
  - Elementos, marcas (_Tags_) e Atributos
  - Nós de texto
  - Estrutura base de um Documento HTML:
    - `<!DOCTYPE html>`
    - `<html>`
    - `<body>`
    - `<head>`
    - `<meta charset="utf-8">`
  - _self-closing elements_: `<img>`, `<br>`, `<hr>`, etc
  - Elementos sem qualquer significado semântico. Apenas servem como contentores para aplicar estilo : `<div>` e `<span>`
  - Criação de _hyperlinks_: `<a href="http://shayhowe.com">Shay</a>`

- Implementação do módulo tasks-web-ui.js

# Handlebars (12-11-2025)

- npm install hbs
- Handlebars templates
  - `view`
  - `model` 
  - Instruções de controlo de fluxo na _view handlebars_ : 
    - `{{#each property-array}} … {{/each}}`
    - `{{#if }} ...{{else }}`
  - Integração com Express - ver módulo server.js

- Implementação do módulo tasks-web-ui.js

**Recursos**

[Handlebars](https://github.com/pillarjs/hbs)

# Aula prática (17-11-2025)

# HTML Forms (19-11-2025)

- HTML Forms
 - Content-Type: application/x-www-form-urlencoded
 - `express.urlencoded` middleware 
 - Post/Redirect/Get - ver tasks-web-ui.js
 

# Tasks - ElasticSearch (24-11-2025)

- Revisão ElasticSearch
- tasks-api.test.js


# Cascading Style Sheets (26-11-2025)

- `express.static` - serve conteúdos estático
- _Cascading Style Sheets (CSS)_
  - Linguagem de apresentação para definir a aparência do conteúdo
  - CSS: Regra, _Selector_, _Properties_ e _Values_
  - Sintaxe: `selector { propriedade:valor; ...}`
  - Seletores simples:
    - Tipo (elemento): `p`
    - Classe: `.someClass`
    - Id: `#someId`
  - Seletores Combinados
    - Descendentes: `p span`
    - Filhos: `p > span`
- Bootstrap
- Handlebars - layout.hbs e {{{body}}}

**Recursos**

- [Learn to Code HTML & CSS](https://learn.shayhowe.com/html-css/)
- [CSS Selectors](https://www.w3schools.com/cssref/css_selectors.asp)
- [CSS Properties](https://www.w3schools.com/cssref/)
- [Bootstrap](https://getbootstrap.com/docs/4.3/getting-started/introduction/)

---

# Cookies e Estado de sessão (3-12-2025)

- _Cookies_
   - Request header `Cookie`
   - Response header `Set-Cookie`
   - Atributos: `Expire`, `path`, etc.
   - Módulo `cookie-parser`
   - Exemplo de utilização de cookies - cesto de compras

- Módulo _expressSession_
   - Exemplo de utilização com o cesto de compras


# Módulo Passport (3-12-2025)

- Passport middlewares
   - `passport.initialize()`
   - `passport.session()`

- Functions
  - login and logout
  - serialize and deserialize

- Exemplo de uso do passport


# JavaScript no browser. Document Object Model (10-12-2025)

- Document Object Model (DOM)
  - Define a estrutura lógica, forma de acesso e manipulação de documentos.
  - Obter elementos. `document`: 
    - `document::getElementById()`, `document::querySelector()` e `document::querySelectorAll()`
  - `document.body`
  - Propriedade DOM de manipulação de elementos: 
    - `innerHtml` -- `String` com conteúdo HTML dos elementos descendentes
    - `innerText` -- `String` com apenas com o texto (sem HTML) dos elementos descendentes
 
    - Eventos DOM

    ```javascript
        interface EventTarget: Node {
            void  addEventListener(String type, EventListener listener);
        }
    ```

- Fetch API
  - Interface assíncrona baseada em Promises para obter recursos da rede
  - Disponível em todos os web browsers (atuais), através da função global `fetch()` presente no objeto global
  - Utilização básica:

  ```javascript
  fetch('http://localhost:8080/tasks')
    .then(function(response) {
      return response.json();
    })
    .then(function(tasks) {
      console.log(JSON.stringify(tasks));
    });
  ```

**Recursos**

- [Introduction](https://devdocs.io/dom/document_object_model/introduction)
- [DOM Events](https://devdocs.io/dom/document_object_model/events)


# JavaScript no browser e Handlebars Layout(15-12-2025)

- Exemplos na aplicação de tarefas
  - Remoção duma tarefa 
  - Alterar uma tarefa

- Testes de integração
   - supertest - npm install supertest --save-dev
   - tasks-api.test.js

# Aula prática (17-12-2025)



  
--!>