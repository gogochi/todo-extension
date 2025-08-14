<template>
  <div v-if="!isEditing" class="todo-item">
    <input 
      :id="id"
      type="checkbox"
      :checked="isDone"
      @change="toggleDone"
    />
    <label :for="id" class="todo-label">{{ label }}</label>
    <div class="todo-actions">
      <button @click="startEdit" ref="editButton">編輯</button>
      <button @click="deleteItem">刪除</button>
    </div>
  </div>
  <ToDoItemEditForm 
    v-else
    :label="label"
    @list-edit="handleEdit"
    @cancel-edit="cancelEdit"
  />
</template>

<script>
import ToDoItemEditForm from './ToDoItemEditForm.vue'

export default {
  name: 'TodoItem',
  components: {
    ToDoItemEditForm
  },
  props: {
    label: {
      type: String,
      required: true
    },
    done: {
      type: Boolean,
      required: true
    },
    id: {
      type: String,
      required: true
    }
  },
  data() {
    return {
      isDone: this.done,
      isEditing: false
    }
  },
  methods: {
    toggleDone() {
      this.isDone = !this.isDone
      this.$emit('checkbox-change', this.id)
    },
    startEdit() {
      this.isEditing = true
    },
    handleEdit(newLabel) {
      this.$emit('list-edit', { id: this.id, label: newLabel })
      this.isEditing = false
      this.$nextTick(() => {
        this.$refs.editButton.focus()
      })
    },
    cancelEdit() {
      this.isEditing = false
      this.$nextTick(() => {
        this.$refs.editButton.focus()
      })
    },
    deleteItem() {
      this.$emit('list-delete', this.id)
    }
  }
}
</script>