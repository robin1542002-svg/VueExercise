<script setup lang="ts">
import {ref} from "vue"
import BaseButton from "./BaseButton.vue";
const count = ref(0)

function increase(){
    count.value++;
}
function decrease(){
    count.value--;
}
function reset(){
    count.value=0;
}
</script>
<template>
    <section class="flex items-center flex-col">
        <header class="text-5xl text-blue-600 font-bold flex text-center bg-gray-200  w-full h-20 justify-start items-center">
            Counter App
        </header>
        <p class="text-6xl text-center items-center flex justify-center pt-9">
            Count : {{ count }}
        </p>
        <div class="flex items-center justify-center p-4 text-2xl gap-5
        bg-gray-300 mt-9 rounded-4xl w-65">
            <BaseButton variant="secondary" @click="decrease" :disabled="count <= 0">-</BaseButton>
            <BaseButton variant="danger" @click="reset">reset</BaseButton>
            <BaseButton variant="primary" @click="increase" class="">+</BaseButton>
        </div>
    </section>
    
</template>