<template>
        <!-- vue.js form ถ้าไม่กำหนด @submit.prevent จะทำการเปลี่ยนหน้าเมือ submit -->
    <form @submit.prevent="searchProduct()">
        <div class="row">
            <div class="h1 col-md-6 col-sm-12text-danger">ผลิตภันฑ์ของเรา</div>
            <div class="col-md-4 col-sm-6">
                <input type="text" class="form-control" v-model="stext">
            </div>
            <div class="col">
                <button class="btn btn-primary" type="submit" @click="searchProduct()">ค้นหา</button>
            </div>
        </div>
    </form>

    <div class="row">
        <div v-for="(pd,pdId) in products" :key="pdId" class="col-lg-4 col-md-6 col-sm-12">
            <div class="card m-3" style="width: 18rem;background-color: aqua;">
                <img :src="`http://localhost:3000/img_pd/${pd.pdId}.jpg`" class="card-img-top p-2" alt=""/>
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
    const stext=ref("")

    const searchProduct = async ()=>{
        console.log(`searchProduct -->${stext.value}`)
        await axios.get(`http://localhost:3000/products/search/${stext.value}`)
        .then(res=>{
            products.value=res.data
        })
        .catch(err=>console.log(err.message))
    }

    onMounted( async ()=>{
        // await fetch(`http://localhost:3000/products`) //ระบุ endpoint ดึงข้อมูลจาก Backend
        // .then(res=>res.json()) //ได้ค่า res ใช้ res เป็นParameter เรียก fn. แปลงเป็น JSON format
        // .then(data=>products.value=data) //ได้ data ใช้ data เป็นParameter กำหนดค่าให้ products
        // .catch(err=>console.log(err.message)) //ถ้าผิดพลาดแสดง err
        await axios.get(`http://localhost:3000/products`)
        .then(res=>{
            products.value=res.data
        })
        .catch(err=>console.log(err.message))
})

</script>

<style lang="scss" scoped>

</style>