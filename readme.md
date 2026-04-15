# 📋 To-Do Pro Ultimate

Um sistema avançado de lista de tarefas (To-Do List) desenvolvido com **HTML, CSS e JavaScript puro**, focado em produtividade, organização e experiência do usuário.

---

## 🚀 Demonstração

Abra o arquivo `index.html` diretamente no navegador e comece a usar.  
Não requer instalação ou dependências.

---

## ✨ Funcionalidades

### 📝 Tarefas
- Criar tarefas com texto
- Definir data e hora
- Marcar como concluída
- Excluir tarefas
- Prioridades visuais

### 🔴🟡🔵 Prioridades
- 🔴 Alta prioridade (urgente)
- 🟡 Média prioridade (importante)
- 🔵 Baixa prioridade (leve)

### 📁 Pastas (categorias)
- Criar pastas personalizadas
- Definir cor para cada pasta
- Filtrar tarefas por pasta
- Excluir pastas (com confirmação)

### 🔎 Busca
- Pesquisa em tempo real por texto

### 📊 Dashboard
- Total de tarefas
- Tarefas pendentes
- Tarefas concluídas

### 🔔 Notificações
- Notificação do navegador ao criar tarefas (quando permitido)

### 💾 Backup
- Exportar dados em arquivo `.json`
- Importar backup salvo

### 🧲 Drag & Drop
- Reordenar tarefas arrastando e soltando

---

## 🧠 Como funciona

O sistema é dividido em três camadas:

- **HTML** → estrutura da interface
- **CSS** → estilo visual moderno (dark mode)
- **JavaScript** → lógica da aplicação

---

## 📦 Estrutura de dados

### 📝 Tarefa
```js
{
  id: 123456789,
  text: "Minha tarefa",
  date: "2026-04-14T10:00",
  priority: "high | medium | low",
  folder: 123456,
  done: false
}