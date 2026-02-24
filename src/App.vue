<template>
    <ul>
        <li v-for="(taken, index) in tasks" :key="index">
            {{ taken.name }}: {{ taken.completed ? 'voltooid' : 'Niet voltooid' }}
        </li>
    </ul>
</template>

<script setup>
import {ref, reactive} from 'vue';
const tasks = ref([
    {name: 'Boodschappen doen', completed: false},
    {name: 'Afwassen', completed: true},
    {name: 'Hond uitlaten', completed: false},
]);
</script>

<style scoped></style>
