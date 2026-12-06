# Revisão de Exceções em Java — Projeto Adopet (Alura)

Projeto do curso da Alura que estou usando pra **revisar e treinar tratamento de exceções** em Java/Spring Boot.

---

## ✅ O que já revisei

### 2. `try / catch`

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



