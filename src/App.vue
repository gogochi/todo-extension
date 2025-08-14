<template>
  <div id="app">
    <h1>待辦事項清單</h1>
    
    <ToDoForm @add-todo="addTodoItem" />
    
    <div ref="completionStatus" tabindex="-1">
      已完成: {{ completedCount }} / {{ totalCount }}
    </div>
    
    <div v-for="item in toDoItems" :key="item.id">
      <TodoItem 
        :id="item.id"
        :label="item.label"
        :done="item.done"
        @checkbox-change="updateTodoStatus"
        @list-edit="editTodoItem"
        @list-delete="deleteTodoItem"
      />
    </div>
  </div>
</template>

<script>
import { nanoid } from 'nanoid'
import ToDoForm from './components/ToDoForm.vue'
import TodoItem from './components/TodoItem.vue'

export default {
  name: 'App',
  components: {
    ToDoForm,
    TodoItem
  },
  data() {
    return {
      toDoItems: [
        {
          id: 'todo-' + nanoid(),
          label: '學習 Vue.js',
          done: false
        },
        {
          id: 'todo-' + nanoid(),
          label: '完成專案',
          done: true
        },
        {
          id: 'todo-' + nanoid(),
          label: '寫單元測試',
          done: false
        },
        {
          id: 'todo-' + nanoid(),
          label: '部署應用程式',
          done: false
        }
      ]
    }
  },
  computed: {
    completedCount() {
      return this.toDoItems.filter(item => item.done).length
    },
    totalCount() {
      return this.toDoItems.length
    }
  },
  methods: {
    addTodoItem(label) {
      this.toDoItems.push({
        id: 'todo-' + nanoid(),
        label,
        done: false
      })
    },
    updateTodoStatus(id) {
      const item = this.toDoItems.find(todo => todo.id === id)
      if (item) {
        item.done = !item.done
      }
    },
    editTodoItem({ id, label }) {
      const item = this.toDoItems.find(todo => todo.id === id)
      if (item) {
        item.label = label
      }
    },
    deleteTodoItem(id) {
      this.toDoItems = this.toDoItems.filter(todo => todo.id !== id)
      this.$nextTick(() => {
        this.$refs.completionStatus.focus()
      })
    }
  }
}
</script>

<style>
#app {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  width: 380px;
  padding: 16px;
  font-size: 14px;
}

h1 {
  font-size: 18px;
  margin: 0 0 16px 0;
  color: #333;
}

form {
  margin-bottom: 16px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

label {
  font-size: 12px;
  color: #666;
  margin-bottom: 4px;
}

input[type="text"] {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

button {
  padding: 8px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  background-color: #4285f4;
  color: white;
  align-self: flex-start;
}

button:hover {
  background-color: #3367d6;
}

button:not(:first-of-type) {
  background-color: #f8f9fa;
  color: #333;
  border: 1px solid #ddd;
  margin-left: 4px;
}

button:not(:first-of-type):hover {
  background-color: #e8f0fe;
}

div[ref="completionStatus"] {
  font-weight: 500;
  margin: 16px 0;
  padding: 12px;
  background-color: #f8f9fa;
  border-radius: 6px;
  color: #333;
  font-size: 13px;
}

.todo-item {
  display: flex;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px solid #eee;
  gap: 8px;
}

.todo-item:last-child {
  border-bottom: none;
}

input[type="checkbox"] {
  margin: 0;
  width: 16px;
  height: 16px;
}

.todo-label {
  flex: 1;
  font-size: 14px;
  color: #333;
}

.todo-actions {
  display: flex;
  gap: 4px;
}

.todo-actions button {
  padding: 4px 8px;
  font-size: 11px;
  margin: 0;
}
</style>