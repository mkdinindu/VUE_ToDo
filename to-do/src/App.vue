<script setup>

import ToDoCard from './components/ToDoCard.vue';
import HelloWorld from './components/HelloWorld.vue'
import ToDoItem from './components/ToDoItem.vue';
import ToDoList from './components/ToDoList.vue';

import { ref } from 'vue'
import { tr } from 'vuetify/locale';

const newTask = ref('')
const tasks = ref([])
const numoftasks = ref(0)
const completedtasks = ref(0)

function addTask(){
  if (newTask.value.trim() !== '') {
    tasks.value.push({ text: newTask.value.trim(), completed: false })
    newTask.value = ''
    numoftasks.value += 1;
  }
}

function removeTask(index) {
  
  if (tasks.value[index].completed == true){
    
    completedtasks.value -= 1
  }
  tasks.value.splice(index, 1)
  numoftasks.value -= 1
  
}

function toggleTask(index) {
  tasks.value[index].completed = !tasks.value[index].completed
  
  if (tasks.value[index].completed == true){
    
    completedtasks.value += 1;
  }else{
    completedtasks.value -= 1;
  }
}

</script>

<template>
  
  <div class="app">
    <h1>My to do app</h1>

    <div class="input-section">
      <v-text-field v-model="newTask"
        @keyup.enter="addTask"
        type="text"
        placeholder="Enter a new task"></v-text-field>
    </div>
    <v-btn color="secondary" @click="addTask">Add</v-btn>

    <div class="summary">
      <div class="summary-box">
        <p class="title">Number of tasks</p>
        <p class="value">{{ numoftasks }}</p>
      </div>
  
      <div class="summary-box">
        <p class="title">Completed tasks</p>
        <p class="value">{{ completedtasks }}</p>
      </div>
    </div>
    
  </div>

  <ToDoList
    :tasks="tasks"
    @toggle="toggleTask"
    @remove="removeTask"
  
  />


  
  
</template>

<style scoped>
.app{
  background-color: rgba(255, 255, 255, 0.788);
  padding-top: 2cm;
  padding-bottom: 2cm;
  padding-left: 1cm;
  padding-right: 1cm;
  border-radius: 5%;
  backdrop-filter: blur(10px); /* blur the background behind it */
  -webkit-backdrop-filter: blur(10px);
  box-shadow: 0 8px 32px rgba(0,0,0,0.1);
}
.input-section{
  margin-top: 1cm;
}

.summary {
  display: flex;
  gap: 1rem; /* space between boxes */
  margin-top: 2rem;
  justify-content: center;
}

.summary p {
  margin: 0;
}

.summary-box {
  background-color: #f0f0f0; /* light gray background */
  padding: 1rem 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
  text-align: center;
  min-width: 150px;
}

.summary-box .title {
  font-weight: 600;
  font-size: 1rem;
  color: #333;
  margin-bottom: 0.5rem;
}

.summary-box .value {
  font-weight: bold;
  font-size: 1.5rem;
  color: #1976d2; /* Vuetify primary color */
}


</style>