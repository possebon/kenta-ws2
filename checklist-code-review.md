# Checklist de code review de segurança

**Entregável do WS2.** Versão inicial para a Kenta adaptar ao seu padrão (.NET + React).

Como usar:

- **🔴 Bloqueante:** o PR não entra até corrigir.
- **🟡 Recomendação:** comentar, pode virar tarefa separada.
- Marque só o que se aplica ao PR. Um PR de CSS não precisa da seção de banco.

---

## 1. Autorização (API1, API3, API5 · A01)

- [ ] 🔴 Todo endpoint que recebe um **id** confere se o objeto pertence ao usuário (ou ao tenant) logado?
- [ ] 🔴 Objeto de outro usuário responde **404**, igual a objeto inexistente?
- [ ] 🔴 Endpoint administrativo exige papel de admin, e não só login?
- [ ] 🔴 O corpo da requisição entra em um **DTO** só com os campos editáveis? Nada de bind direto na entidade, `PopulateObject` ou `TryUpdateModel` sem lista de campos.
- [ ] 🟡 A resposta usa um **DTO de saída**, sem campos internos (senha, flags, ids de outros sistemas)?

## 2. Entrada e injeção (A05)

- [ ] 🔴 SQL só com parâmetros. Nada de `+` ou interpolação em `FromSqlRaw` / `SqlCommand`.
- [ ] 🔴 Nada de `dangerouslySetInnerHTML` com dado do usuário no React. Se inevitável, DOMPurify.
- [ ] 🔴 Entrada do usuário não vira caminho de arquivo, comando de shell ou URL de chamada externa sem lista do que é permitido.
- [ ] 🟡 Validação na borda (DataAnnotations ou FluentValidation), com tamanho máximo nos textos.

## 3. Autenticação e abuso (API2, API4 · A07)

- [ ] 🔴 Login, reset de senha e envio de código têm **rate limit**?
- [ ] 🔴 Token ou código de reset gerado com `RandomNumberGenerator`, nunca com `Random`?
- [ ] 🟡 Listagens têm paginação com tamanho máximo?
- [ ] 🟡 Chamadas externas têm timeout?

## 4. Dados sensíveis e logs (A04, A09)

- [ ] 🔴 Nenhum **log** com senha, token, connection string, CPF completo ou cartão.
- [ ] 🔴 Nenhum **secret** no código, no `appsettings.json` versionado ou no `.env` versionado.
- [ ] 🔴 Senha guardada com hash forte (PBKDF2, BCrypt, Argon2). Nunca MD5 ou SHA1.
- [ ] 🟡 Eventos de segurança são logados: falha de login, acesso negado, mudança de permissão.

## 5. Dependências (A03)

- [ ] 🔴 Pacote novo ou atualizado **sem CVE alta ou crítica** (`dotnet list package --vulnerable`, `npm audit`).
- [ ] 🟡 Pacote novo é mantido (último release há menos de 1 ano) e é o pacote oficial (cuidado com nomes parecidos).
- [ ] 🟡 Versão fixa, sem `*` ou faixa aberta.

## 6. Configuração e erros (A02, A10)

- [ ] 🔴 Erro devolvido ao cliente **sem stack trace** nem mensagem interna.
- [ ] 🔴 Swagger e páginas de debug desligados em produção.
- [ ] 🔴 CORS com lista de origens, nunca `*` em API autenticada.
- [ ] 🟡 Exceção não deixa a operação "meio feita" nem libera acesso por falha (fail closed).

---

## O que automatizar no pipeline

| Verificação | Ferramenta | Bloqueia o merge? |
|---|---|---|
| Testes funcionais e de autorização | `dotnet test` | Sim |
| SAST | Semgrep (`p/default`) ou CodeQL | Sim, para severidade alta |
| Dependências vulneráveis | `dotnet list package --vulnerable`, `npm audit --audit-level=high` | Sim, para alta e crítica |
| Secrets | gitleaks (WS3) | Sim |

Os itens de **autorização** (seção 1) quase nunca são achados por ferramenta. Eles dependem de quem revisa e de testes como os do sandbox.

---

## Modelo de comentário

```text
[SEGURANÇA] <nome da falha> — 🔴 bloqueante
Risco: <o que um atacante consegue fazer, em uma frase>
Correção: <o que mudar>
Referência: <OWASP API1:2023, A05:2025, ...>
```
