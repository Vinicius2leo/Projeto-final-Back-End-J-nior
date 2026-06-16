# RESUMO RÁPIDO — Back-End II (Aluno Online API)

## STACK
Spring Boot 3 · JPA/Hibernate · MySQL · Flyway · Spring Security · JWT · Swagger (SpringDoc)

---

## ARQUITETURA EM CAMADAS
```
Request → Controller → Service → Repository → Banco (MySQL)
```
- **Controller** → recebe HTTP, define rota e status code
- **Service** → regra de negócio, validações
- **Repository** → interface que herda `JpaRepository`, acessa o banco
- **Model** → entidade JPA mapeada pra tabela

---

## ENTIDADES (Models)

| Classe | Tabela | Campos |
|---|---|---|
| `Aluno` | aluno | id, nomeCompleto, email, cpf |
| `Professor` | professor | id, nomeCompleto, email, cpf |
| `Disciplina` | disciplina | id, nome, descricao, cargaHoraria, professor (FK) |
| `MatriculaAluno` | matricula_aluno | id, aluno (FK), disciplina (FK), nota1, nota2, status |
| `Usuario` | usuarios | id, login, senha (bcrypt) |

**Relações:**
- `Disciplina` tem `@ManyToOne` → Professor
- `MatriculaAluno` tem `@ManyToOne` → Aluno e `@ManyToOne` → Disciplina

---

## ANOTAÇÕES JPA IMPORTANTES

| Anotação | Pra que serve |
|---|---|
| `@Entity` | transforma a classe em tabela |
| `@Table(name="x")` | define o nome da tabela |
| `@Id` + `@GeneratedValue` | chave primária auto-incremento |
| `@ManyToOne` | N pra 1 (ex: muitas disciplinas, 1 professor) |
| `@JoinColumn(name="x_id")` | nome da FK na tabela |
| `@Enumerated(EnumType.STRING)` | salva enum como texto no banco |
| `@PrePersist` | executa antes de salvar — usado pra setar status padrão |

---

## ENUM — MatriculaStatusEnum
```
MATRICULADO → APROVADO / REPROVADO / TRANCADO
```
`@PrePersist` no MatriculaAluno seta `MATRICULADO` automaticamente se `status == null`

---

## FLYWAY (migrations)
Arquivos em `resources/db/migration/`, nomeados `V1__...sql`, `V2__...sql`  
Roda na ordem numerada ao subir a aplicação. **Não editar migration já executada.**

| Migration | O que cria |
|---|---|
| V1 | tabela `usuarios` |
| V2 | tabela `professor` |
| V3 | tabela `aluno` |
| V4 | tabela `disciplina` (FK → professor) |
| V5 | tabela `matricula_aluno` (FK → aluno, disciplina) |

---

## ENDPOINTS

### /alunos
| Verbo | Rota | Status | O que faz |
|---|---|---|---|
| POST | /alunos | 201 | cria aluno |
| GET | /alunos | 200 | lista todos |
| GET | /alunos/{id} | 200 | busca por id |
| PUT | /alunos/{id} | 204 | atualiza |
| DELETE | /alunos/{id} | 204 | deleta |

*(Professor e Disciplina seguem o mesmo padrão)*

### /matriculas
Igual ao padrão acima + lógica de relacionamento (valida se aluno e disciplina existem)

### /login → POST — retorna `{ "tokenJWT": "..." }`
### /cadastros → POST — cria usuário (senha criptografada com BCrypt)

---

## SPRING SECURITY + JWT

**Fluxo completo:**
1. Cliente faz `POST /cadastros` → cria usuário com senha BCrypt
2. Cliente faz `POST /login` → recebe token JWT
3. Toda requisição seguinte manda `Authorization: Bearer <token>` no header
4. `SecurityFilter` intercepta, valida o token, autentica no `SecurityContextHolder`

**Classes chave:**

| Classe | Papel |
|---|---|
| `SecurityConfigurations` | configura CSRF off, sessão STATELESS, rotas liberadas |
| `SecurityFilter` | `OncePerRequestFilter` — lê o token do header e autentica |
| `TokenService` | gera e valida JWT com `com.auth0:java-jwt`, expira em 2h |
| `AutenticacaoService` | implementa `UserDetailsService`, carrega usuário do banco |
| `Usuario` | implementa `UserDetails`, tem `login` e `senha` |

**Rotas liberadas (sem token):**
```
/login, /cadastros, /swagger-ui/**, /v3/api-docs/**
```
Tudo mais → autenticado

**Token JWT:**
- Algoritmo: `HMAC256` com secret do `application.properties`
- Issuer: `"API Aluno Online"`
- Subject: login do usuário
- Expira: 2 horas

---

## TRATAMENTO DE ERROS — TratadorDeErros

```java
@RestControllerAdvice  // intercepta exceções de todos os controllers
```

| Exceção | Resposta |
|---|---|
| `EntityNotFoundException` | 404 Not Found |
| `MethodArgumentNotValidException` | 400 + lista de campos inválidos |
| `ResponseStatusException` | HTTP definido na hora do throw |

No Service, quando não acha no banco:
```java
throw new ResponseStatusException(HttpStatus.NOT_FOUND, "mensagem");
```

---

## SWAGGER / OpenAPI

- URL: `http://localhost:8080/swagger-ui.html`
- Configurado em `SpringDocConfigurations` com esquema `bearer-key` (JWT)
- Permite testar endpoints com autenticação direto pelo browser

---

## LOMBOK (anotações nos Models)

| Anotação | Gera |
|---|---|
| `@Data` | getters, setters, equals, hashCode, toString |
| `@NoArgsConstructor` | construtor sem args |
| `@AllArgsConstructor` | construtor com todos os args |

---

## PADRÃO DO SERVICE (como funciona o update)
```
1. busca no banco por id
2. se vazio → lança ResponseStatusException 404
3. se achou → pega o objeto, seta os campos novos, salva
```

---

## PALAVRAS-CHAVE PRA FALAR NA PROVA

- **REST API** = comunicação via HTTP com JSON
- **JPA** = abstração pra banco de dados relacional em Java
- **Hibernate** = implementação do JPA (faz o SQL por baixo)
- **STATELESS** = servidor não guarda sessão, cada request traz o token
- **BCrypt** = algoritmo de hash pra senha (não é reversível)
- **JWT** = token assinado que prova quem é o usuário
- **Flyway** = controla versão do banco com migrations SQL
- **@RestControllerAdvice** = captura exceções globalmente
- **@PrePersist** = hook que roda antes de persistir no banco
