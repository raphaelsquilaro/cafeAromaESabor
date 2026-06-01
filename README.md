# ☕ Café Aroma e Sabor

## 📖 Sobre o Projeto

O sistema **Café Aroma e Sabor** foi desenvolvido com o objetivo de auxiliar na administração de uma cafeteria, permitindo o gerenciamento de produtos, estoque, movimentações e funcionários.

O projeto foi construído utilizando a arquitetura MVC (Model-View-Controller), proporcionando uma melhor organização do código e facilitando futuras manutenções e expansões.

---

# 🎯 Objetivos do Sistema

- Controlar o estoque de produtos.
- Registrar entradas e saídas de mercadorias.
- Gerenciar funcionários.
- Automatizar o cadastro de endereços através da API ViaCEP.
- Disponibilizar interfaces amigáveis para administração do sistema.

---

# 🛠 Tecnologias Utilizadas

| Tecnologia | Finalidade |
|------------|------------|
| Java 21 | Linguagem principal |
| Spring Boot | Framework Backend |
| Spring MVC | Arquitetura MVC |
| Spring Data JPA | Persistência de dados |
| Thymeleaf | Renderização das páginas |
| MySQL | Banco de dados |
| Maven | Gerenciamento de dependências |
| Bootstrap | Estilização das páginas |
| ViaCEP API | Consulta automática de CEP |

---

# 📂 Estrutura do Projeto

```text
src
 ├── main
 │   ├── java
 │   │   ├── Api
 │   │   ├── Controller
 │   │   ├── Model
 │   │   ├── Repository
 │   │   └── Enums
 │   │
 │   └── resources
 │       ├── templates
 │       ├── static
 │       └── application.properties
```

---

# 🏗 Desenvolvimento do Sistema

## 1️⃣ Criação do Projeto

Inicialmente foi criado um projeto Spring Boot utilizando o Maven.

Dependências adicionadas:

- Spring Web MVC
- Spring Data JPA
- Thymeleaf
- Validation
- MySQL Connector
- Lombok
- WebFlux (para integração com APIs externas)

---

## 2️⃣ Modelagem das Entidades

Foi realizada a modelagem das principais entidades do sistema.

### Pessoa

Classe base contendo informações pessoais.

```java
public class Pessoa {
}
```

---

### Funcionário

Representa os colaboradores da empresa.

```java
public class Funcionario extends Pessoa {
}
```

---

### Gerente

Usuário com maiores permissões administrativas.

```java
public class Gerente extends Funcionario {
}
```

---

### Administrador

Responsável pelo gerenciamento geral do sistema.

```java
public class Administrador extends Funcionario {
}
```

---

### Produto

Representa os produtos vendidos pela cafeteria.

```java
@Entity
public class Produto extends Objeto {
}
```

---

### Estoque

Responsável pelo controle das quantidades disponíveis.

```java
@Entity
public class Estoque {

    private long quantidade;
    private double preco;
}
```

---

### Movimentação

Controla entradas e saídas de produtos.

```java
@Entity
public class Movimentacao {

    private TipoMovimentacao tipoMovimentacao;
    private Integer quantidade;
    private LocalDate dataMovimentacao;
}
```

---

## 3️⃣ Criação dos Repositórios

Para acessar o banco de dados foram criados repositórios utilizando Spring Data JPA.

Exemplo:

```java
public interface ProdutoRepository
        extends JpaRepository<Produto, Long> {
}
```

Benefícios:

- CRUD automático
- Consultas simplificadas
- Integração com MySQL

---

## 4️⃣ Desenvolvimento dos Controllers

Os Controllers foram responsáveis por receber as requisições das páginas e processar as ações do sistema.

### ProdutoController

Responsável pelo gerenciamento de produtos.

Funções:

- Cadastrar produto
- Alterar produto
- Excluir produto
- Listar produtos

---

### EstoqueController

Responsável pelo controle de estoque.

Funções:

- Registrar entradas
- Registrar saídas
- Atualizar quantidades

---

### MovimentacaoController

Responsável pelo histórico de movimentações.

Funções:

- Registrar movimentações
- Consultar histórico

---

### CadastroController

Responsável pelo cadastro de usuários.

---

### LoginController

Responsável pela autenticação dos usuários.

---

## 5️⃣ Integração com ViaCEP

Para facilitar o cadastro de endereços foi criada uma integração com a API ViaCEP.

Endpoint criado:

```java
@GetMapping("/buscar/{cep}")
```

Fluxo:

1. Usuário informa o CEP.
2. O sistema consulta a API ViaCEP.
3. Os dados do endereço são retornados automaticamente.
4. O formulário é preenchido.

Exemplo:

```http
GET /api/viacep/buscar/01001000
```

---

## 6️⃣ Desenvolvimento das Telas

As páginas foram desenvolvidas utilizando Thymeleaf.

### Página Inicial

```text
index.html
```

Responsável pelo acesso ao sistema.

---

### Tela de Cadastro

```text
cadastro.html
```

Permite cadastrar novos usuários.

---

### Tela de Estoque

```text
estoque.html
```

Permite controlar produtos armazenados.

---

### Tela Home Administrador

```text
home_adm.html
```

Painel administrativo.

---

### Tela Home Funcionário

```text
home_fun.html
```

Painel do funcionário.

---

### Tela Home Gerente

```text
home_gen.html
```

Painel do gerente.

---

### Cadastro de Produtos

```text
form-inserir.html
```

Cadastro de novos produtos.

---

### Alteração de Produtos

```text
form-alterar.html
```

Atualização de produtos existentes.

---

## 7️⃣ Configuração do Banco de Dados

Banco utilizado:

```sql
MySQL
```

Configuração no application.properties:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/cafe_aroma_sabor
spring.datasource.username=root
spring.datasource.password=senha

spring.jpa.hibernate.ddl-auto=update
```

---

# 🔄 Fluxo do Sistema

```text
Usuário
   ↓
Controller
   ↓
Repository
   ↓
Banco de Dados
   ↑
Repository
   ↑
Controller
   ↑
View (Thymeleaf)
```

---

# 🚀 Como Executar o Projeto

## Clonar Repositório

```bash
git clone https://github.com/seu-repositorio.git
```

---

## Entrar na Pasta

```bash
cd CafeAromaESabor
```

---

## Executar

```bash
mvn spring-boot:run
```

---

## Acessar

```text
http://localhost:8080
```

---

# 📚 Aprendizados Obtidos

Durante o desenvolvimento deste projeto foram praticados conceitos de:

- Programação Orientada a Objetos (POO)
- Herança e Polimorfismo
- Spring Boot
- Spring MVC
- JPA/Hibernate
- Thymeleaf
- Integração com APIs REST
- Arquitetura MVC
- Banco de Dados Relacional
- Controle de Estoque

---

# 👨‍💻 Autor

Projeto desenvolvido para fins acadêmicos no curso de Desenvolvimento de Sistemas SENAI - Raphael Campos Squilaro.

**Projeto:** Café Aroma e Sabor ☕
