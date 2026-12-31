<script setup lang="ts">
import {ref} from 'vue'
import UserProfileCard,{type User} from './UserProfileCard.vue';

const users= ref<User[]>(
    [
        {id:1,name:'KyawKyaw',email:'kyaw@gmail.com',role:'Emplyee',active:true},
        {id:2,name:'Aye Aye',email:'Aye@gmail.com',role:'Trainee',active:true},
        {id:3,name:'Mg Mg',email:'Mg@gmail.com',role:'Frontend',active:false},
        {id:4,name:'Kay Thi',email:'KT@gmail.com',role:'Backend',active:false}
        
    ]
)
function handleStatus(id:number){
    const target = users.value.find((u)=> u.id ===id)
    if(target) {
        target.active= !target.active
    }
} 
function removeUser(user:User){
    users.value = users.value.filter((u)=>u.id !== user.id)
    
} 
</script>
<template>
    <p class="font-bold text-2xl text-blue-400 m-3.5">User Profiles</p>
    <main class= "flex flex-wrap">
        <UserProfileCard v-for='u in users' :key="u.id" :user="u"
        @toggle-status="handleStatus"
        @remove="removeUser"
        class="border-2 border-gray-300 rounded-3xl h-50 w-70 flex flex-col m-4
        items-center justify-center"
        ></UserProfileCard>
    </main>
</template>