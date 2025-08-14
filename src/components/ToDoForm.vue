<template>
  <form @submit.prevent="addTodo">
    <label for="todoInput">新增待辦事項:</label>
    <input 
      id="todoInput"
      v-model.lazy.trim="inputData"
      type="text"
      placeholder="輸入待辦事項..."
    />
    <button type="submit">新增</button>
  </form>
</template>

<script>
export default {
  name: 'ToDoForm',
  data() {
    return {
      inputData: ''
    }
  },
  methods: {
    addTodo() {
      if (this.inputData) {
        this.$emit('add-todo', this.inputData)
        this.inputData = ''
      }
    }
  }
}
</script>