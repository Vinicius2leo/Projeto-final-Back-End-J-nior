# Aluno Online API — Guia Completo para Prova

> API REST de sistema acadêmico feita com **Spring Boot + JPA/Hibernate + Spring Security + JWT + Swagger**.
> Esse guia explica **cada arquivo, cada classe e cada função** do projeto.

---

## Sumário

1. [Visão Geral da Arquitetura](#1-visão-geral-da-arquitetura)
2. [Banco de Dados — Migrations (Flyway)](#2-banco-de-dados--migrations-flyway)
3. [Models (Entidades JPA)](#3-models-entidades-jpa)
4. [Enum — MatriculaStatusEnum](#4-enum--matriculastatusenum)
5. [Repositories — JPA e Hibernate](#5-repositories--jpa-e-hibernate)
6. [Services (Regra de Negócio)](#6-services-regra-de-negócio)
7. [Controllers (Endpoints HTTP)](#7-controllers-endpoints-http)
8. [DTOs](#8-dtos)
9. [Segurança — Spring Security + JWT](#9-segurança--spring-security--jwt)
10. [Swagger / OpenAPI](#10-swagger--openapi)
11. [Tratamento Global de Erros](#11-tratamento-global-de-erros)
12. [Fluxo Completo de uma Requisição](#12-fluxo-completo-de-uma-requisição)
13. [Resumão Rápido para a Prova](#13-resumão-rápido-para-a-prova)

---

## 1. Visão Geral da Arquitetura

### Stack do projeto

| Tecnologia | Papel |
|---|---|
| Spring Boot | Framework principal |
| Spring Data JPA / Hibernate | Acesso ao banco de dados |
| MySQL | Banco de dados |
| Flyway | Versionamento do banco |
| Spring Security | Autenticação e autorização |
| JWT | Geração e validação de tokens |
| Swagger / OpenAPI | Documentação e testes dos endpoints |

### Camadas da aplicação

```
HTTP Request
     ↓
 Controller        ← recebe a requisição, define a rota e o status HTTP
     ↓
  Service          ← contém a lógica de negócio (validações, cálculos)
     ↓
 Repository        ← faz as queries no banco de dados via JPA
     ↓
  Database (MySQL)
```

**Por que separar em camadas?**
- O Controller não sabe como os dados são salvos.
- O Service não sabe de onde veio a requisição.
- O Repository só fala com o banco.
- Cada camada tem **uma única responsabilidade** (princípio SOLID).

---

## 2. Banco de Dados — Migrations (Flyway)

O Flyway versiona o banco de dados através de migrations. Ele executa os arquivos SQL em ordem (`V1`, `V2`, …) para criar as tabelas automaticamente quando a aplicação sobe.

| Arquivo | Tabela criada |
|---|---|
| `V1__create-table-usuarios.sql` | `usuarios` — usuários do sistema (login/senha) |
| `V2__create-table-professor.sql` | `professor` — dados dos professores |
| `V3__create-table-aluno.sql` | `aluno` — dados dos alunos |
| `V4__create-table-disciplina.sql` | `disciplina` — disciplinas com FK para professor |
| `V5__create-table-matricula-aluno.sql` | `matricula_aluno` — relação aluno ↔ disciplina |

### Tabela `matricula_aluno` (a mais importante):
```sql
create table matricula_aluno(
    id            bigint not null auto_increment,
    aluno_id      bigint,          -- FK → aluno.id
    disciplina_id bigint,          -- FK → disciplina.id
    nota1         decimal(5,2),
    nota2         decimal(5,2),
    status        varchar(20),     -- MATRICULADO / APROVADO / REPROVADO / TRANCADO

    primary key(id),
    constraint fk_matricula_aluno_aluno_id      foreign key(aluno_id)      references aluno(id),
    constraint fk_matricula_aluno_disciplina_id foreign key(disciplina_id) references disciplina(id)
);
```

---

## 3. Models (Entidades JPA)

As entidades mapeiam as tabelas do banco de dados. Todas usam **Lombok** para evitar boilerplate (getters, setters, construtores).

### Anotações Lombok usadas
| Anotação | O que faz |
|---|---|
| `@Data` | Gera getters, setters, `toString`, `equals` e `hashCode` |
| `@NoArgsConstructor` | Gera construtor sem argumentos |
| `@AllArgsConstructor` | Gera construtor com todos os campos |

### Anotações JPA usadas
| Anotação | O que faz |
|---|---|
| `@Entity` | Diz que a classe representa uma tabela no banco |
| `@Table(name = "nome")` | Define o nome exato da tabela |
| `@Id` | Marca o campo como chave primária |
| `@GeneratedValue(strategy = GenerationType.IDENTITY)` | O banco gera o ID automaticamente (auto_increment) |
| `@ManyToOne` | Relacionamento N:1 (muitos para um) |
| `@JoinColumn(name = "col_id")` | Define o nome da coluna de FK na tabela |
| `@Enumerated(EnumType.STRING)` | Salva o enum como texto no banco (ex: "APROVADO") |

---

### 3.1 — `Professor.java`

```java
@Entity
@Table(name = "professor")
public class Professor {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nomeCompleto;
    private String email;
    private String cpf;
}
```

Entidade simples. Não tem relacionamento com nenhuma outra (outros apontam para ela).

---

### 3.2 — `Aluno.java`

```java
@Entity
@Table(name = "aluno")
public class Aluno {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nomeCompleto;
    private String email;
    private String cpf;
}
```

Também entidade simples, sem relacionamento direto declarado aqui.

---

### 3.3 — `Disciplina.java`

```java
@Entity
@Table(name = "disciplina")
public class Disciplina {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nome;
    private String descricao;
    private Integer cargaHoraria;

    @ManyToOne(fetch = FetchType.EAGER)   // carrega o professor junto na consulta
    @JoinColumn(name = "professor_id")    // coluna de FK na tabela disciplina
    private Professor professor;
}
```

**Relacionamento:** Muitas disciplinas podem ter um mesmo professor (`@ManyToOne`).
`FetchType.EAGER` = quando buscar uma disciplina, já traz o professor junto automaticamente.

---

### 3.4 — `MatriculaAluno.java` ⭐ (mais complexo)

```java
@Entity
@Table(name = "matricula_aluno")
public class MatriculaAluno {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.EAGER)
    @JoinColumn(name = "aluno_id")
    private Aluno aluno;

    @ManyToOne(fetch = FetchType.EAGER)
    @JoinColumn(name = "disciplina_id")
    private Disciplina disciplina;

    private Double nota1;
    private Double nota2;

    @Enumerated(EnumType.STRING)
    private MatriculaStatusEnum status;

    @PrePersist
    public void preencherStatusPadrao() {
        if (status == null) {
            status = MatriculaStatusEnum.MATRICULADO;
        }
    }
}
```

**Detalhe importante — `@PrePersist`:**
Esse método é chamado automaticamente pelo JPA **antes de inserir** o registro no banco.
Se o status não foi informado na requisição, ele define como `MATRICULADO` por padrão.

---

## 4. Enum — MatriculaStatusEnum

```java
public enum MatriculaStatusEnum {
    APROVADO,
    REPROVADO,
    TRANCADO,
    MATRICULADO;
}
```

Um `enum` é um tipo com valores fixos e conhecidos. Aqui representa os possíveis estados de uma matrícula.
Salvo como texto no banco graças ao `@Enumerated(EnumType.STRING)`.

---

## 5. Repositories — JPA e Hibernate

### JPA vs Hibernate

| Conceito | O que é |
|---|---|
| **JPA** | Especificação — define as regras e interfaces (ex: `EntityManager`, `@Entity`) |
| **Hibernate** | Implementação mais utilizada da JPA — é quem realmente executa as queries |

Na prática: você escreve código JPA e o Hibernate executa por baixo dos panos.

### Métodos herdados do JpaRepository

Os repositories estendem `JpaRepository<Entidade, TipoDoId>` e **ganham de graça** todos os métodos CRUD sem escrever nenhuma query:

| Método herdado | O que faz |
|---|---|
| `save(entidade)` | INSERT ou UPDATE |
| `findAll()` | SELECT * |
| `findById(id)` | SELECT WHERE id = ? |
| `deleteById(id)` | DELETE WHERE id = ? |

Existem 4 repositories neste projeto:
- `AlunoRepository`
- `ProfessorRepository`
- `DisciplinaRepository`
- `MatriculaAlunoRepository`

Todos são interfaces vazias — a implementação vem do Spring Data JPA / Hibernate em tempo de execução.

---

## 6. Services (Regra de Negócio)

Cada service é anotado com `@Service` e injetado com `@Autowired` no controller.

### 6.1 — `AlunoService.java`

```java
@Service
public class AlunoService {

    @Autowired
    private AlunoRepository alunoRepository;
```

#### `criarAluno(Aluno aluno)`
```java
public void criarAluno(Aluno aluno) {
    alunoRepository.save(aluno);
}
```
Simplesmente salva o aluno no banco. O `save()` do JPA faz o INSERT.

---

#### `buscarTodosAlunos()`
```java
public List<Aluno> buscarTodosAlunos() {
    return alunoRepository.findAll();
}
```
Retorna uma lista com todos os alunos. O `findAll()` faz o `SELECT *`.

---

#### `buscarAlunoPorId(Long id)`
```java
public Optional<Aluno> buscarAlunoPorId(Long id) {
    return alunoRepository.findById(id);
}
```
Retorna um `Optional<Aluno>` — pode estar vazio se o ID não existir.
`Optional` é uma classe Java que evita `NullPointerException`.

---

#### `deletarAlunoPorId(Long id)`
```java
public void deletarAlunoPorId(Long id) {
    alunoRepository.deleteById(id);
}
```
Deleta pelo ID. O `deleteById()` faz o `DELETE WHERE id = ?`.

---

#### `atualizarAlunoPorId(Long id, Aluno alunoAtualizado)` ⭐
```java
public void atualizarAlunoPorId(Long id, Aluno alunoAtualizado) {
    Optional<Aluno> alunoDoBancoDeDados = buscarAlunoPorId(id);

    if (alunoDoBancoDeDados.isEmpty()) {
        throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Aluno nao encontrado no Banco de Dados");
    } else {
        Aluno alunoParaEditar = alunoDoBancoDeDados.get();   // pega o objeto do Optional

        alunoParaEditar.setNomeCompleto(alunoAtualizado.getNomeCompleto());
        alunoParaEditar.setEmail(alunoAtualizado.getEmail());
        alunoParaEditar.setCpf(alunoAtualizado.getCpf());

        alunoRepository.save(alunoParaEditar);   // UPDATE (porque o objeto já tem ID)
    }
}
```

**Por que não usar `save(alunoAtualizado)` direto?**
Porque o `alunoAtualizado` veio do JSON da requisição — o JPA não sabe que ele já existe no banco. O padrão correto é: buscar o objeto do banco, atualizar os campos, e salvar o objeto que o JPA já conhece.

**`ResponseStatusException`:** lança uma exceção que o Spring converte automaticamente em resposta HTTP com o código de status informado (404 no caso).

---

### 6.2 — `ProfessorService.java`

Idêntico ao `AlunoService` em estrutura. As 5 funções seguem o mesmo padrão: `criarProfessor`, `buscarTodosProfessores`, `buscarProfessorPorId`, `deletarProfessorPorId`, `atualizarProfessorPorId`.

---

### 6.3 — `DisciplinaService.java` ⭐ (relacionamento)

```java
@Service
public class DisciplinaService {

    @Autowired
    private DisciplinaRepository disciplinaRepository;

    @Autowired
    private ProfessorRepository professorRepository;  // injetado para resolver o relacionamento
```

#### `criarDisciplina(Disciplina disciplina)`
```java
public void criarDisciplina(Disciplina disciplina) {
    prepararProfessor(disciplina);     // resolve o relacionamento antes de salvar
    disciplinaRepository.save(disciplina);
}
```

#### `prepararProfessor(Disciplina disciplina)` — método privado auxiliar
```java
private void prepararProfessor(Disciplina disciplina) {
    if (disciplina.getProfessor() != null && disciplina.getProfessor().getId() != null) {
        var professor = professorRepository.findById(disciplina.getProfessor().getId())
                .orElseThrow(() -> new ResponseStatusException(
                        HttpStatus.NOT_FOUND, "Professor nao encontrado no Banco de Dados"
                ));
        disciplina.setProfessor(professor);
    }
}
```

**Por que esse método existe?**
Quando o JSON chega com `{ "professor": { "id": 1 } }`, o Spring cria um objeto `Professor` com apenas o `id` preenchido. O JPA não aceita salvar assim — ele precisa do objeto completo (gerenciado). Então buscamos o professor completo no banco e substituímos antes de salvar.

**`orElseThrow`:** se o `Optional` estiver vazio, lança a exceção imediatamente.

---

### 6.4 — `MatriculaAlunoService.java` ⭐⭐ (mais complexo)

```java
@Service
public class MatriculaAlunoService {

    @Autowired private MatriculaAlunoRepository matriculaAlunoRepository;
    @Autowired private AlunoRepository alunoRepository;
    @Autowired private DisciplinaRepository disciplinaRepository;
```

#### `criarMatriculaAluno(MatriculaAluno matriculaAluno)`
```java
public void criarMatriculaAluno(MatriculaAluno matriculaAluno) {
    prepararRelacionamentos(matriculaAluno);  // resolve aluno e disciplina
    matriculaAlunoRepository.save(matriculaAluno);
}
```

#### `prepararRelacionamentos(MatriculaAluno matriculaAluno)` — orquestra os dois helpers
```java
private void prepararRelacionamentos(MatriculaAluno matriculaAluno) {
    prepararAluno(matriculaAluno);
    prepararDisciplina(matriculaAluno);
}
```

#### `prepararAluno(MatriculaAluno matriculaAluno)` — resolve o aluno pelo ID
```java
private void prepararAluno(MatriculaAluno matriculaAluno) {
    if (matriculaAluno.getAluno() != null && matriculaAluno.getAluno().getId() != null) {
        var aluno = alunoRepository.findById(matriculaAluno.getAluno().getId())
                .orElseThrow(() -> new ResponseStatusException(
                        HttpStatus.NOT_FOUND, "Aluno nao encontrado no Banco de Dados"
                ));
        matriculaAluno.setAluno(aluno);
    }
}
```

#### `prepararDisciplina(MatriculaAluno matriculaAluno)` — resolve a disciplina pelo ID
```java
private void prepararDisciplina(MatriculaAluno matriculaAluno) {
    if (matriculaAluno.getDisciplina() != null && matriculaAluno.getDisciplina().getId() != null) {
        var disciplina = disciplinaRepository.findById(matriculaAluno.getDisciplina().getId())
                .orElseThrow(() -> new ResponseStatusException(
                        HttpStatus.NOT_FOUND, "Disciplina nao encontrada no Banco de Dados"
                ));
        matriculaAluno.setDisciplina(disciplina);
    }
}
```

#### `atualizarMatriculaAlunoPorId(Long id, MatriculaAluno matriculaAlunoAtualizada)`
```java
public void atualizarMatriculaAlunoPorId(Long id, MatriculaAluno matriculaAlunoAtualizada) {
    Optional<MatriculaAluno> matriculaAlunoDoBancoDeDados = buscarMatriculaAlunoPorId(id);

    if (matriculaAlunoDoBancoDeDados.isEmpty()) {
        throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Matricula nao encontrada no Banco de Dados");
    } else {
        MatriculaAluno matriculaAlunoParaEditar = matriculaAlunoDoBancoDeDados.get();

        // só atualiza o aluno se foi enviado no corpo da requisição
        if (matriculaAlunoAtualizada.getAluno() != null) {
            prepararAluno(matriculaAlunoAtualizada);
            matriculaAlunoParaEditar.setAluno(matriculaAlunoAtualizada.getAluno());
        }

        // só atualiza a disciplina se foi enviada
        if (matriculaAlunoAtualizada.getDisciplina() != null) {
            prepararDisciplina(matriculaAlunoAtualizada);
            matriculaAlunoParaEditar.setDisciplina(matriculaAlunoAtualizada.getDisciplina());
        }

        matriculaAlunoParaEditar.setNota1(matriculaAlunoAtualizada.getNota1());
        matriculaAlunoParaEditar.setNota2(matriculaAlunoAtualizada.getNota2());
        matriculaAlunoParaEditar.setStatus(matriculaAlunoAtualizada.getStatus());

        matriculaAlunoRepository.save(matriculaAlunoParaEditar);
    }
}
```

---

## 7. Controllers (Endpoints HTTP)

Controllers são anotados com `@RestController` e definem as rotas com `@RequestMapping`.
Cada método mapeia um verbo HTTP para uma operação:

| Anotação | Verbo HTTP | Uso típico |
|---|---|---|
| `@PostMapping` | POST | Criar recurso |
| `@GetMapping` | GET | Buscar recurso |
| `@PutMapping` | PUT | Atualizar recurso completo |
| `@DeleteMapping` | DELETE | Remover recurso |

### Anotações de parâmetro:
| Anotação | Origem do dado |
|---|---|
| `@RequestBody` | Corpo JSON da requisição |
| `@PathVariable` | Trecho da URL (ex: `/alunos/{id}`) |

### Códigos HTTP retornados:
| Código | Situação |
|---|---|
| `201 CREATED` | Recurso criado com sucesso |
| `200 OK` | Busca bem-sucedida |
| `204 NO_CONTENT` | Atualização ou deleção sem retornar dados |
| `404 NOT_FOUND` | Recurso não encontrado |

---

### 7.1 — `AlunoController.java`

Rota base: `/alunos`

```java
@PostMapping                              // POST /alunos
@ResponseStatus(HttpStatus.CREATED)       // retorna 201
public void criarAluno(@RequestBody Aluno aluno)

@GetMapping                               // GET /alunos
@ResponseStatus(HttpStatus.OK)            // retorna 200
public List<Aluno> buscarTodosAlunos()

@GetMapping("/{id}")                      // GET /alunos/{id}
@ResponseStatus(HttpStatus.OK)
public Optional<Aluno> buscarAlunoPorId(@PathVariable Long id)

@DeleteMapping("/{id}")                   // DELETE /alunos/{id}
@ResponseStatus(HttpStatus.NO_CONTENT)    // retorna 204
public void deletarAlunoPorId(@PathVariable Long id)

@PutMapping("/{id}")                      // PUT /alunos/{id}
@ResponseStatus(HttpStatus.NO_CONTENT)    // retorna 204
public void atualizarAlunoPorId(@PathVariable Long id, @RequestBody Aluno alunoAtualizado)
```

O `ProfessorController` (`/professores`), `DisciplinaController` (`/disciplinas`) e `MatriculaAlunoController` (`/matriculas`) seguem **exatamente o mesmo padrão**.

---

## 8. DTOs

**DTO (Data Transfer Object)** = objeto usado para transportar dados entre cliente e servidor **sem expor as entidades diretamente**.

### Por que usar DTO?
- Evita expor campos sensíveis da entidade (ex: senha).
- Permite receber apenas os campos necessários para uma operação específica.

### `AtualizarNotasRequestDTO.java`

```java
@Data
public class AtualizarNotasRequestDTO {
    private Double nota1;
    private Double nota2;
}
```

Criado para receber apenas as notas na requisição, sem precisar mandar o objeto `MatriculaAluno` inteiro.
*(No projeto atual esse DTO está criado mas o endpoint específico de notas ainda não foi implementado no controller — o update completo é feito pelo `PUT /matriculas/{id}`)*

---

## 9. Segurança — Spring Security + JWT

### Autenticação vs Autorização ⭐ (pergunta clássica)

| Conceito | Pergunta que responde | Exemplo |
|---|---|---|
| **Autenticação** | Quem é você? | Login com usuário e senha |
| **Autorização** | O que você pode fazer? | Somente admin pode deletar |

Spring Security cuida dos dois. Neste projeto usamos apenas autenticação (todos os usuários autenticados têm os mesmos acessos).

---

### Por que JWT em vez de sessão? ⭐ (pergunta clássica)

**Sessão tradicional:** o servidor guarda o estado do usuário em memória. Não escala bem — se houver múltiplos servidores, precisam compartilhar sessão.

**JWT (stateless):** o servidor **não guarda nada**. Cada requisição carrega seu próprio token com as informações do usuário. Escala melhor e é ideal para APIs REST.

---

### Estrutura do Token JWT

Um token JWT é composto por 3 partes separadas por `.`:

```
Header.Payload.Signature
```

**Informações comuns dentro do JWT (claims):**

| Campo | Nome técnico | O que contém |
|---|---|---|
| Usuário | `subject` | Login do usuário autenticado |
| Emissor | `issuer` | Quem gerou o token (ex: "API Aluno Online") |
| Expiração | `expiration` | Quando o token deixa de ser válido |

---

### Secret Key

A Secret Key é usada para **assinar digitalmente** o token com o algoritmo HMAC-SHA256.
- Garante que o token não foi adulterado após ser emitido.
- Se alguém modificar qualquer campo do token, a assinatura não bate mais e o servidor rejeita.
- Deve ser armazenada em variável de ambiente / `application.properties`, nunca no código.

---

### Como funciona o fluxo de autenticação:

```
1. Usuário chama POST /cadastros  →  cria conta (senha criptografada com BCrypt)
2. Usuário chama POST /login      →  recebe um token JWT
3. Nas próximas chamadas, inclui o token no header:
   Authorization: Bearer <token>
4. SecurityFilter intercepta a requisição e valida o token
5. Se válido, libera o acesso
```

---

### 9.1 — `Usuario.java` — Entidade de usuário

```java
@Entity
@Table(name = "usuarios")
public class Usuario implements UserDetails {  // contrato do Spring Security

    private Long id;
    private String login;
    private String senha;   // armazenada criptografada com BCrypt

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority("ROLE_USER"));  // papel do usuário
    }

    @Override public String getPassword()  { return senha; }
    @Override public String getUsername()  { return login; }
    @Override public boolean isAccountNonExpired()     { return true; }
    @Override public boolean isAccountNonLocked()      { return true; }
    @Override public boolean isCredentialsNonExpired() { return true; }
    @Override public boolean isEnabled()               { return true; }
}
```

**`UserDetails`** é uma interface do Spring Security. Ao implementá-la, o Spring sabe como tratar esse objeto como um usuário autenticado.

---

### 9.2 — `UsuarioController.java` — Cadastro (`POST /cadastros`)

```java
@PostMapping
@Transactional
public ResponseEntity<?> cadastrar(@RequestBody @Valid DadosCadastroUsuario dados, UriComponentsBuilder uriBuilder) {

    if (repository.findByLogin(dados.login()) != null) {
        return ResponseEntity.badRequest().body("Login ja cadastrado.");  // 400 se já existe
    }

    var senhaCriptografada = passwordEncoder.encode(dados.senha());  // BCrypt
    var usuario = new Usuario(dados.login(), senhaCriptografada);

    repository.save(usuario);

    var uri = uriBuilder.path("/cadastros/{id}").buildAndExpand(usuario.getId()).toUri();

    return ResponseEntity.created(uri).body(new Usuario.DadosDetalhamentoUsuario(usuario));  // 201
}
```

**`@Transactional`**: garante que se algo falhar no meio, o banco reverte tudo (rollback).
**`passwordEncoder.encode()`**: transforma a senha em hash BCrypt irreversível.

---

### 9.3 — `AutenticacaoController.java` — Login (`POST /login`)

```java
@PostMapping
public ResponseEntity<DadosTokenJWT> efetuarLogin(@RequestBody @Valid DadosAutenticacao dados) {
    var authenticationToken = new UsernamePasswordAuthenticationToken(dados.login(), dados.senha());
    var authentication = manager.authenticate(authenticationToken);       // valida login/senha
    var tokenJWT = tokenService.gerarToken((Usuario) authentication.getPrincipal());

    return ResponseEntity.ok(new DadosTokenJWT(tokenJWT));  // retorna { "tokenJWT": "..." }
}
```

**`manager.authenticate()`**: o Spring Security verifica se o login e senha batem com o banco.
Se errar: lança exceção automaticamente (401).
Se acertar: retorna o objeto `Authentication` com o usuário autenticado.

---

### 9.4 — `TokenService.java` — Gera e valida tokens JWT

```java
@Service
public class TokenService {

    @Value("${api.security.token.secret}")  // lê o secret do application.properties
    private String secret;
```

#### `gerarToken(Usuario usuario)` — cria o JWT
```java
public String gerarToken(Usuario usuario) {
    var algoritmo = Algorithm.HMAC256(secret);  // assina com HMAC-SHA256 usando a secret key
    return JWT.create()
            .withIssuer("API Aluno Online")       // issuer: quem emitiu
            .withSubject(usuario.getLogin())       // subject: dado principal (o login)
            .withExpiresAt(dataExpiracao())        // expiration: quando expira
            .sign(algoritmo);                      // assina e gera a string
}
```

#### `getSubject(String tokenJWT)` — valida e extrai o login do token
```java
public String getSubject(String tokenJWT) {
    var algoritmo = Algorithm.HMAC256(secret);
    return JWT.require(algoritmo)
            .withIssuer("API Aluno Online")
            .build()
            .verify(tokenJWT)      // lança exceção se inválido ou expirado
            .getSubject();         // retorna o login que estava no token
}
```

#### `dataExpiracao()` — token válido por 2 horas
```java
private Instant dataExpiracao() {
    return LocalDateTime.now().plusHours(2).toInstant(ZoneOffset.of("-03:00"));
}
```

---

### 9.5 — `SecurityFilter.java` — Intercepta toda requisição

```java
@Component
public class SecurityFilter extends OncePerRequestFilter {  // executa UMA vez por requisição
```

#### `doFilterInternal(...)` — o coração do filtro
```java
@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
        throws ServletException, IOException {

    var tokenJWT = recuperarToken(request);   // extrai o token do header

    if (tokenJWT != null) {
        var subject = tokenService.getSubject(tokenJWT);   // valida o token e pega o login
        var usuario = repository.findByLogin(subject);     // busca o usuário no banco

        if (usuario != null) {
            var authentication = new UsernamePasswordAuthenticationToken(
                    usuario, null, usuario.getAuthorities()
            );
            SecurityContextHolder.getContext().setAuthentication(authentication);
            // ↑ registra o usuário como autenticado para essa requisição
        }
    }

    filterChain.doFilter(request, response);  // continua a cadeia de filtros
}
```

#### `recuperarToken(HttpServletRequest request)` — extrai o token do header
```java
private String recuperarToken(HttpServletRequest request) {
    var authorizationHeader = request.getHeader("Authorization");
    // header tem formato: "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

    if (authorizationHeader != null) {
        return authorizationHeader.replace("Bearer ", "");  // remove o prefixo
    }

    return null;  // sem token, a requisição será barrada pelo SecurityConfigurations
}
```

---

### 9.6 — `SecurityConfigurations.java` — Configuração geral de segurança

```java
@Configuration
@EnableWebSecurity
public class SecurityConfigurations {
```

#### `securityFilterChain(HttpSecurity http)` — define as regras de acesso
```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
        .csrf(AbstractHttpConfigurer::disable)   // desativa CSRF (não necessário em APIs stateless)
        .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        // ↑ não cria sessão no servidor — cada requisição é independente (JWT faz isso)
        .authorizeHttpRequests(req -> {
            req.requestMatchers("/login", "/cadastros").permitAll();        // rotas abertas
            req.requestMatchers("/v3/api-docs/**", "/swagger-ui/**").permitAll(); // Swagger liberado
            req.anyRequest().authenticated();                               // o resto exige login
        })
        .addFilterBefore(securityFilter, UsernamePasswordAuthenticationFilter.class)
        // ↑ nosso filtro JWT roda ANTES do filtro padrão do Spring Security
        .build();
}
```

#### `passwordEncoder()` — configura o algoritmo de hash de senha
```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();  // BCrypt é seguro e lento propositalmente
}
```

---

### 9.7 — `AutenticacaoService.java` — Carrega usuário por login

```java
@Service
public class AutenticacaoService implements UserDetailsService {

    @Override
    public UserDetails loadUserByUsername(String login) throws UsernameNotFoundException {
        var usuario = repository.findByLogin(login);

        if (usuario == null) {
            throw new UsernameNotFoundException("Usuario nao encontrado.");
        }

        return usuario;
    }
}
```

**`UserDetailsService`** é uma interface do Spring Security. O método `loadUserByUsername` é chamado automaticamente pelo `AuthenticationManager` durante o login para buscar o usuário pelo login.

---

## 10. Swagger / OpenAPI

### O que é?

O Swagger/OpenAPI **documenta e permite testar endpoints REST diretamente pelo navegador**, sem precisar de ferramentas externas como Postman.

### Diferença entre OpenAPI e Swagger ⭐ (pergunta clássica)

| Termo | O que é |
|---|---|
| **OpenAPI** | A especificação — define como descrever uma API REST (formato JSON/YAML) |
| **Swagger** | Conjunto de ferramentas que implementa a especificação OpenAPI |

Na prática: você usa as anotações Swagger no código e a ferramenta gera a documentação automaticamente.

### Vantagens do Swagger

- **Documentação automática** — gerada a partir das anotações do código, sempre atualizada.
- **Facilidade de testes** — interface web para testar os endpoints sem código extra.
- **Integração entre equipes** — front-end e back-end ficam alinhados sobre os contratos da API.
- **Redução de erros** — os tipos e parâmetros ficam documentados e visíveis.

### Como o Swagger está configurado neste projeto

No `SecurityConfigurations.java`, as rotas do Swagger são liberadas sem autenticação:

```java
req.requestMatchers("/v3/api-docs/**", "/swagger-ui/**").permitAll();
```

### Acessando o Swagger

Com a aplicação rodando:
- Interface visual: `http://localhost:8080/swagger-ui/index.html`
- JSON da especificação: `http://localhost:8080/v3/api-docs`

---

## 11. Tratamento Global de Erros

### `TratadorDeErros.java`

```java
@RestControllerAdvice   // intercepta exceções de qualquer controller
public class TratadorDeErros {

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<Void> tratarErro404() {
        return ResponseEntity.notFound().build();   // retorna 404
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<?> tratarErro400(MethodArgumentNotValidException ex) {
        var erros = ex.getFieldErrors();
        return ResponseEntity.badRequest().body(
            erros.stream().map(DadosErroValidacao::new).toList()
        );   // retorna 400 com lista de campos inválidos
    }

    private record DadosErroValidacao(String campo, String mensagem) {
        public DadosErroValidacao(FieldError erro) {
            this(erro.getField(), erro.getDefaultMessage());
        }
    }
}
```

**`@RestControllerAdvice`**: classe especial que captura exceções jogadas por qualquer controller.
**`record`**: tipo Java imutável (introduzido no Java 16) — ótimo para DTOs simples.

---

## 12. Fluxo Completo de uma Requisição

### Exemplo: criar uma matrícula (`POST /matriculas`)

```
1. Requisição chega com header: Authorization: Bearer <token>
      ↓
2. SecurityFilter.doFilterInternal() valida o token
   → TokenService.getSubject() verifica a assinatura com a secret key
   → Busca o usuário no banco e registra no SecurityContextHolder
      ↓
3. SecurityConfigurations verifica: /matriculas exige autenticação ✓
      ↓
4. MatriculaAlunoController.criarMatriculaAluno() recebe o @RequestBody
      ↓
5. MatriculaAlunoService.criarMatriculaAluno() é chamado
   → prepararRelacionamentos() busca o Aluno e a Disciplina completos no banco
   → matriculaAlunoRepository.save() insere no banco
   → @PrePersist preenche status = MATRICULADO (se não informado)
      ↓
6. Controller retorna HTTP 201 Created
```

---

## 13. Resumão Rápido para a Prova

### Estrutura de camadas
| Camada | Anotação | Responsabilidade |
|---|---|---|
| Controller | `@RestController` | Rota HTTP, parâmetros, status de retorno |
| Service | `@Service` | Lógica de negócio, validações, orquestração |
| Repository | `@Repository` (implícito) | Acesso ao banco de dados via JPA/Hibernate |
| Model | `@Entity` | Mapeamento de tabela |

### Injeção de dependência
`@Autowired` faz o Spring criar e injetar o objeto automaticamente — você não precisa fazer `new AlunoService()`.

### Relacionamentos JPA
- `@ManyToOne` = FK na tabela atual apontando para outra tabela
- `@JoinColumn(name = "col_id")` = nome da coluna FK
- `FetchType.EAGER` = carrega o objeto relacionado automaticamente na consulta

### Por que buscar do banco antes de atualizar?
O JPA só faz UPDATE se reconhece o objeto como gerenciado (managed). Objeto recebido do JSON não é gerenciado — por isso buscamos o original, alteramos os campos, e salvamos o gerenciado.

### JPA vs Hibernate
- **JPA** = especificação (interfaces e regras).
- **Hibernate** = implementação mais usada da JPA (quem executa de fato).

### Autenticação JWT — passo a passo
1. `POST /cadastros` → cria usuário com senha em BCrypt
2. `POST /login` → Spring verifica senha, `TokenService` gera JWT com validade de 2h
3. Requisições protegidas → `SecurityFilter` extrai o token do header `Authorization`, valida a assinatura com a secret key e registra o usuário no `SecurityContextHolder`
4. Rotas liberadas sem token: `/login`, `/cadastros`, `/swagger-ui/**`

### Autenticação vs Autorização
- **Autenticação** = Quem é você? → verificação de identidade (login/senha → token)
- **Autorização** = O que você pode fazer? → controle de permissões por papel (ROLE)

### JWT vs Sessão
- **JWT** = stateless, servidor não armazena nada, escala horizontalmente com facilidade.
- **Sessão** = stateful, servidor guarda estado em memória, dificulta escalar.

### Swagger vs OpenAPI
- **OpenAPI** = especificação (o formato de documentação).
- **Swagger** = ferramentas que implementam a especificação (UI, geração de código, etc).

### `@PrePersist`
Método executado automaticamente **antes de cada INSERT** no banco. Usado aqui para definir o status padrão `MATRICULADO`.

### `Optional<T>`
Wrapper que pode ou não conter um valor. Evita `NullPointerException`.
- `.isEmpty()` → true se não encontrou
- `.get()` → retorna o objeto (usar só após verificar que não está vazio)
- `.orElseThrow()` → retorna o objeto ou lança exceção

---

### Resposta pronta para entrevista / prova discursiva

> A aplicação foi desenvolvida com **Spring Boot** utilizando **JPA/Hibernate** para persistência em **MySQL**. O **Flyway** faz o versionamento do banco através de migrations. A autenticação e autorização são controladas pelo **Spring Security** usando **JWT**, mantendo a API **stateless** — o servidor não armazena sessão e cada requisição carrega seu próprio token. A documentação e os testes dos endpoints são disponibilizados pelo **Swagger/OpenAPI**.
