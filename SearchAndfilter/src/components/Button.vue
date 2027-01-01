<script setup lang="ts">
import {ref,computed} from "vue"
const props = withDefaults(
    defineProps<{
        variant? : 'primary'|'secondary'|'danger'
        type? : 'button'| 'submit'
        disabled?:boolean
    }>(),
    {
        variant: 'primary',
        type:'button',
        disabled: false,
    }
)
const buttonColor= computed(()=> {
    if (props.variant==='primary') {
        return 'bg-blue-500 text-slate-900 hover:bg-blue-300'
    }
    else if(props.variant==='danger'){
        return "bg-red-600 text-white hover:bg-rose-400";
    }
    else{
        return 'bg-blue-500 text-slate-900 hover:bg-blue-300'
    }
})
</script>
<template>
    <button 
    :type="type"
    :disabled="disabled"
    :class="buttonColor"
    class="rounded-2xl px-4 py-2 font-medium disabled:cursor-not-allowed 
    disabled:opacity-55">
        <slot></slot>
    </button>
</template>