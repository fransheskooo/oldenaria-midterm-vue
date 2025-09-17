<template>
  <div>
    <h2>Register a Student</h2>
    <form @submit.prevent="submitForm">
      <input v-model="student.name" placeholder="Full Name" />
      <div v-if="errors.name" class="error">{{ errors.name }}</div>

      <input v-model="student.email" placeholder="Email" />
      <div v-if="errors.email" class="error">{{ errors.email }}</div>

      <input v-model="student.course" placeholder="Course" />
      <div v-if="errors.course" class="error">{{ errors.course }}</div>

      <button :disabled="loading">
        {{ loading ? "Submitting..." : "Register" }}
      </button>
    </form>

    <p v-if="message">{{ message }}</p>

    <h3>Registered Students</h3>
    <ul>
      <li v-for="s in students" :key="s.id">
        {{ s.name }} ({{ s.email }}) - {{ s.course }}
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const student = ref({ name: '', email: '', course: '' })
const students = ref([])
const errors = ref({})
const message = ref('')
const loading = ref(false)

const submitForm = async () => {
  errors.value = {}
  message.value = ''

  if (!student.value.name) errors.value.name = 'Name required'
  if (!student.value.email.includes('@')) errors.value.email = 'Valid email required'
  if (!student.value.course) errors.value.course = 'Course required'

  if (Object.keys(errors.value).length) return

  loading.value = true

  try {
    const res = await fetch('https://jsonplaceholder.typicode.com/posts', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(student.value)
    })

    const data = await res.json()

    students.value.push({ id: data.id || Date.now(), ...student.value })
    message.value = 'Student registered!'
    student.value = { name: '', email: '', course: '' }
  } catch {
    message.value = 'Something went wrong.'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
input {
  display: block;
  margin: 10px 0;
  padding: 6px;
}
.error {
  color: red;
  font-size: 0.9em;
  margin-bottom: 5px;
}
</style>
