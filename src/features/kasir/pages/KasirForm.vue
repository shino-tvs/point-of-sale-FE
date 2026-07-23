<script setup>
import { ref, onMounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { createKasir, updateKasir, getKasirById } from '@/features/kasir/api'
import { register } from '@/features/auth/api'

const router = useRouter()
const route = useRoute()
const isEdit = route.name === 'KasirEdit'
const loading = ref(false)
const error = ref('')
const form = ref({
  username: '',
  password: '',
  role: 'user',
  modal: '',
})

onMounted(async () => {
  if (isEdit) {
    try {
      const { data } = await getKasirById(route.params.id)
      form.value = {
        username: data.username || '',
        password: '',
        modal: data.modal,
      }
    } catch {
      error.value = 'Failed to load kasir'
    }
  }
})

async function handleSubmit() {
  error.value = ''
  loading.value = true
  try {
    if (isEdit) {
      await updateKasir(route.params.id, { modal: Number(form.value.modal) })
    } else {
      if (!form.value.username || !form.value.password) {
        error.value = 'Username dan password harus diisi'
        loading.value = false
        return
      }
      const registered = await register(form.value.username, form.value.password, form.value.role)
      const userId = registered.data.user.id
      await createKasir({ user_id: userId, modal: Number(form.value.modal) })
    }
    router.push('/kasir')
  } catch (err) {
    error.value = err.response?.data?.message || 'Gagal menyimpan kasir'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="page">
    <h1>{{ isEdit ? 'Edit' : 'Tambah' }} Kasir</h1>
    <div class="form-card">
      <form @submit.prevent="handleSubmit">
        <div v-if="!isEdit" class="form-section">
          <h3>Data User</h3>
          <div class="form-group">
            <label>Username</label>
            <input v-model="form.username" type="text" required placeholder="Masukkan username" />
          </div>
          <div class="form-group">
            <label>Password</label>
            <input v-model="form.password" type="password" required placeholder="Masukkan password" />
          </div>
          <div class="form-group">
            <label>Role</label>
            <select v-model="form.role">
              <option value="user">User (Kasir)</option>
              <option value="admin">Admin</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label>Modal (Rp)</label>
          <input v-model="form.modal" type="number" required placeholder="0" min="0" />
        </div>
        <p v-if="error" class="error">{{ error }}</p>
        <div class="form-actions">
          <button type="button" class="btn-secondary" @click="router.push('/kasir')"><i class="bi bi-x-lg"></i> Cancel</button>
          <button type="submit" class="btn-primary" :disabled="loading">
            <i v-if="loading" class="bi bi-arrow-repeat spin"></i>
            <i v-else class="bi bi-check-lg"></i>
            {{ loading ? ' Menyimpan...' : ' Simpan' }}
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<style scoped>
h1 {
  margin: 0 0 24px;
}
.form-card {
  background: #fff;
  border-radius: 12px;
  padding: 32px;
  max-width: 500px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}
.form-section {
  margin-bottom: 24px;
  padding-bottom: 24px;
  border-bottom: 1px solid #e0e0e0;
}
.form-section h3 {
  margin: 0 0 16px;
  font-size: 16px;
  color: #333;
}
.form-group {
  margin-bottom: 20px;
}
.form-group label {
  display: block;
  margin-bottom: 6px;
  font-weight: 600;
  font-size: 14px;
  color: #333;
}
.form-group input, .form-group select {
  width: 100%;
  padding: 10px 14px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 14px;
  box-sizing: border-box;
}
.form-group input:focus, .form-group select:focus {
  outline: none;
  border-color: #e94560;
}
.error {
  color: #e94560;
  margin-bottom: 16px;
}
.form-actions {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
}
.btn-primary, .btn-secondary {
  padding: 10px 24px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  border: none;
}
.btn-primary {
  background: #e94560;
  color: #fff;
}
.btn-primary:hover:not(:disabled) {
  background: #d63851;
}
.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
.btn-secondary {
  background: #f0f0f0;
  color: #333;
}
.btn-secondary:hover {
  background: #e0e0e0;
}
</style>
