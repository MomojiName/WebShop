<template>
  <div class="container">
    <div class="row align-items-center mt-5">

      <!-- ฝั่งซ้าย : รูปภาพ -->
      <div class="col-sm-12 col-md-6 text-center mb-4">
        <img
          src="/image/kushop.png"
          alt="Logo"
          class="img-fluid"
          style="max-width: 80%;"
        />
      </div>

      <!-- ฝั่งขวา : ฟอร์ม Login -->
      <div class="col-sm-12 col-md-6">
        <form
          @submit.prevent="handleSubmit()"
          class="mx-auto"
          style="max-width: 400px;"
        >

          <h3 class="mb-4 text-center">เข้าสู่ระบบ</h3>

          <div class="form-floating mb-3">
            <input
              class="form-control"
              type="email"
              id="loginName"
              v-model="loginName"
              autocomplete="off"
              required
              autofocus
              placeholder="loginName"
            />
            <label for="loginName">Login Name</label>
          </div>

          <div class="form-floating mb-4">
            <input
              class="form-control"
              type="password"
              id="password"
              v-model="password"
              required
              placeholder="Password"
            />
            <label for="password">Password</label>
          </div>

          <div class="d-flex justify-content-between">
            <router-link
              to="/register"
              class="btn btn-outline-danger"
            >
              <i class="bi bi-heart-fill"></i>&nbsp;ลงทะเบียนใหม่
            </router-link>

            <button class="btn btn-primary" type="submit">
              <i class="bi bi-check-lg"></i>&nbsp;ตกลง
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- แสดงผลการตอบกลับจาก Backend -->
    <div class="row mt-4">
      <div class="col-12">
        <p v-if="login === true && message" class="alert alert-success text-center">
          เข้าระบบสำเร็จ - {{ message }}
        </p>
        <p v-else-if="login === false && message" class="alert alert-danger text-center">
          เข้าระบบผิดพลาด - {{ message }}
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'
import router from '@/router'

const loginName = ref(null)   // ใช้ชื่อเดิม
const password = ref(null)
const login = ref(null)
const message = ref(null)

const handleSubmit = async () => {
  // 🔥 แปลง loginName → memEmail ตอนส่ง Backend
  const members = {
    memEmail: loginName.value,
    password: password.value
  }

  try {
    const response = await axios.post(
      'http://localhost:3000/members/login',
      members
    )

    console.log(response.data)
    login.value = response.data.login
    message.value = response.data.message

  } catch (err) {
    console.log(err)
    login.value = false
    message.value = 'ไม่สามารถเชื่อมต่อเซิร์ฟเวอร์ได้'
  }
}
</script>
