<template>
    <li :class="{ done: task.completed}">

        <div class="task-content" >
            <input type="checkbox" v-model="task.completed" @click="toggleTask"/>
            <span>{{ task.text }}</span>

        </div>
        <v-btn color="Primary" @click="openDialog">Remove</v-btn>

        <v-dialog v-model="showDialog" persistent max-width="300">
            <v-card>
                <v-card-title class="text-h6">Confirm Delete</v-card-title>
                <v-card-text>
                    Are you sure you want to remove this task?
                </v-card-text>
                <v-card-actions>
                    <v-spacer></v-spacer>
                    <v-btn text @click="showDialog = false">Cancel</v-btn>
                    <v-btn color="red" text @click="removeTask">Delete</v-btn>
                </v-card-actions>
            </v-card>
        </v-dialog>
    </li>
    
</template>

<script setup>

import { ref } from 'vue'

const props = defineProps({
    task: Object,
    index: Number
})

const emit = defineEmits(['toggle', 'remove'])

const showDialog = ref(false)
function toggleTask(){
    emit('toggle', props.index)

}

function openDialog() {
  showDialog.value = true
}

function removeTask(){
    emit('remove', props.index)
    showDialog.value = false
    
}
</script>

<style scoped>
li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #f3f3f3;
  padding: 8px 10px;
  margin-bottom: 5px;
  border-radius: 6px;
  transition: background 0.3s;
}

li.done {
  background: #d9f9d3;
}

li.done span {
  text-decoration: line-through;
  font-style: italic;
  color: #888;
}

.task-content {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
}
</style>