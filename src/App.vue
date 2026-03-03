<template>
    <ul>
        <li v-for="(taken, index) in tasks" :key="index">
            {{ taken.name }}: {{ taken.completed ? 'voltooid' : 'Niet voltooid' }}
            <button @click="changetask1(taken)">Toggle</button>
        </li>
    </ul>
</template>

<script setup>
import {ref, reactive} from 'vue';
let tasks = ref([
    {name: 'Boodschappen doen', completed: false},
    {name: 'Afwassen', completed: true},
    {name: 'Hond uitlaten', completed: false},
]);
const changetask1 = tasks => {
    // console.log(tasks.value[index]);
    // tasks.value[index].completed = !tasks.value[index].completed;

    tasks.completed = !tasks.completed;
};
</script>

<style scoped></style>
