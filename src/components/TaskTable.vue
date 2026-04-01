<script setup>
defineProps(['tasks'])
defineEmits(['add', 'edit', 'delete'])



</script>

<template>
  <v-app>

    <!--    moved this header here -->
    <v-app-bar color="primary">
      <v-toolbar-title>
        FRAMEWORKS
      </v-toolbar-title>

      <v-btn color="alert" @click="$emit('add')">
        <v-icon>mdi-plus</v-icon>
        ADD
      </v-btn>
    </v-app-bar>
    <v-main>
      <v-table>
        <thead>
          <tr>
            <th>Task</th>
            <th>Description</th>
            <th>Deadline</th>
            <th>Priority</th>
            <th>Is Complete</th>
            <th>Action</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="task in tasks" :key="task.title">
            <td>{{ task.title }}</td>
            <td>{{ task.description }}</td>
            <td>{{ task.deadline }}</td>
            <td>{{ task.priority }}</td>

            <td>
              <v-checkbox v-model="task.completed" />
            </td>

            <td>
              <v-btn color="success"
                  v-if="!task.completed"
                  @click="$emit('edit', task)"
              >
                Update
              </v-btn>

              <v-btn color="red" @click="$emit('delete', task)">
                Delete
              </v-btn>
            </td>
          </tr>
        </tbody>
      </v-table>
    </v-main>
  </v-app>
</template>