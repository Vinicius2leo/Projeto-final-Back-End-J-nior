# Aluno Online API — Guia passo a passo (bem mastigado)

Este guia ensina a subir o projeto **do zero**, mesmo que você nunca tenha
mexido com isso. É só seguir na ordem, sem pular passo.

> **Resumo do que vai acontecer:** você instala **um** programa (Docker),
> roda **um** comando, e abre **um** site no navegador. Só isso. Você
> **NÃO** precisa instalar Java, nem Maven, nem nada de programação — o
> Docker já faz tudo isso sozinho por dentro.

---

## Passo 0 — Instalar o Docker (só na primeira vez)

O Docker é o programa que monta o banco de dados e a aplicação pra você.

### Se você usa **Windows**:

1. Acesse: https://www.docker.com/products/docker-desktop/
2. Clique em **Download for Windows** e instale (vai clicando em *Next* / *OK*).
3. Quando ele pedir, **reinicie o computador**.
4. Abra o programa **Docker Desktop** e espere até aparecer escrito
   **"Engine running"** (ou a baleia ficar verde) no canto inferior esquerdo.

> ⚠️ O Docker Desktop **precisa estar aberto** toda vez que você for usar o
> projeto. Se ele estiver fechado, nada vai funcionar.

### Se você usa **Linux**:

Abra o terminal e rode:

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-plugin
sudo systemctl enable --now docker
```

### Como saber se instalou certo:

Abra o terminal (no Windows: **PowerShell**) e digite:

```bash
docker --version
```

Se aparecer algo como `Docker version 2x.x.x`, está tudo certo. ✅

---

## Passo 1 — Abrir o terminal na pasta certa

> **Atenção:** o comando precisa rodar na pasta onde fica o arquivo
> `docker-compose.yml`. No nosso projeto é a pasta **raiz** (a de fora),
> **NÃO** a pasta `back-end-avancado-main`.

**Jeito fácil pelo VSCode:**

1. Abra o VSCode.
2. **File → Open Folder** e escolha a pasta raiz do projeto
   (a que tem dentro dela: `docker-compose.yml`, `GUIA.md`, `README.md` e a
   pasta `back-end-avancado-main`).
3. No menu de cima, vá em **Terminal → New Terminal**. Um terminal vai abrir
   na parte de baixo do VSCode, já na pasta certa.

---

## Passo 2 — Subir TUDO com um comando só

No terminal que você abriu, digite (ou copie e cole) este comando e aperte **Enter**:

```bash
docker compose up --build
```

> 💡 Se der erro dizendo "command not found" ou "comando não encontrado",
> tente com hífen: `docker-compose up --build`

**O que vai acontecer:**

- Na **primeira vez**, o Docker vai baixar e montar tudo. Isso demora
  **alguns minutos** (pode passar de 5). É normal! Vai aparecer um monte de
  texto rolando na tela — não precisa entender nada disso.
- Nas próximas vezes, vai ser bem mais rápido (segundos).

**Como saber que ficou pronto:** espere até aparecer no terminal uma linha
parecida com esta:

```
Started ApiApplication in 12.345 seconds
```

Quando ver isso, **a API está no ar!** 🎉

> ⚠️ **NÃO feche esse terminal.** Enquanto você estiver usando o projeto, ele
> precisa ficar aberto e rodando. (Se você fechar, a API desliga.)

---

## Passo 3 — Abrir o Swagger no navegador

O Swagger é uma **página de internet** onde você testa a API clicando em
botões, sem precisar programar nada.

> ❗ **Mito comum:** o Swagger **NÃO** abre sozinho dentro do VSCode. Ele é
> uma página web — você abre ele no **navegador** (Chrome, Edge, Firefox...).
> Era por isso que "não dava certo" antes.

**Como abrir:**

1. Abra o seu navegador (Chrome, Edge, etc.).
2. Na barra de endereço lá em cima, digite e aperte Enter:

```
http://localhost:8080/swagger-ui/index.html
```

Vai abrir uma página branca com várias rotas coloridas. **Esse é o Swagger.** ✅

> Quer ver dentro do VSCode mesmo? Aperte `Ctrl+Shift+P`, digite
> **`Simple Browser: Show`**, aperte Enter e cole a URL acima. Funciona, mas
> às vezes o visual fica bugado — por isso recomendamos o navegador normal.

---

## Passo 4 — Criar um usuário (só na primeira vez)

A API é protegida por senha (token). Antes de usar qualquer coisa, você cria
um usuário.

1. No Swagger, ache a seção **usuario-controller** e clique em **POST /cadastros**.
2. Clique no botão **Try it out** (canto direito).
3. Apague o que estiver no campo e cole **exatamente** isto:

```json
{
  "login": "admin",
  "senha": "123456"
}
```

4. Clique no botão azul **Execute**.
5. Logo abaixo, se aparecer o código **`201`**, deu certo! Usuário criado. ✅

---

## Passo 5 — Fazer login e copiar o token

1. No Swagger, ache a seção **autenticacao-controller** e clique em **POST /login**.
2. Clique em **Try it out**.
3. Cole o mesmo login e senha:

```json
{
  "login": "admin",
  "senha": "123456"
}
```

4. Clique em **Execute**.
5. Na resposta (código **`200`**) vai aparecer um textão assim:

```json
{
  "tokenJWT": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOi..."
}
```

6. **Copie só o texto de dentro das aspas** (aquele monte de letras), **sem as aspas**.

---

## Passo 6 — Destrancar o cadeado (Authorize)

1. Lá no **topo** da página do Swagger, clique no botão **Authorize**
   (tem um cadeado 🔒).
2. No campo **Value**, **cole o token** que você copiou.
3. Clique em **Authorize** e depois em **Close**.

> Pronto! Agora o cadeado fica fechado e o Swagger manda o token sozinho em
> tudo. Você só precisa repetir isso se o token expirar (ele dura **2 horas**)
> ou se você reiniciar o projeto.

---

## Passo 7 — Usando a API (na ordem certa)

Faça **nesta ordem**, porque uns dependem dos outros. Sempre clique em
**Try it out** antes e **Execute** depois.

### 7.1 — Criar um professor

Seção **professor-controller → POST /professores**:

```json
{
  "nomeCompleto": "João da Silva",
  "email": "joao@escola.com",
  "cpf": "123.456.789-00"
}
```

✅ Código **`201`** = criado. **Anote o `id`** que voltou na resposta (ex: `1`).

### 7.2 — Criar um aluno

Seção **aluno-controller → POST /alunos**:

```json
{
  "nomeCompleto": "Maria Souza",
  "email": "maria@email.com",
  "cpf": "987.654.321-00"
}
```

✅ Código **`201`** = criado. **Anote o `id`** do aluno.

### 7.3 — Criar uma disciplina (precisa de um professor)

Seção **disciplina-controller → POST /disciplinas**.
Troque o `1` pelo `id` do professor que você anotou:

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

✅ Código **`201`** = criado. **Anote o `id`** da disciplina.

### 7.4 — Matricular o aluno na disciplina

Seção **matricula-aluno-controller → POST /matriculas**.
Troque os números pelos `id` do **aluno** e da **disciplina**:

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

✅ Código **`201`** = matriculado. O status já entra como **MATRICULADO**
sozinho. **Anote o `id`** da matrícula (veja em **GET /matriculas**).

### 7.5 — Lançar notas e mudar o status da matrícula

Seção **matricula-aluno-controller → PUT /matriculas/{id}**.

1. No campo **id** (em cima), coloque o número da matrícula.
2. No corpo, mande **as notas E o status juntos**:

```json
{
  "nota1": 7.5,
  "nota2": 8.0,
  "status": "APROVADO"
}
```

> ⚠️ **IMPORTANTE:** sempre mande os **três** campos (`nota1`, `nota2` e
> `status`) juntos. Se você esquecer o `status`, ele apaga e fica vazio. Se
> esquecer uma nota, ela some também. O PUT troca tudo pelo que você enviar.

> Valores aceitos em `status`: `MATRICULADO`, `APROVADO`, `REPROVADO`, `TRANCADO`
> (tem que ser **maiúsculo**, igualzinho).

✅ Código **`204`** = atualizado (não volta texto nenhum, e isso é normal).

---

## Passo 8 — Consultar e apagar coisas

- **Listar tudo:** `GET /alunos`, `GET /professores`, `GET /disciplinas`, `GET /matriculas`
- **Buscar um só:** `GET /alunos/{id}` (coloque o número no campo `id`)
- **Apagar:** `DELETE /alunos/{id}`, `DELETE /professores/{id}`, etc.
  → código **`204`** = apagado.

---

## Como desligar o projeto

Quando terminar de usar:

- **Jeito rápido:** vá no terminal que está rodando e aperte **`Ctrl + C`**.
- **Para desligar e limpar de verdade**, rode (na pasta raiz):

```bash
docker compose down
```

> Da próxima vez é só repetir o **Passo 2** (`docker compose up --build`) que
> tudo volta. Os dados que você cadastrou ficam salvos no banco.

---

## Resumão (cola rápida)

| O que fazer | Como |
|---|---|
| Instalar (1ª vez) | Baixar e abrir o **Docker Desktop** |
| Ligar tudo | `docker compose up --build` na pasta raiz, e esperar "Started ApiApplication" |
| Abrir o Swagger | Navegador → `http://localhost:8080/swagger-ui/index.html` |
| Criar usuário | **POST /cadastros** com login e senha |
| Pegar o token | **POST /login** → copiar o `tokenJWT` |
| Destrancar | Botão **Authorize** no topo → colar o token |
| Cadastrar dados | professores → alunos → disciplinas → matrículas (nessa ordem) |
| Desligar | `Ctrl + C` no terminal, ou `docker compose down` |

---

## Se der algum problema (socorro!)

| Problema | O que fazer |
|---|---|
| "command not found" no `docker compose` | Use `docker-compose up --build` (com hífen). |
| Erro de conexão / página não abre | O Docker Desktop está **aberto**? O terminal do Passo 2 ainda está **rodando**? |
| `http://localhost:8080` não carrega | Espere aparecer "Started ApiApplication" no terminal — pode ainda estar subindo. |
| Erro **`403`** em alguma rota | Você esqueceu de fazer o **Authorize** (Passo 6) ou o token expirou (faça login de novo). |
| "port is already allocated" (porta ocupada) | Já tem algo usando a porta 8080 ou 3306. Feche o outro programa ou rode `docker compose down` e tente de novo. |
| Quero começar do zero (apagar tudo) | `docker compose down -v` apaga **inclusive os dados** do banco. |
