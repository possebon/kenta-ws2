# WS2 — Exercícios do participante

**Workshop 2 · Código seguro: APIs e code review** · Hands-on de 37 minutos, em duplas.

Você precisa de: .NET SDK 10, Git, VS Code, conta no GitHub com acesso de escrita ao repositório sandbox.

---

## Passo 1 — Revisar o Pull Request (12 min)

1. No GitHub, abra o PR **"feat: API de pedidos e atualização de perfil"**.
2. Vá na aba **Files changed**.
3. Use o `checklist-code-review.md` para revisar.
4. Para cada falha, comente **na linha do código** com este formato:

```text
[SEGURANÇA] <nome da falha>
Risco: <o que um atacante consegue fazer>
Correção: <o que mudar>
```

Repare: os testes do PR estão **verdes**. Isso só prova que a API faz o que deve. Não prova que ela impede o que não deve.

**Meta:** o PR tem 5 falhas.

---

## Passo 2 — Provar com testes (5 min)

O facilitador vai liberar um branch com testes de segurança.

```bash
git clone https://github.com/possebon/kenta-seguranca-sandbox.git
cd kenta-seguranca-sandbox
git switch feature/pedidos-perfil
git switch -c dupla-<N>/correcoes        # troque <N> pelo número da dupla
git pull origin ws2/testes-seguranca

dotnet test --filter Categoria=Funcional   # 3 verdes: a API funciona
dotnet test --filter Categoria=Seguranca   # 4 vermelhos: a API é insegura
dotnet list src/Pedidos.Api package --vulnerable
```

Compare com os comentários que vocês fizeram no passo 1. Quais falhas vocês acharam? Quais não?

---

## Passo 3 — Segurança no pipeline (6 min)

1. Copie o arquivo do pipeline:

```bash
mkdir -p .github/workflows
curl -sSfo .github/workflows/seguranca.yml https://raw.githubusercontent.com/possebon/kenta-ws2/main/seguranca.yml
git add .github
git commit -m "ci: testes, SAST e dependências"
git push -u origin dupla-<N>/correcoes
```

2. No GitHub, abra um PR de `dupla-<N>/correcoes` para `feature/pedidos-perfil`.
3. Veja os 3 jobs rodarem. Enquanto rodam (~2 min), comece o passo 4.

| Job | O que faz | Resultado esperado agora |
|---|---|---|
| Testes | `dotnet test` | ❌ 4 testes de segurança falham |
| SAST (Semgrep) | Analisa o código em `src/` | ✅ Verde. Por quê? |
| Dependências | `dotnet list package --vulnerable` | ❌ Newtonsoft.Json 12.0.3 |

---

## Passo 4 — Corrigir BOLA e mass assignment (12 min)

Arquivo: `src/Pedidos.Api/Program.cs`.

### BOLA — `GET /pedidos/{id:int}`

- Hoje o endpoint devolve qualquer pedido pelo id.
- Receba o `ClaimsPrincipal user` como parâmetro do endpoint.
- Filtre pelo dono **dentro da busca**: `p.Id == id && p.UsuarioId == user.UsuarioId()`.
- Se não achar, `404`. Não use `403`: ele confirma que o pedido existe.

### Mass assignment — `PUT /usuarios/me`

- Hoje o endpoint copia **todo** o JSON para a entidade com `JsonConvert.PopulateObject`.
- Crie um record só com os campos editáveis:

```csharp
public record AtualizarPerfilRequest(string? Nome, string? Telefone);
```

- Receba esse record como parâmetro do endpoint, no lugar do `HttpRequest`.
- Atualize só os campos que vieram preenchidos (`!= null`).

### Validar e enviar

```bash
dotnet test
git commit -am "fix: BOLA e mass assignment"
git push
```

Pronto quando: `BOLA_...` e `MassAssignment_...` estão verdes **e** os 3 testes funcionais continuam verdes.

---

## Desafio extra — deixar o PR todo verde (até o WS3)

| Falha | Teste | Pista |
|---|---|---|
| Sem rate limit no login | `RateLimit_login_bloqueia_forca_bruta` | `builder.Services.AddRateLimiter`, `app.UseRateLimiter()`, `.RequireRateLimiting("login")`. 5 por minuto. |
| Senha no log | `Log_nao_registra_senha` | Registre a falha de login com o e-mail, nunca com a senha. |
| Dependência vulnerável | job "Dependências" | Depois do DTO, o Newtonsoft.Json não é mais usado. Remova do `.csproj` e o `using` do `Program.cs`. |

Pronto quando: os 3 jobs do pipeline ficam verdes.
