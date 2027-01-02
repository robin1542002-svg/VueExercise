<script setup lang="ts">
import {computed,ref,onMounted} from 'vue'
import Button from './button.vue'
interface Address{
    city : string
    // street? : string
    // suite? : string
}
interface Company{
    name: string
    // catchPhrase?:string
    // bs? : string
}
interface ApiUser{
    id:number
    name: string
    username : string
    email:string
    phone : string
    company : Company
    address : Address
    website : string
    
}

const apiUrl='https://jsonplaceholder.typicode.com/users'
const users = ref<ApiUser[]>([])
const loading = ref(false)
const loadingMsg = ref('')
const errMsg= ref('')
const  search = ref('') //for filter 

async function fetchUsers() {
    loading.value=true
    loadingMsg.value='Loading...'
    errMsg.value= ''
    try{
        const res = await fetch(apiUrl)
        if (!res.ok){
            throw new Error('Failed to fetch users from Api!!!.Check your connection.')
        
        }
        const data = (await res.json()) as ApiUser[]
        users.value=data
    }catch(err){
        errMsg.value=err instanceof Error ? err.message : 'Network error'
    }finally{
        loading.value=false
    }
} 
//filter users of Api
const filterUsers= computed(()=>{
     const q= search.value.trim().toLowerCase()
        return users.value.filter((u)=>{
        // Filter by Name,email and username
        const matchByLetter= !q || 
        u.name.toLowerCase().startsWith(q) ||
        u.email.toLowerCase().startsWith(q) ||
        u.username.toLowerCase().startsWith(q)
        return matchByLetter 
})
})
   
onMounted(()=>{
    void fetchUsers()
}
)
</script>
<template>
    <section>
        <div class="flex justify-between mt-4 pl-4 pr-4 ">
            <p class="text-2xl font-bold text-blue-900">API Users List</p>
            <input type="text" v-model="search" placeholder="Search here......"
                class="border-2 border-gray-300 rounded-4xl w-75 h-10 p-5">
            <Button variant="primary" @click="fetchUsers">
                <i class="fa-solid fa-rotate-right" style="color:rgb(27,66,97);"></i>
                {{ loading ? loadingMsg : 'Reload' }}</Button>
        </div>
        <div class="flex items-center justify-center mt-20 text-gray-700">
            <div v-if="loading" class="text-3xl">
                Fetching data from Api......
            </div>
            <div v-else-if="errMsg" class="text-3xl flex flex-col gap-y-4 items-center">
                Error : {{ errMsg }}
                <Button variant="primary" @click="fetchUsers" class= " flex w-28 h-10 text-center justify-center items-center text-xl ">
                    <i class="pr-3 fa-solid fa-rotate" style="color: rgb(27, 66, 97);"></i>
                    Retry
                </Button>
            </div>
            <ul v-else class="flex flex-wrap items-center justify-center text-center">
                <li v-for="u in filterUsers" :key="u.id" class="border-2 border-gray-300 rounded-3xl h-60 w-78 flex flex-col m-10 
                     justify-start p-6" >
                    <div>ID : {{ u.id }}</div>
                    <div>Name : {{ u.name }}</div>
                    <div>Username : {{ u.username }}</div>
                    <div>Email : {{ u.email }}</div>
                    <div>Phone : {{ u.phone }}</div>
                    <div>Website : {{ u.website }}</div>
                    <div>Address : {{ u.address.city }}</div> 
                    <div>Company : {{ u.company.name }}</div>
                </li>
            </ul>
       </div>
       
    </section>
    
</template>