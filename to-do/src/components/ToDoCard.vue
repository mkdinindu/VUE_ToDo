<template>
  <div class="app">
    <h1> My Todo App</h1>

    <div class="input-section">
      <input
        v-model="newTask"
        @keyup.enter="addTask"
        type="text"
        placeholder="Enter a new task..."
      />
      <button @click="addTask">Add</button>
    </div>

    <ul class="todo-list">
      <li
        v-for="(task, index) in tasks"
        :key="index"
        :class="{ done: task.completed }"
      >
        <div class="task-content" @click="toggleTask(index)">
          <input
            type="checkbox"
            v-model="task.completed"
            @click.stop
          />
          <span>{{ task.text }}</span>
        </div>
        <button @click="removeTask(index)">Close</button>
      </li>
    </ul>

    <img v-bind:src="imageUrl">
    <img src="/home/dinidu/Documents/GTSActive/Training/Vue/todo/to-do/src/assets/vue.svg"></img>
  </div>
</template>






<script setup>
import { compile } from 'vue';
import { ref } from 'vue'
import image from '../assets/vue.svg'


const newTask = ref('')
const tasks = ref([])
const imageUrl = image

function addTask() { // when this function get called it will add an object of the text value of newTask and another new 'completed' variable default set to false to the 'tasks'array
    if (newTask.value.trim() !== ''){
        tasks.value.push({ text: newTask.value.trim(), completed: false})
        newTask.value = ''
    } 
}

function removeTask(index){
    tasks.value.splice(index, 1)
    
}

function toggleTask(index) {
    tasks.value[index].completed = true
}

</script>


<style scoped>
.app {
  max-width: 400px;
  margin: 50px auto;
  text-align: center;
  font-family: sans-serif;
  background-color: #ffffffa4;
  padding: 2cm;
  border-radius: 15%;
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  
  
  border: 1px solid rgba(255, 255, 255, 0.3);
  
  
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
}

.input-section {
  display: flex;
  justify-content: center;
  gap: 10px;
}

input[type="text"] {
  padding: 8px;
  width: 200px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 16px;
}

button {
  padding: 8px 12px;
  border: none;
  background-color: #42b983;
  color: white;
  border-radius: 6px;
  cursor: pointer;
}

button:hover {
  background-color: #2c9e6f;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}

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