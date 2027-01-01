<script setup lang="ts">
import {computed, ref} from 'vue'
import UserProfileCard,{type User} from './UserProfileCard.vue';


const users= ref<User[]>(
    [
        {id:1,name:'KyawKyaw',email:'kyaw@gmail.com',role:'Emplyee',active:true},
        {id:2,name:'Aye Aye',email:'Aye@gmail.com',role:'Trainee',active:true},
        {id:3,name:'Mg Mg',email:'Mg@gmail.com',role:'Frontend',active:false},
        {id:4,name:'Kay Thi',email:'KT@gmail.com',role:'Backend',active:false},
        {id:5,name:'Kelvin',email:'Kelvin@gmail.com',role:'Backend',active:false},
        {id:6,name:'Alex Yuu',email:'AlY@gmail.com',role:'Backend',active:false},
        {id:7,name:'Wai Wai',email:'Wai@gmail.com',role:'Backend',active:false},
        {id:8,name:'Kaung Kaung',email:'KK@gmail.com',role:'Backend',active:false}
        
    ]
)
const search = ref('')
const statusFilter = ref<'all' | 'active' | 'inactive'>('all')
const fiteredUsers=computed (()=>{
        const q = search.value.trim().toLowerCase() //store data from input without space and change to small letter
     
    return users.value.filter((u)=>{
        // Filter by Name,email and role
        const matchByLetter= !q || 
        u.name.toLowerCase().includes(q) ||
        u.email.toLowerCase().includes(q) ||
        u.role.toLowerCase().includes(q) 
        
        // filter by Status
        const  matchByStatus= 
        statusFilter.value ==='all' ||
        statusFilter.value ==='active'&& u.active ||
        statusFilter.value ==='inactive' && !u.active 

        return matchByLetter && matchByStatus

})
})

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
    <div class="flex flex-row justify-center items-center">
        <div class="flex items-center justify-center">
            <input type="text" v-model="search" placeholder="Search here...." class="border-2 rounded-3xl border-gray-300
            bg-gray-100 h-11 w-90 p-4 mt-7">
        </div>
        <select v-model="statusFilter" class="mt-6 ml-4 border-2 border-gray-300 rounded-3xl h-10 w-25 text-center bg-gray-200">
            <div class="">
                <option value="all">all</option>
                <option value="active">Active</option>
                <option value="inactive">Inactive</option>
            </div>
        </select>
    </div>
    
    <p class="font-bold text-2xl text-blue-400 m-3.5">User Profiles</p>
    <p v-if="fiteredUsers.length === 0" class="text-3xl flex items-center justify-center">
        No matching users found!
    </p>
    <main class= "flex flex-wrap justify-center">
        <UserProfileCard v-for='u in fiteredUsers' :key="u.id" :user="u"
        @toggle-status="handleStatus"
        @remove="removeUser"
        class="border-2 border-gray-300 rounded-3xl h-50 w-70 flex flex-col m-10
        items-center justify-center"
        ></UserProfileCard>
    </main>
</template>