<script setup lang="ts">
import {ref} from "vue"
import Button from "./button.vue"
interface Todo
{    id : number
    text : string
    done : boolean
}

const newTodo = ref('')
const errMsg = ref('')
const todos = ref<Todo[]>([])
function clearTodo(){
    todos.value=([])
}
function errAlert(){
    alert('Write Something')
}
function addTodo(){
const trimmed = newTodo.value.trim()
if (!trimmed){
    errAlert()
    return
}
todos.value.push({
    id: Date.now(),
    text:trimmed,
    done:false
})
newTodo.value=('')
errMsg.value=('')
}
</script>
<template>
    <section class='flex gap-3 mt-7 items-center justify-center'>
        <input v-model="newTodo" type="text" placeholder="Enter todos" class="border-2 border-gray-400 rounded-2xl p-2 w-70">
        <Button variant="primary"  @click="addTodo" >Add</Button>
    </section>
    <section v-if="todos.length >0" class="flex flex-col w-80 text-2xl items-center justify-center text-center w-full mt-7">
        <div class="bg-gray-200 w-85 p-7 rounded-2xl">
            <p v-for="(todo,index) in todos" :key="todo.id" :class="{'line-through text-slate-600' : todo.done}">
            {{ index+1 }}. {{ todo.text }}
            <input type="checkbox" v-model="todo.done" class="size-5 rounded accent-blue-400 cursor-pointer ml-6">
            </p>
            <Button variant="primary" @click="clearTodo" class="mt-7">Clear</Button>
        </div>
    </section>
    
</template>
