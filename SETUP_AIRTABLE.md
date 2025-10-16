# Configuração do Airtable

## Passo a Passo para Configurar sua Base no Airtable

### 1. Acessar sua Base do Airtable
Acesse https://airtable.com e abra a base que você configurou (usando o `AIRTABLE_BASE_ID` fornecido).

### 2. Criar a Tabela "Tarefas"
Dentro da sua base, crie uma nova tabela com o nome exato: **Tarefas**

### 3. Configurar os Campos da Tabela
Adicione os seguintes campos na tabela "Tarefas":

| Nome do Campo | Tipo do Campo | Configuração |
|---------------|---------------|--------------|
| `titulo` | Single line text | Campo obrigatório |
| `descricao` | Long text | Campo opcional |
| `status` | Single select | Opções: `pendente`, `em_progresso`, `concluida` |
| `prioridade` | Single select | Opções: `baixa`, `media`, `alta` |
| `criadoEm` | Date | Formato ISO (YYYY-MM-DD) |

### 4. Configurar as Opções de Select

**Para o campo `status`:**
- pendente
- em_progresso
- concluida

**Para o campo `prioridade`:**
- baixa
- media
- alta

### 5. Salvar e Testar
Depois de configurar a tabela:
1. Salve as alterações no Airtable
2. Volte para a aplicação
3. Recarregue a página
4. A API agora deve conectar com sucesso!

## Verificação

Depois de configurar, você pode testar a conexão:
1. Acesse o Dashboard da aplicação
2. Verifique se o indicador "API Conectada" está verde
3. Tente criar uma nova tarefa na página "Gerenciar Tarefas"

## Solução de Problemas

**Erro: "Could not find what you are looking for"**
- Verifique se a tabela se chama exatamente "Tarefas" (com T maiúsculo)
- Confirme que o `AIRTABLE_BASE_ID` está correto
- Verifique se a API Key tem permissões de leitura e escrita

**Erro: "Unauthorized"**
- Verifique se o `AIRTABLE_API_KEY` está correto
- Gere uma nova API Key em: https://airtable.com/account

## Estrutura Esperada

Depois de configurada, sua tabela deve ter esta estrutura:

```
Tarefas
├── titulo (texto)
├── descricao (texto longo)
├── status (seleção única: pendente/em_progresso/concluida)
├── prioridade (seleção única: baixa/media/alta)
└── criadoEm (data)
```

## Próximos Passos

Depois que a tabela estiver configurada corretamente:
1. ✅ Criar tarefas pela interface
2. ✅ Visualizar todas as tarefas
3. ✅ Editar tarefas existentes
4. ✅ Excluir tarefas
5. ✅ Testar todos os endpoints na página "Testar API"
