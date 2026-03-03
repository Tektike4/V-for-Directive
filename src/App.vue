<template>
    <ul>
        <li v-for="(taken, index) in tasks" :key="index">
            {{ taken.name }}: {{ taken.completed ? 'voltooid' : 'Niet voltooid' }}
            <button @click="changetask1(index)">Toggle</button>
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
const changetask1 = index => {
    console.log(tasks.value[index]);
    tasks.value[index].completed = !tasks.value[index].completed;
};
</script>

<style scoped></style>
