# 🧩 Missão 8 – O Mestre dos Dados

![Badge](https://img.shields.io/badge/Status-Completo-success)
![Badge](https://img.shields.io/badge/Node.js-20-green)
![Badge](https://img.shields.io/badge/TypeScript-5-blue)
![Badge](https://img.shields.io/badge/Airtable-Database-orange)

## 🎯 Sobre o Projeto

API RESTful completa com operações CRUD conectada ao Airtable para persistência permanente de dados. Este projeto demonstra o desenvolvimento de uma API profissional com:

- ✅ **5 Endpoints CRUD Completos** (POST, GET, GET/:id, PUT, DELETE)
- ✅ **Endpoint PATCH** para atualização parcial (Desafio Bônus +20 XP)
- ✅ **Persistência Real** com banco de dados Airtable
- ✅ **Validação de Dados** com Zod
- ✅ **Códigos HTTP Apropriados** para cada operação
- ✅ **Interface de Testes** profissional para validar endpoints
- ✅ **Dashboard Completo** com estatísticas e visualizações

## 🛠️ Tecnologias Utilizadas

### Backend
- **Node.js** com TypeScript
- **Express.js** - Framework web
- **Airtable** - Banco de dados
- **Zod** - Validação de schemas

### Frontend
- **React** com TypeScript
- **Wouter** - Roteamento
- **TanStack Query** - Gerenciamento de estado
- **Shadcn UI** - Componentes de interface
- **Tailwind CSS** - Estilização

## 📋 Funcionalidades

### 1. Dashboard Principal
- Estatísticas em tempo real das tarefas
- Visualização de endpoints disponíveis
- Indicador de status da API
- Cards informativos com métricas

### 2. Gerenciar Tarefas
- Criar novas tarefas
- Listar todas as tarefas
- Editar tarefas existentes
- Excluir tarefas
- Filtros por status e prioridade

### 3. Testar API
- Interface interativa para testar endpoints
- Visualização de requisições e respostas
- Códigos de status HTTP coloridos
- Tempo de resposta e timestamps

## 🚀 Como Executar

### 1. Configurar Secrets
As seguintes variáveis de ambiente já estão configuradas:
- `AIRTABLE_API_KEY` - Sua chave de API do Airtable
- `AIRTABLE_BASE_ID` - ID da sua base no Airtable

### 2. Configurar Airtable
**IMPORTANTE:** Você precisa criar a tabela no Airtable antes de usar a aplicação.

Siga as instruções completas no arquivo **[SETUP_AIRTABLE.md](./SETUP_AIRTABLE.md)**

### 3. Executar o Projeto
O projeto já está configurado e rodando! Basta acessar a interface.

## 📡 Endpoints da API

### POST /api/tarefas
Criar nova tarefa no banco de dados
```json
{
  "titulo": "Minha tarefa",
  "descricao": "Descrição opcional",
  "status": "pendente",
  "prioridade": "media"
}
```
**Resposta:** `201 Created`

### GET /api/tarefas
Listar todas as tarefas
**Resposta:** `200 OK` + Array de tarefas

### GET /api/tarefas/:id
Buscar tarefa específica por ID
**Resposta:** `200 OK` + Objeto da tarefa ou `404 Not Found`

### PUT /api/tarefas/:id
Atualizar tarefa completa (todos os campos obrigatórios)
```json
{
  "titulo": "Tarefa atualizada",
  "descricao": "Nova descrição",
  "status": "concluida",
  "prioridade": "alta"
}
```
**Resposta:** `200 OK` ou `404 Not Found`

### PATCH /api/tarefas/:id ⭐ Desafio Bônus
Atualização parcial (apenas campos fornecidos)
```json
{
  "status": "em_progresso"
}
```
**Resposta:** `200 OK` ou `404 Not Found`

### DELETE /api/tarefas/:id
Remover tarefa do banco de dados
**Resposta:** `200 OK` ou `404 Not Found`

## 🎨 Design e Interface

A aplicação possui:
- ✨ **Design Profissional** seguindo Material Design
- 🌓 **Modo Claro/Escuro** com transições suaves
- 📱 **Layout Responsivo** para todos os dispositivos
- 🎯 **Feedback Visual** para todas as ações
- ⚡ **Estados de Loading** elegantes
- 🎭 **Tratamento de Erros** com mensagens claras

## 📊 Modelo de Dados

```typescript
interface Tarefa {
  id: string;
  titulo: string;
  descricao?: string;
  status: "pendente" | "em_progresso" | "concluida";
  prioridade: "baixa" | "media" | "alta";
  criadoEm: string;
}
```

## 🧪 Como Testar

1. **Dashboard**: Visualize as estatísticas gerais
2. **Gerenciar Tarefas**: Teste as operações CRUD pela interface
3. **Testar API**: Use a interface de testes para fazer requisições diretas

## 💡 Benefícios do Banco de Dados

### Comparado com a Missão 7 (armazenamento temporário):

1. **Persistência Permanente** 
   - Os dados não são perdidos quando o servidor reinicia
   - Informações permanecem disponíveis indefinidamente

2. **Compartilhamento de Dados**
   - Múltiplos usuários podem acessar os mesmos dados
   - Dados sincronizados em tempo real

3. **Escalabilidade**
   - Suporta milhares de registros
   - Performance otimizada para grandes volumes

4. **Confiabilidade**
   - Backups automáticos
   - Recuperação de dados em caso de falhas

5. **Funcionalidades Avançadas**
   - Busca e filtragem eficientes
   - Relacionamentos entre dados
   - Auditoria e histórico de mudanças

## 🏆 Conquistas

- ✅ Badge: **Mestre do CRUD**
- ✅ XP: **150 pontos** (base)
- ✅ XP Bônus: **+20 pontos** (endpoint PATCH implementado)
- ✅ **Total: 170 XP**

## 📝 Estrutura do Projeto

```
├── client/                 # Frontend React
│   ├── src/
│   │   ├── components/    # Componentes reutilizáveis
│   │   ├── pages/         # Páginas da aplicação
│   │   └── lib/           # Utilitários
├── server/                 # Backend Express
│   ├── routes.ts          # Endpoints da API
│   └── airtable.ts        # Integração com Airtable
├── shared/                 # Código compartilhado
│   └── schema.ts          # Schemas e tipos
└── README.md              # Este arquivo
```

## 🔗 Links Úteis

- [Documentação do Airtable API](https://airtable.com/developers/web/api/introduction)
- [Express.js](https://expressjs.com/)
- [Zod](https://zod.dev/)
- [React Query](https://tanstack.com/query/latest)

## 👨‍💻 Autor

Desenvolvido como parte da **Missão 8 - O Mestre dos Dados**

---

**Status**: ✅ Funcional e testado
**Última atualização**: Outubro 2025
