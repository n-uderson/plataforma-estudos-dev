# 🚀 Plataforma de Estudos Dev

Bem-vindos ao projeto oficial da nossa Software House! Este ecossistema está sendo desenvolvido para organizar trilhas de estudo, compartilhar recursos e fortalecer o portfólio de todos os membros.

## 🎯 Objetivo

Transformar a teoria da faculdade em prática real, simulando o ambiente de uma Software House profissional.

## 🛠️ Tecnologias

### Frontend
| Tecnologia | Uso |
|------------|-----|
| Next.js 15 | Framework React |
| TypeScript | Tipagem estática |
| TailwindCSS | Estilização |
| React Hook Form | Formulários |
| Zod | Validação |

### Backend
| Tecnologia | Uso |
|------------|-----|
| Node.js | Runtime |
| Express / NestJS | Framework |
| Prisma | ORM |
| Zod | Validação |
| JWT | Autenticação |

### Infraestrutura
| Tecnologia | Uso |
|------------|-----|
| Supabase | Banco de dados PostgreSQL |
| Vercel | Deploy Frontend |
| Railway/Render | Deploy Backend |
| GitHub Actions | CI/CD |

## 📁 Estrutura do Projeto

```
plataforma-estudos-dev/
├── apps/
│   ├── web/              # Frontend (Next.js)
│   └── api/              # Backend (Node.js)
├── packages/
│   ├── config/           # Configurações compartilhadas (eslint, prettier)
│   ├── ui/               # Componentes UI compartilhados
│   └── types/            # Tipos TypeScript compartilhados
├── docs/                 # Documentação
├── .github/              # Workflows e templates
└── README.md
```

## 🚀 Começando

### Pré-requisitos

- Node.js >= 20.x
- npm >= 10.x ou pnpm >= 9.x
- Git

### Instalação

1. Clone o repositório
   ```bash
   git clone https://github.com/SoftwareHouse-Fortaleza/plataforma-estudos-dev.git
   cd plataforma-estudos-dev
   ```

2. Instale as dependências
   ```bash
   npm install
   ```

3. Configure as variáveis de ambiente
   ```bash
   cp .env.example .env
   # Edite o .env com suas credenciais
   ```

4. Execute o projeto
   ```bash
   npm run dev
   ```

### Scripts Disponíveis

| Comando | Descrição |
|---------|-----------|
| `npm run dev` | Inicia todos os apps em modo desenvolvimento |
| `npm run build` | Build de produção |
| `npm run start` | Inicia em modo produção |
| `npm run lint` | Verifica linting e formatação |
| `npm run lint:fix` | Corrige problemas de linting automaticamente |
| `npm run test` | Executa os testes |
| `npm run type-check` | Verifica erros de TypeScript |

## 📖 Documentação

- [Roadmap](ROADMAP.md) - Plano de desenvolvimento
- [Contribuindo](CONTRIBUTING.md) - Como contribuir
- [Código de Conduta](CODE_OF_CONDUCT.md) - Nossas diretrizes

## 👥 Equipe

| Função | Nome |
|--------|------|
| Architect & Vision | Cezar Moreira |
| Tech Lead | Luan |

## 🤝 Contribuindo

Contribuições são bem-vindas! Leia o [guia de contribuição](CONTRIBUTING.md) para começar.

## 📄 Licença

Este projeto está licenciado sob a licença MIT. Veja [LICENSE](LICENSE) para mais detalhes.
