<script setup>
import { ref, watch, computed } from 'vue'

const props = defineProps([
  'modelValue',
  'editMode',
  'task',
  'tasks'
])

const emit = defineEmits(['submit', 'save', 'update'])

const form = ref({
  title: '',
  description: '',
  deadline: '',
  priority: ''
})

const errors = ref({})

// keep data up to date
watch(() => props.task, (val) => {
  if (val) form.value = { ...val }
})

// validate and throw errors
const validate = () => {
  errors.value = {}

  if (!form.value.title) {
    errors.value.title = "Title required"
  }

  if (!props.editMode &&
      props.tasks.some(t => t.title === form.value.title)) {
    errors.value.title = "Title must be unique"
  }

  if (!form.value.description) {
    errors.value.description = "Description required"
  }

  if (!form.value.deadline) {
    errors.value.deadline = "Deadline required"
  }

  if (!form.value.priority) {
    errors.value.priority = "Priority required"
  }

  return Object.keys(errors.value).length === 0
}

// save and give different values when editing or creating new based on validation
const save = () => {
  if (!validate()) return

  emit('submit', { ...form.value})
  emit('update:modelValue', false)
}

</script>

<template>
  <v-dialog :model-value="modelValue" width="500">
    <v-card>
      <v-card-title>
        {{ editMode ? "Edit Task" : "Add Task" }}
      </v-card-title>

      <v-card-text>
        <!-- title field only appears if in create mode rather than edit mode -->
        <v-text-field
            v-if="!editMode"
            v-model="form.title"
            label="Title"
            :error-messages="errors.title"
        />
        <!-- description box -->
        <v-textarea
            v-model="form.description"
            label="Description"
            :error-messages="errors.description"
        />

        <!--  date picker -->
        <v-text-field
            v-model="form.deadline"
            label="Deadline"
            type="date"
            :error-messages="errors.deadline"
        />

        <!-- radio buttons -->
        <v-radio-group v-model="form.priority">
          <v-radio label="Low" value="low" />
          <v-radio label="Medium" value="med" />
          <v-radio label="High" value="high" />
        </v-radio-group>
      </v-card-text>

      <v-card-actions>
        <v-btn @click="save">
          {{ editMode ? "Update" : "Add" }}
        </v-btn>

        <v-btn @click="$emit('update:modelValue', false)">
          Cancel
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>