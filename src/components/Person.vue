<script setup lang="ts">
    import useSum from '@/hooks/useSum';
    import useDog from '@/hooks/useDog';

    const {sum,add,bigSum} = useSum()
    const {dogList,getDog} = useDog()
</script>

<template>
    <div class="person">
        <h2>当前求和为:{{ sum }},放大十倍是{{ bigSum }}</h2>
        <button @click="add">点我sum+1</button>
        <hr>
        <img v-for="(dog,index) in dogList" :src="dog" :key="index" alt="狗">
        <button @click="getDog">再来一只狗</button>
    </div>
</template>

<style scoped>
    .person{
        background-color: aqua;
        padding:20px;
        border-radius: 8px;
        
    }
    img{
        width: 100px;
        height: auto;
        margin-right: 10px;
    }
</style>