<script setup>

import { ref } from 'vue'
import TaskTable from './components/TaskTable.vue'
import TaskDialog from './components/TaskDialog.vue'

const tasks = ref([])
const dialog = ref(false)
const editMode = ref(false)
const selectedTask = ref(null)

const snackBar = ref(false)
const snackBarText = ref('')

const taskAddMessage = 'Task added successfully'
const taskUpdateMessage = 'Task updated successfully'
const taskDeleteMessage = 'Task deleted successfully'

// add
const openAdd = () => {
  editMode.value = false
  selectedTask.value = null
  dialog.value = true
}

// edit
const openEdit = (task) => {
  editMode.value = true
  selectedTask.value = task
  dialog.value = true
}

// add task
const addTask = (task) => {
  tasks.value.push(task)
  snackBarText.value = taskAddMessage
  snackBar.value = true
}

// update task
const updateTask = (newTask) => {
  const index = tasks.value.findIndex(task => task.id === newTask.id)
  tasks.value[index] = newTask
  snackBarText.value = taskUpdateMessage
  snackBar.value = true
}

const deleteTask = (oldTask) => {
  tasks.value = tasks.value.filter(task => task.id !== oldTask.id)
  snackBarText.value = taskDeleteMessage
  snackBar.value = true
}

function handleSubmitTask(taskData){
  if(editMode.value){
    handleUpdateTask(taskData)
  } else {
    handleAddTask(taskData)
  }
}

function handleAddTask(taskData){
  console.log('adding task',taskData)
  const newTask = {
    id: Date.now(), // generates unique key
    title:taskData.title,
    description:taskData.description,
    deadline:taskData.deadline,
    priority:taskData.priority,
    isComplete:false
  }
  addTask(newTask)
  dialog.value = false
}

function handleUpdateTask(taskData){
  console.log('update task',taskData)
  const newTask = {
    ...taskData,
    title: taskData.title,
    description:taskData.description,
    deadline:taskData.deadline,
    priority:taskData.priority,
    isComplete:false
  }
  updateTask(newTask)
  dialog.value = false
}

</script>

<template>
  <v-app>
<!--    <AppBanner @add = 'openAdd'/> moved to TaskTable-->

    <TaskTable @add = 'openAdd'
      :tasks="tasks"
      @edit="openEdit"
      @delete="deleteTask"
      @update="updateTask"
    />


    <TaskDialog
      v-model="dialog"
      :editMode = "editMode"
      :task = "selectedTask"
      :tasks = "tasks"
      @save = "editMode ? updateTask : handleAddTask"
      @submit = "handleSubmitTask"
    />

    <v-snackbar v-model="snackBar" location="bottom right">
      {{ snackBarText }}
    </v-snackbar>

  </v-app>

  <v-main>

  </v-main>
</template>