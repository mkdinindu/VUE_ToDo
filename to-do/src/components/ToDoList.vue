<template>
    <ul class="todo-list">
        <ToDoItem
        v-for="(task, index) in tasks"
        :key="index"
        :task="task"
        :index="index"
        @toggle="toggleTask(index)"
        @remove="removeTask(index)" 
        
        />
    </ul>
</template>

<script setup>
import ToDoItem from './ToDoItem.vue';

const props = defineProps({
    tasks: Array
})

const emit = defineEmits(['toggle', 'remove'])

function toggleTask(index){
    emit('toggle', index)
}

function removeTask(index){
    emit('remove', index)
}
</script>

<style scoped>
.todo-list {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}
</style>