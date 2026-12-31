<script setup lang="ts">
import Button from './button.vue'
export interface User{
    id:number
    name:string
    email:string
    role:string
    active:boolean

}
const props=withDefaults(
defineProps<{
    user?:User
}>(),
{
    user:()=>({
        id:0,
        name:'Guest',
        email:'none',
        role:'guest',
        active:false,
    }),
}
)
const emit = defineEmits<{
    (e: 'toggle-status',id:number):void
    (e: 'remove',user:User):void
}>()
</script>
<template>
<section class="flex bg-gray-200">
    <div class="flex">
        <div class="">
            <p>ID : {{ user.id }}</p>
            <p>Name : {{ user.name }}</p>
            <p>Email : {{ user.email }}</p>
            <p>Role : {{ user.role }}</p>
        </div>
        <div class="rounded-3xl w-15 h-8 text-center flex justify-center items-center"
        :class="user.active ? 'bg-emerald-600' : 'bg-red-600 text-amber-50'">
            {{ user.active ? 'Active':'Inactive' }}
        </div>
    </div>
    <div class="mt-4">
        <Button variant="primary" @click="emit('toggle-status',props.user.id)" class="mr-4">Status</Button>
        <Button variant="danger" @click="emit('remove',props.user)">Remove</Button>
    </div>
</section>
</template>