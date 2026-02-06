<template>
    <h1>ยินดีต้อนรับสู่ร้านค้าประจำเกษตรศาสร์ศรีราชา</h1>
    <div class="row">
        <div v-for="(pd,pdId) in products" :key="pdId" class="col-lg-4 col-md-6 col-sm-12">
            <div class="card m-3" style="width: 18rem;background-color: aqua;">
                <img :src="`http://localhost:3000/img_pd/${pd.pdId}.jpg`" class="card-img-top p-2" alt="">
                <div class="card-body">
                    <h5 class="card-title">{{ pd.pdName }}</h5>
                    <p class="card-text">{{pd.brand?.brandName || " ไม่มีชื่อยี่ห้อ "}} - {{ pd.pdPrice }}</p>
                    <a href="#" class="btn btn-primary">Go somewhere</a>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
    import axios from 'axios';
import {onMounted, ref} from 'vue'

    const products=ref([])

    onMounted( async ()=>{
        await axios.get(`http://localhost:3000/products/three`)
        .then(res=>{
            products.value=res.data
        })
        .catch(err=>console.log(err.message))
})

</script>

<style lang="scss" scoped>

</style>