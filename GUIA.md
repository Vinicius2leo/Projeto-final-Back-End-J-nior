# Aluno Online API — Como subir e usar

---

## O que você precisa ter instalado

Antes de começar, confirme que você tem esses dois programas no computador:

- **Docker Desktop** — para subir o banco de dados
- **VSCode** com as extensões:
  - **Extension Pack for Java** (da Microsoft)
  - **Spring Boot Extension Pack** (da VMware/Broadcom)

Se não tiver as extensões, abra o VSCode, clique no ícone de blocos no lado esquerdo (Extensions), pesquise cada nome acima e clique em **Install**.

---

## Passo 1 — Subir o banco de dados

O projeto precisa de um banco MySQL rodando. Você vai iniciar só o banco (não a aplicação inteira) pelo terminal.

**1.1.** Abra o terminal na pasta raiz do projeto (onde fica o arquivo `docker-compose.yml`).

**1.2.** Execute o comando abaixo:

```bash
docker-compose up db
```

> Isso inicia apenas o banco de dados MySQL. Você vai ver várias linhas rolando na tela — quando aparecer algo como `ready for connections`, o banco está pronto.

**1.3.** Deixe esse terminal aberto. Não feche enquanto estiver usando o projeto.

---

## Passo 2 — Abrir o projeto no VSCode

**2.1.** Abra o VSCode.

**2.2.** Vá em **File → Open Folder** e selecione a pasta `back-end-avancado-main` que está dentro do projeto.

**2.3.** Aguarde o VSCode carregar o projeto. Vai aparecer uma barrinha de progresso no rodapé — espere ela terminar.

---

## Passo 3 — Rodar a aplicação

**3.1.** No VSCode, procure na barra lateral esquerda o ícone do **Spring Boot Dashboard** (parece uma folha com uma engrenagem).

**3.2.** Dentro do painel, você vai ver o projeto `aluno-online-api` listado. Clique no botão **Play (▶)** ao lado dele.

**3.3.** Aguarde a aplicação subir. No terminal interno do VSCode você vai ver o log do Spring Boot. Quando aparecer algo como:

```
Started ApiApplication in X seconds
```

a API está no ar.

---

## Passo 4 — Abrir o Swagger no VSCode

Com a aplicação rodando, o VSCode vai mostrar automaticamente a interface do Swagger direto na tela.

**4.1.** No **Spring Boot Dashboard**, clique no ícone de globo/navegador ao lado da aplicação em execução, ou acesse a URL que aparece no painel.

**4.2.** Uma aba vai abrir dentro do próprio VSCode com a interface do Swagger — é ela que você vai usar para fazer todas as requisições. Parece um site branco com uma lista de rotas coloridas.

> Se preferir abrir no navegador mesmo, acesse: `http://localhost:8080/swagger-ui/index.html`

---

## Passo 5 — Criar um usuário (só na primeira vez)

A API tem segurança com token. Antes de usar qualquer rota, você precisa criar um usuário e fazer login.

**5.1.** No Swagger, procure a seção **usuario-controller**.

**5.2.** Clique em **POST /cadastros**.

**5.3.** Clique em **Try it out** (botão que aparece no canto direito).

**5.4.** No campo que aparecer, apague o que está lá e coloque:

```json
{
  "login": "admin",
  "senha": "123456"
}
```

**5.5.** Clique em **Execute**.

**5.6.** Embaixo vai aparecer a resposta. Se o código for `201`, funcionou. Usuário criado!

---

## Passo 6 — Fazer login e pegar o token

**6.1.** No Swagger, procure a seção **autenticacao-controller**.

**6.2.** Clique em **POST /login**.

**6.3.** Clique em **Try it out**.

**6.4.** No campo, coloque:

```json
{
  "login": "admin",
  "senha": "123456"
}
```

**6.5.** Clique em **Execute**.

**6.6.** Na resposta (código `200`) vai aparecer um texto longo parecido com:

```json
{
  "tokenJWT": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**6.7.** Copie esse valor longo (só o texto dentro das aspas, sem as aspas).

---

## Passo 7 — Autorizar o Swagger com o token

**7.1.** No topo da página do Swagger, procure o botão **Authorize** (tem um ícone de cadeado).

**7.2.** Clique nele.

**7.3.** No campo que aparecer (**Value**), cole o token que você copiou.

**7.4.** Clique em **Authorize** e depois em **Close**.

> Pronto. Agora o Swagger vai mandar o token em todas as requisições automaticamente. Você não precisa repetir esse passo toda vez — só se o token expirar (ele dura 2 horas).

---

## Passo 8 — Fazendo as requisições

Agora é só usar normalmente. Abaixo está a ordem recomendada para cadastrar dados do zero.

### Criar um professor

1. Seção **professor-controller** → **POST /professores**
2. Clique em **Try it out**
3. Preencha:

```json
{
  "nomeCompleto": "João da Silva",
  "email": "joao@escola.com",
  "cpf": "123.456.789-00"
}
```

4. Execute — código `201` = criado com sucesso.

---

### Criar um aluno

1. Seção **aluno-controller** → **POST /alunos**
2. Clique em **Try it out**
3. Preencha:

```json
{
  "nomeCompleto": "Maria Souza",
  "email": "maria@email.com",
  "cpf": "987.654.321-00"
}
```

4. Execute — código `201` = criado com sucesso.

---

### Criar uma disciplina

> Você precisa ter criado um professor antes. Anote o `id` que voltou na resposta da criação do professor.

1. Seção **disciplina-controller** → **POST /disciplinas**
2. Clique em **Try it out**
3. Preencha (troque `1` pelo id do seu professor):

```json
{
  "nome": "Programação Web",
  "descricao": "Desenvolvimento de sistemas web",
  "cargaHoraria": 80,
  "professor": {
    "id": 1
  }
}
```

4. Execute — código `201` = criado com sucesso.

---

### Matricular um aluno em uma disciplina

> Você precisa ter o `id` do aluno e o `id` da disciplina criados antes.

1. Seção **matricula-aluno-controller** → **POST /matriculas**
2. Clique em **Try it out**
3. Preencha (troque os ids pelos seus):

```json
{
  "aluno": {
    "id": 1
  },
  "disciplina": {
    "id": 1
  }
}
```

4. Execute — código `201` = matriculado. O status começa como **MATRICULADO** automaticamente.

---

### Atualizar notas e status de uma matrícula

> Você precisa do `id` da matrícula criada.

1. Seção **matricula-aluno-controller** → **PUT /matriculas/{id}**
2. Clique em **Try it out**
3. No campo `id`, coloque o número da matrícula
4. No corpo, preencha:

```json
{
  "nota1": 7.5,
  "nota2": 8.0,
  "status": "APROVADO"
}
```

> Os valores possíveis de `status` são: `MATRICULADO`, `APROVADO`, `REPROVADO`, `TRANCADO`

5. Execute — código `204` = atualizado com sucesso (sem conteúdo na resposta, isso é normal).

---

### Consultar dados

Para qualquer entidade, você pode:

- **Listar tudo:** **GET /alunos**, **GET /professores**, **GET /disciplinas**, **GET /matriculas**
- **Buscar um só:** **GET /alunos/{id}** (coloque o número no campo id)

---

### Deletar

- **DELETE /alunos/{id}**, **DELETE /professores/{id}**, etc.
- Código `204` na resposta = deletado com sucesso.

---

## Resumo rápido

| O que fazer | Comando / Ação |
|---|---|
| Subir o banco | `docker-compose up db` no terminal |
| Rodar a API | Botão ▶ no Spring Boot Dashboard do VSCode |
| Abrir o Swagger | Ícone de globo no Spring Boot Dashboard (ou `http://localhost:8080/swagger-ui/index.html`) |
| Criar usuário | POST /cadastros |
| Fazer login | POST /login → copiar o token |
| Autorizar | Botão Authorize no topo do Swagger → colar o token |
| Criar dados | POST nas rotas de professores, alunos, disciplinas e matrículas |
