# Relatório: CRUD de Vagas de Estágio (Python + SQLite)

## 1. Como o projeto funciona

### Objetivo da aplicação e o que é um CRUD

A aplicação é um sistema bem simples, feito para rodar no terminal, que guarda vagas de estágio. Cada vaga tem um **título**, o nome da **empresa** e um **telefone** de contato. O usuário escolhe uma opção num menu e o programa cadastra, mostra, altera ou apaga vagas, e tudo fica guardado num arquivo de banco de dados chamado `vagas.db`, então os dados continuam lá mesmo depois de fechar o programa.

**CRUD** é a sigla das quatro operações básicas que quase todo sistema com banco de dados precisa fazer:

| Letra | Significa | Comando SQL | Função no projeto |
|---|---|---|---|
| **C** | Create (criar) | `INSERT` | `criar_vaga()` |
| **R** | Read (ler) | `SELECT` | `listar_vagas()` e `buscar_vaga()` |
| **U** | Update (atualizar) | `UPDATE` | `atualizar_vaga()` |
| **D** | Delete (apagar) | `DELETE` | `remover_vaga()` |

### O caminho que o dado percorre ao cadastrar uma vaga

Quando o usuário escolhe a opção **1 - Cadastrar**, acontece isto:

1. **Menu (`app.py`)**: o `main()` mostra as opções e lê o que foi digitado com `input()`. Como `'1'` está no dicionário `OPCOES`, ele chama a função `cadastrar(conexao)`.
2. **Leitura dos dados (`app.py`)**: o `cadastrar` chama `ler_dados()`, que pede título, empresa e telefone e usa `.strip()` para tirar espaços sobrando no começo e no fim.
3. **Chamada ao CRUD (`app.py` → `crud.py`)**: os três valores são enviados para `crud.criar_vaga(conexao, titulo, empresa, telefone)`.
4. **Montagem do SQL (`crud.py`)**: a função transforma o título em maiúsculas (`titulo.upper()`) e executa `INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)`, passando os valores separados do texto do comando.
5. **Validação (banco)**: antes de gravar, o SQLite confere as regras definidas no `schema.sql` (`NOT NULL` e `CHECK`). Se algo estiver errado, ele recusa e lança um erro.
6. **Gravação (`vagas.db`)**: se estiver tudo certo, a linha entra na tabela `vaga` e o `commit()` confirma a gravação no arquivo. O SQLite gera o `id` sozinho.
7. **Retorno**: `criar_vaga` devolve o `id` gerado (`cursor.lastrowid`) e o `app.py` mostra "Vaga cadastrada com o id X."

Resumindo o caminho: **teclado → menu (`app.py`) → `ler_dados()` → `crud.criar_vaga()` → SQL com `?` → regras do schema → arquivo `vagas.db`**.

### O papel de cada arquivo

- **`app.py`** é a parte que conversa com o usuário. Ele tem o menu, faz os `input()` e os `print()` e decide o que fazer com cada opção. Ele não escreve SQL. Ele também tem o `try/except` no `main()` que captura o `sqlite3.IntegrityError` e mostra uma mensagem amigável quando o banco recusa um dado.
- **`crud.py`** é a parte que conversa com o banco. Ele abre a conexão (`conectar`), cria a tabela (`criar_tabela`) e tem as cinco funções que executam o SQL (`criar_vaga`, `listar_vagas`, `buscar_vaga`, `atualizar_vaga`, `remover_vaga`). Assim o menu fica separado do acesso aos dados.
- **`sql/schema.sql`** define a **estrutura** do banco: cria a tabela `vaga` com as colunas e as regras de validação. O `crud.criar_tabela()` lê esse arquivo e executa quando o programa começa. Como usa `CREATE TABLE IF NOT EXISTS`, não dá problema se a tabela já existir.
- **`sql/dados_exemplo.sql`** tem cinco `INSERT` de vagas prontas, só para popular a tabela e testar. A aplicação não usa esse arquivo, ele é rodado à parte (por exemplo no DB Browser ou no `sqlite3`).
- **`sql/exercicios.sql`** é uma lista de exercícios de SQL para praticar `SELECT`, `INSERT`, `UPDATE`, `DELETE`, transações e chave estrangeira. Também não é usado pela aplicação.

Existe ainda o `test_crud.py`, com testes automáticos que usam um banco em memória (`:memory:`). Ele confere se cada função do CRUD funciona, inclusive se o banco recusa dados inválidos.

---

## 2. Exemplo de execução

Rodei a aplicação com `python src/app.py` (o menu foi repetido várias vezes, então abaixo deixei só o que importa de cada passo).

### Passo 1: cadastrar a primeira vaga

```
Opção: 1
Título: Desenvolvedor Python
Empresa: Tech Campinas
Telefone (DDD 19): 19 3333-1000
Vaga cadastrada com o id 1.
```

*O programa gravou a vaga no banco e devolveu o id 1, que o próprio banco escolheu.*

![Passo 1: cadastrando a primeira vaga](imagens/passo1_cadastrar_vaga1.png)

### Passo 2: cadastrar a segunda vaga

```
Opção: 1
Título: Suporte Tecnico
Empresa: Help Desk Ltda
Telefone (DDD 19): 19 3333-2000
Vaga cadastrada com o id 2.
```

*Mesma operação, e dessa vez o id gerado foi o 2.*

![Passo 2: cadastrando a segunda vaga](imagens/passo2_cadastrar_vaga2.png)

### Passo 3: listar as vagas

```
Opção: 2
[1] DESENVOLVEDOR PYTHON | Tech Campinas | 19 3333-1000
[2] SUPORTE TECNICO | Help Desk Ltda | 19 3333-2000
```

*Mostrou todas as vagas ordenadas pelo id. Repare que os títulos aparecem em maiúsculas, porque o `criar_vaga` aplica `upper()`.*

![Passo 3: listando as vagas](imagens/passo3_listar.png)

### Passo 4: atualizar a vaga 2 (troquei o telefone)

```
Opção: 4
ID da vaga: 2
Título: Suporte Tecnico
Empresa: Help Desk Ltda
Telefone (DDD 19): 19 3333-9999
Vaga atualizada.
```

*Alterou os dados da vaga de id 2. O programa pede todos os campos de novo, mesmo que só um tenha mudado.*

![Passo 4: atualizando a vaga 2](imagens/passo4_atualizar.png)

Conferindo com uma nova listagem:

```
Opção: 2
[1] DESENVOLVEDOR PYTHON | Tech Campinas | 19 3333-1000
[2] SUPORTE TECNICO | Help Desk Ltda | 19 3333-9999
```

![Passo 4: listagem depois da atualização](imagens/passo4b_listar_apos_atualizar.png)

### Passo 5: remover a vaga 1

```
Opção: 5
ID da vaga: 1
Vaga removida.
```

*Apagou a vaga de id 1 do banco.*

![Passo 5: removendo a vaga 1](imagens/passo5_remover.png)

### Passo 6: listar de novo para confirmar

```
Opção: 2
[2] SUPORTE TECNICO | Help Desk Ltda | 19 3333-9999
```

*Agora só sobrou a vaga 2, com o telefone já atualizado, o que mostra que o cadastro, a atualização e a remoção funcionaram.*

![Passo 6: listagem final](imagens/passo6_listar_final.png)

Para confirmar que os dados estão mesmo gravados no arquivo `vagas.db`, e não só na tela, consultei o banco direto:

![Conteúdo do vagas.db consultado fora da aplicação](imagens/passo7_conteudo_vagas_db.png)

---

## 3. Explicação de uma função: `criar_vaga`

Escolhi a `criar_vaga`, que é o **C** do CRUD.

```python
def criar_vaga(conexao, titulo, empresa, telefone):
    sql = 'INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)'
    cursor = conexao.execute(sql, (titulo.upper(), empresa, telefone))
    conexao.commit()
    return cursor.lastrowid
```

### O comando SQL e o que cada parte faz

```sql
INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)
```

- `INSERT INTO vaga`: diz que queremos **inserir uma nova linha** na tabela `vaga`.
- `(titulo, empresa, telefone)`: lista as **colunas** que vamos preencher. O `id` não está aí de propósito, porque ele é `AUTOINCREMENT` e o SQLite cria sozinho.
- `VALUES (?, ?, ?)`: são os **valores** que vão em cada coluna, na mesma ordem. Cada `?` é um espaço reservado que será preenchido depois.

Na linha `conexao.execute(sql, (titulo.upper(), empresa, telefone))`, os três valores entram nos três `?` em ordem. O título passa por `.upper()` antes, por isso fica sempre em maiúsculas no banco. Depois o `commit()` confirma a gravação no arquivo. Sem ele a alteração ficaria pendente e poderia se perder.

### Por que usar `?` em vez de colar os valores no texto do SQL

Porque colar o texto (com f-string ou `+`) abre a porta para **SQL injection**: uma entrada poderia alterar a estrutura ou o significado de um comando SQL. Em consultas que incluem condições, por exemplo, uma entrada como ` ' OR '1'='1 ` pode modificar a condição se for concatenada diretamente ao SQL. No caso específico do `sqlite3.execute()` usado aqui, uma tentativa de enviar várias instruções de uma vez, como um `DROP TABLE` após o `INSERT`, é rejeitada por `execute()`; por isso, aquele exemplo não apagaria a tabela nesse projeto. O risco geral de concatenar dados continua existindo em comandos suscetíveis a alteração de lógica.

Com os marcadores `?`, o SQLite recebe o **comando** e os **valores** em separado, e o que veio do usuário é tratado como dado, não como parte do SQL. O teste `test_sql_injection_e_gravado_como_texto` verifica que uma entrada com aparência de SQL é gravada como texto e que a tabela continua existindo. Os `?` também tratam aspas e caracteres especiais, então um nome como `D'Ávila` não quebra o comando.

### O que a função devolve e como o `app.py` usa

Ela devolve `cursor.lastrowid`, que é o **id** que o banco acabou de gerar para a vaga nova. No `app.py`, a função `cadastrar` guarda esse valor e mostra para o usuário:

```python
novo_id = crud.criar_vaga(conexao, *ler_dados())
print(f'Vaga cadastrada com o id {novo_id}.')
```

Se o banco recusar os dados, a função não chega a devolver nada. O `execute` lança um `sqlite3.IntegrityError` e a linha do `print` nem executa. Esse erro sobe até o `main()`, que o captura no `try/except` e mostra "O banco recusou os dados: ...".

---

## 4. O easter egg 🥚

### Como provoquei

Testei cadastros com dados fora do comum, com a dica sobre empresa e telefone. Esses foram os resultados:

| Título | Empresa | Telefone | Resultado |
|---|---|---|---|
| Vaga teste | `AB` | 19 1111-1111 | **Recusado** (`length(empresa) >= 3`) |
| Vaga teste | Empresa Legal | `11 1111-1111` | **Recusado** (`telefone LIKE '19%'`) |
| Vaga teste | *(vazio)* | 19 1111-1111 | **Recusado** (`length(empresa) >= 3`) |
| Vaga teste | empresa legal | `1999 9999` | Aceito (id 3) |
| *(vazio)* | empresa legal | 19 1111-1111 | Aceito (id 4) |

Como o banco `vagas.db` já continha a vaga de id 2 da demonstração anterior, os novos cadastros receberam os ids 3 e 4. A vaga de id 2 permaneceu na tabela; as tentativas recusadas não criaram registros.

Saída do terminal dos casos recusados:

```
Título: Vaga teste
Empresa: AB
Telefone (DDD 19): 19 1111-1111
O banco recusou os dados: CHECK constraint failed: length(empresa) >= 3
```

![Empresa com 2 caracteres recusada](imagens/egg1_empresa_curta.png)

```
Título: Vaga teste
Empresa: Empresa Legal
Telefone (DDD 19): 11 1111-1111
O banco recusou os dados: CHECK constraint failed: telefone LIKE '19%'
```

![Telefone com DDD 11 recusado](imagens/egg2_ddd_invalido.png)

Empresa vazia também é recusada, pois tem 0 caracteres:

![Empresa vazia recusada](imagens/egg3_empresa_vazia.png)

E os dois casos que passaram, o telefone `1999 9999` e o título vazio:

![Telefone 1999 9999 aceito](imagens/egg4_telefone_1999_aceito.png)

![Título vazio aceito](imagens/egg5_titulo_vazio_aceito.png)

Listagem final: a vaga 2 já existente e os dois cadastros aceitos aparecem; as tentativas recusadas não foram gravadas:

![Listagem final do teste do easter egg](imagens/egg6_listagem_final.png)

### Onde a regra está definida e como é escrita

A regra está no arquivo **`sql/schema.sql`**, dentro do `CREATE TABLE`, como restrições (*constraints*) das colunas:

```sql
empresa  TEXT NOT NULL CHECK (length(empresa) >= 3),
telefone TEXT NOT NULL CHECK (telefone LIKE '19%')
```

Ou seja, a regra está no **banco de dados** e não no código Python. O `CHECK` funciona como um teste: o banco avalia a condição para cada linha e, se o resultado for falso, a linha não entra na tabela.

### O que é exigido de cada campo

- **Empresa**: não pode ser nula (`NOT NULL`) e precisa ter **pelo menos 3 caracteres** (`length(empresa) >= 3`). Por isso `AB` e o texto vazio são recusados, e `Empresa` ou `DataSoft` passam.
- **Telefone**: não pode ser nulo e precisa **começar com `19`** (`LIKE '19%'`, onde o `%` significa "qualquer coisa depois"). O `19` é o DDD de Campinas, e por isso o prompt do programa diz "Telefone (DDD 19)". Um telefone com DDD 11 é recusado.
- **Título**: só tem `NOT NULL`, sem nenhum `CHECK`.

Observações que descobri testando:

1. O `LIKE '19%'` só confere se o texto **começa com "19"**. Ele não verifica se é um telefone de verdade, então `1999 9999` foi aceito (inclusive nem tem o formato com DDD). A regra garante o prefixo e mais nada.
2. O título vazio foi aceito. O `NOT NULL` só barra o valor **nulo** (ausente), e uma string vazia `''` não é nulo. Como o `app.py` sempre envia um texto (mesmo vazio), a regra não pega esse caso.

### O que acontece com a aplicação quando a regra é violada

O SQLite lança um **`sqlite3.IntegrityError`** na hora do `INSERT` (ou do `UPDATE`) em `crud.py`. A função não chega ao `commit()`, então **nada é gravado**. O erro sobe até o `main()` do `app.py`, onde este trecho o captura:

```python
try:
    OPCOES[escolha][1](conexao)
except sqlite3.IntegrityError as erro:
    print(f'O banco recusou os dados: {erro}')
```

Por isso o programa **não fecha com erro**: ele mostra a mensagem, volta para o menu e o usuário pode tentar de novo. O texto depois dos dois pontos (`CHECK constraint failed: length(empresa) >= 3`) vem do próprio SQLite e já diz qual condição foi violada.

### Por que vale a pena ter a regra no banco e não só no código

- **O banco é a última barreira.** Se a validação ficasse só no Python, qualquer outra coisa que escrevesse no banco (outro programa, um script, o DB Browser, um `INSERT` feito na mão) passaria por cima dela. Com o `CHECK`, o banco recusa o dado inválido não importa de onde ele venha. Isso aparece nos próprios exercícios, em que os `INSERT` com empresa `AB` ou DDD 11 também são recusados direto no SQL.
- **A regra fica em um lugar só.** Se a validação estivesse espalhada em vários programas, bastaria esquecer uma cópia para o problema voltar. No banco, ela vale para todo mundo.
- **Protege contra erro humano e bug.** Mesmo que alguém esqueça de validar no código, ou escreva uma validação errada, os dados continuam consistentes.
- **Os dados ficam confiáveis.** Quem for consultar o banco depois tem a garantia de que toda empresa tem nome com 3 letras ou mais e todo telefone começa com 19.

Isso não quer dizer que a validação no código seja inútil. Validar no Python também é bom, para dar uma mensagem mais clara ao usuário e economizar uma ida ao banco. O ideal é ter **as duas**: a do código para a experiência de uso e a do banco como garantia final.
