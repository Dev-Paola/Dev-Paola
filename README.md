#### Olá, eu sou a Paola 👋

**Desenvolvedora Full-Stack Júnior** focada na construção de aplicações web seguras, testáveis e com integridade de dados, atuando com **PHP (Laravel)**, **Java (Spring Boot)** e **TypeScript (Angular)**. 

Tenho interesse especial em sistemas corporativos e financeiros onde confiabilidade transacional, validação rigorosa no servidor e rastreabilidade de operações são essenciais. 

#### 🛠️ Stack Tecnológica

* **Backend:** PHP 8.3, Laravel 13, Java 21, Spring Boot, Spring Data JPA, APIs REST
* **Frontend:** TypeScript, Angular 22, Blade, Tailwind CSS 4, HTML5, CSS3, JavaScript (ES6+)
* **Banco de Dados & Cache:** MySQL 8, SQLite, H2, Redis, Eloquent ORM, PDO (Prepared Statements)
* **Infraestrutura & Qualidade:** Docker, Docker Compose, Nginx, PHPUnit, MockMvc, Vitest, Laravel Pint (PSR-12), Git

#### 🚀 Projetos em Destaque

##### 1. [Cardápio Virtual — Sistema Full-Stack Desacoplado](https://github.com/Dev-Paola/CardapioVirtual) *(Laravel 13 • Angular 22 • Docker • MySQL • Redis)*

Aplicação full-stack conteinerizada com foco em **segurança comercial e integridade transacional**: 

* **Autoridade no Servidor:** O backend ignora preços vindos do frontend, relê os valores diretamente do catálogo e realiza cálculos monetários em **centavos inteiros** para evitar imprecisão de ponto flutuante.
* **Atomicidade e Concorrência:** Criação de pedidos protegida por DB::transaction e lockForUpdate, persistindo o **snapshot histórico** de nome e preço unitário no momento da compra.
* **Resiliência e Testes:** Frontend Angular com fallback local em caso de indisponibilidade da API e suíte de testes unitários e de integração em **PHPUnit** e **Vitest**.

##### 2. [Gestão de Tarefas API — Arquitetura Corporativa](https://github.com/Dev-Paola/gestao-tarefas-fullstack) *(Java 21 • Spring Boot • JPA • Docker)*

API REST estruturada seguindo padrões corporativos de separação de responsabilidades e contratos seguros: 

* **Arquitetura em Camadas:** Fluxo isolado (Controller -> Service -> Repository) utilizando Java record DTOs para não expor entidades JPA diretamente na rede.
* **Robustez e Padronização:** Controle de estados via Enum, validação declarativa com **Bean Validation** e tratamento global de exceções com @RestControllerAdvice (400 e 404 padronizados).
* **Testes e Containerização:** Testes de integração ponta a ponta com @SpringBootTest e MockMvc, empacotamento Gradle e ambiente pronto via Docker Compose.

##### 3. [Booklist — Gerenciamento de Acervo Literário](https://github.com/Dev-Paola/BibliotecaPhpLaravel) *(Laravel 13 • Blade • Tailwind CSS 4 • SQLite)*

Sistema monolítico MVC com foco em organização de domínio, integridade referencial e qualidade de código: 

* **Modelagem Relacional:** Relacionamento 1:N entre gêneros e livros com chaves estrangeiras, Factories e Seeders reproduzíveis.
* **Validação Centralizada:** Regras unificadas para criação e atualização (validação de URLs, integridade referencial e limites históricos dinâmicos).
* **Qualidade:** Suíte de testes de feature com LazilyRefreshDatabase e padronização de estilo PSR-12 automatizada via **Laravel Pint**.

##### 4. [Landing Page & Triagem Jurídica](https://github.com/Dev-Paola/Landing_Page_Advocacia) *(PHP 8.3 Puro • Vanilla JS • SQLite • PDO)*

Evolução de uma interface institucional responsiva para um sistema de captação e triagem de clientes sem dependência de frameworks: 

* **Segurança Nativa e LGPD:** Endpoint REST em PHP puro utilizando PDO com *Prepared Statements*, proteção anti-spam via *honeypot*, *rate limiting* por IP anonimizado com **hash SHA-256** e bloqueio de acesso direto ao banco via .htaccess.
* **Testes Nativos:** Suíte de validação automatizada executada via PHP CLI utilizando banco SQLite em memória (:memory:).

#### 💡 Como eu construo software

* **Nunca confio apenas na validação do cliente:** Toda regra crítica de negócio, cálculo financeiro ou sanitização de entrada é garantida no servidor.
* **Código verificável:** Priorizo testes automatizados (PHPUnit, MockMvc, Vitest) e ambientes reproduzíveis com **Docker** para reduzir falhas em produção.
* **Documentação clara:** Estruturo meus repositórios com guias técnicos detalhados sobre decisões de arquitetura, modelagem de dados e execução.

#### 📫 Contato

* **LinkedIn:** [linkedin.com/in/paola-almeida-costa](https://www.linkedin.com/)
* **GitHub:** [github.com/Dev-Paola](https://github.com/Dev-Paola)
