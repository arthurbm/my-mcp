# Todoist MCP - Dicas e Aprendizados

## Buscar Tarefas Completadas Considerando Timezone

### Problema
Ao buscar tarefas completadas para "hoje", é necessário considerar o timezone do usuário. O Todoist API armazena as datas em UTC, mas o usuário está em `America/Recife` (UTC-3).

### Solução
Para buscar tarefas completadas **hoje**, use o parâmetro `until` com a data de **amanhã**:

```
since: 2025-10-02
until: 2025-10-03  // Data de amanhã!
```

### Exemplo de Uso
```javascript
mcp__todoist__find-completed-tasks({
  since: "2025-10-02",
  until: "2025-10-03",  // Incluir dia seguinte para capturar timezone
  getBy: "completion",
  limit: 200
})
```

### Por Que Funciona
- Timezone do usuário: America/Recife (UTC-3)
- Quando é 15:30 em Recife, já são 18:30 UTC
- Tarefas completadas "hoje" podem estar registradas com timestamp UTC do "dia seguinte"
- Usar `until` com data de amanhã garante capturar todas as tarefas do dia atual

### Informações do Usuário
- Timezone: America/Recife
- Meta diária: 5 tarefas
- Meta semanal: 30 tarefas
- Plano: Todoist Free
