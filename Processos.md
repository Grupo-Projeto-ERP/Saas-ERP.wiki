# 🔄 Acordo de Versionamento de Branch e Processo

## 🌿 Estrutura de Branches

- `main`: contém sempre o código em produção ou pronto para release.
- `feature/<descrição>`: usada para desenvolvimento de novas funcionalidades.
- `bugfix/<descrição>`: usada para correções de bugs.

---

## 🏷️ Convenção de Nomes de Branches

- Use nomes descritivos e separados por hífen:
  - `feature/cadastro-usuario`
  - `bugfix/corrige-login-em-loop`
- Use o padrão: `iniciais/nome-da-branch`
  - Exemplo: `fo/cadastro-usuario`, `jp/ajuste-layout-login`
- Utilize **hífens** para separar palavras.
- Evite o uso de acentos nos nomes das branchs
- Opcionalmente, inclua o ID da issue/tarefa:
  - `fo/123-cadastro-usuario`
- Mantenha os nomes curtos e descritivos, representando a intenção da mudança.

---

## 🔁 Processo de Desenvolvimento

1. **Criar a branch** a partir da `develop` ou `main` (conforme o fluxo).
2. **Commits pequenos e frequentes**, com mensagens claras.
3. **Abrir Pull Request (PR)** assim que possível, mesmo que incompleto (para facilitar revisões e comentários).
4. **Adicionar reviewers** responsáveis ou pares da squad.
5. **Fazer rebase da branch base** (ex: `develop`) antes de aprovar/mesclar o PR.
6. **Evitar merge direto para a `main`** — exceto em casos acordados (ex: `hotfix`).
7. **Não deletar branches antes da confirmação de deploy**, a menos que o time tenha um fluxo automatizado que garanta isso.

---

## ✍️ Boas Práticas de Commit

Escreva mensagens claras e objetivas:
- `feat: adiciona endpoint de autenticação`
- `fix: corrige erro no cálculo de frete`
- `refactor: reorganiza estrutura de diretórios`