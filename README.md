# Revisão de Exceções em Java — Projeto Adopet (Alura)

Projeto do curso da Alura que estou usando pra **revisar e treinar tratamento de exceções** em Java/Spring Boot.

---

### Aula 02. `try / catch`

Serve pra **capturar** uma exceção e decidir o que fazer com ela, em vez de deixar o programa (ou a requisição) quebrar.

```java
try {
    // código que pode lançar exceção
} catch (TipoDaExcecao ex) {
    // o que fazer se der erro
}
```

- Só entra no `catch` se a exceção lançada for do tipo declarado (ou uma subclasse dele).
- Dá pra ter vários `catch` — do mais específico pro mais genérico.
- Existe também o `finally`, que sempre executa (deu erro ou não). Útil pra fechar recursos.

### 3. Tratando `EntityNotFoundException` no `AdocaoController`

**Problema:** ao tentar aprovar uma adoção com um `id` que não existe, a API devolvia **erro 500** (Internal Server Error) — o que é errado, porque o problema não é do servidor, é do cliente que mandou um id inválido.

**Solução:** capturar a exceção e devolver **404 NOT_FOUND** com uma mensagem amigável:

```java
@PutMapping("/aprovar")
@Transactional
public ResponseEntity<String> aprovar(@RequestBody @Valid AprovarAdocaoDTO dto) {
    try {
        this.service.aprovar(dto);
    } catch (EntityNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body("Adoção não encontrada!");
    }
    return ResponseEntity.ok().build();
}
```

**Por que a exceção acontece?**
No `AdocaoService`, é usado `adocaoRepository.getReferenceById(id)`. Esse método **não vai no banco na hora** — ele devolve uma "referência" (proxy). Só quando a gente acessa algum dado (ex: `adocao.marcarComoAprovada()`) é que o JPA busca no banco e, se não achar, lança `EntityNotFoundException`.


---

## Relembrando: códigos HTTP mais usados

| Código | Familia |
|-------:|------|
|Deu Certo  | 200 | 
| Erro do Cliente  | 400 |
|Erro na API  | 500 |


## Aula 02 aprendemos a:

Tratar exceções em uma API Spring Boot usando o Try-Catch;
Capturar e tratar exceções em uma classe Controller, devolvendo um ResponseEntity;
Utilizar o objeto de uma classe de Exceção para nos auxiliar na resposta da API.

## Aula 03 

- Ao explorar o tratamento de erros em Java e um passo fundamental para compreender como manter a estabilidade do código.
- Além do uso do bloco try-catch, a aula destaca a importância de lançar exceções específicas, como IllegalStateException
- e UnsupportedOperationException. Essas ferramentas são essenciais para validar cenários de negócio, garantindo que a 
- aplicação se comporte de maneira íntegra ao encontrar situações inesperadas ou estados inválidos.

- Outro ponto importante da aula é a otimização desse tratamento através do recurso Multi-Catch. Com ele, é possível 
- simplificar o código utilizando o operador pipe (|) para capturar múltiplas exceções em um único bloco catch. Isso 
- torna a estruturação dos tratamentos mais limpa e eficiente, facilitando a organização quando diferentes tipos de 
- problemas podem ocorrer no mesmo trecho de código. Dominar essas formas de lançar e capturar exceções permite que a 
- aplicação seja muito mais resiliente e fácil de manter.

## Aula 04

- Criar nossa própria classe de exceção por meio do uso de herança das classes RuntimeException ou Exception;
- Lançar a exceção criada através das palavras reservadas throw new NomeDaClasseException;
- Diferenciar tipos de exceções, as checked e as unchecked (checadas e não-checadas):
- Checked são exceções que o compilador obriga uma forma de tratamento, como a IOException;
- Unchecked são exceções que o compilador não obriga uma forma de tratamento, como a conhecida NullPointerException.


## Aula 05 
-Criar um Controller Advice para lidar com exceções em nossa API;
-Capturar exceções de forma genérica na classe GlobalExceptionHandler, através da adição da anotação @ExceptionHandler(Exception.class) em um método.


