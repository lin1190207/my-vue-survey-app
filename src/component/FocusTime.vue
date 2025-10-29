<template>
    <div>
        <h2>专注时长{{ a }}</h2>
        <input type="text" value="普通按钮">
        <button @click="changefocus">改变专注时间</button>
        <button @click="reset">重置</button>


    </div>

</template>

<script lang="ts" setup>
import {ref} from 'vue'

//数据
let a = ref(0)

//方法
function changefocus(){
    a.value += 10
}
function reset(){
    a.value = 0
}


</script>

<style>

</style>