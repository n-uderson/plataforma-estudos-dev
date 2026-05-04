# Guia de Contribuição

Obrigado por querer contribuir com a **Plataforma de Estudos Dev**! Este documento contém as diretrizes para garantir um fluxo de trabalho produtivo e organizado.

## 📋 Índice

- [Código de Conduta](#código-de-conduta)
- [Primeiros Passos](#primeiros-passos)
- [Fluxo de Trabalho](#fluxo-de-trabalho)
- [Padrões de Commit](#padrões-de-commit)
- [Pull Requests](#pull-requests)
- [Revisão de Código](#revisão-de-código)

## Código de Conduta

Este projeto segue o [Código de Conduta](CODE_OF_CONDUCT.md). Ao participar, espera-se que você siga este código.

## Primeiros Passos

1. Fork o repositório
2. Clone seu fork: `git clone https://github.com/seu-usuario/plataforma-estudos-dev.git`
3. Adicione o repositório original como remote upstream:
   ```bash
   git remote add upstream https://github.com/SoftwareHouse-Fortaleza/plataforma-estudos-dev.git
   ```
4. Crie uma branch para sua feature: `git checkout -b feature/nome-da-feature`
5. Instale as dependências:
   ```bash
   npm install
   ```

## Fluxo de Trabalho

1. **Sempre** atualize sua branch `main` antes de começar:
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. Desenvolva sua feature ou correção
3. Execute lint e testes antes de commitar:
   ```bash
   npm run lint
   npm run test
   ```
4. Commit suas mudanças usando o [Conventional Commits](https://www.conventionalcommits.org/)
5. Push para seu fork: `git push origin feature/nome-da-feature`
6. Abra um Pull Request

## Padrões de Commit

Usamos [Conventional Commits](https://www.conventionalcommits.org/):

| Prefixo | Uso |
|---------|-----|
| `feat:` | Nova funcionalidade |
| `fix:` | Correção de bug |
| `docs:` | Documentação |
| `style:` | Formatação, ponto e vírgula, etc |
| `refactor:` | Refatoração de código |
| `test:` | Adicionar ou corrigir testes |
| `chore:` | Tarefas de manutenção |

Exemplo: `feat(auth): adicionar login com GitHub OAuth`

## Pull Requests

- Preencha o template de PR
- Mantenha o PR focado em uma única feature/fix
- Inclua screenshots para mudanças visuais
- Atualize a documentação se necessário
- Aguarde a revisão de pelo menos 1 membro da equipe

## Revisão de Código

- Revise o código de forma construtiva e educativa
- Explique o "porquê" das sugestões
- Elogie soluções bem implementadas
- Verifique: testes, linting, segurança e boas práticas
