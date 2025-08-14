<template>
  <form @submit.prevent="saveEdit" class="edit-form">
    <input 
      v-model.lazy.trim="editText"
      type="text"
      ref="editInput"
      class="edit-input"
    />
    <div class="edit-actions">
      <button type="submit">儲存</button>
      <button type="button" @click="cancelEdit">取消</button>
    </div>
  </form>
</template>

<script>
export default {
  name: 'ToDoItemEditForm',
  props: {
    label: {
      type: String,
      required: true
    }
  },
  data() {
    return {
      editText: this.label
    }
  },
  mounted() {
    this.$refs.editInput.focus()
  },
  methods: {
    saveEdit() {
      if (this.editText.trim()) {
        this.$emit('list-edit', this.editText.trim())
      }
    },
    cancelEdit() {
      this.$emit('cancel-edit')
    }
  }
}
</script>

<style scoped>
.edit-form {
  padding: 8px 0;
  border-bottom: 1px solid #eee;
}

.edit-input {
  width: 100%;
  margin-bottom: 8px;
}

.edit-actions {
  display: flex;
  gap: 4px;
}

.edit-actions button {
  padding: 4px 8px;
  font-size: 11px;
}
</style>