<template>
  <b-container>
    <b-card class="shadow-sm">
      <div class="d-flex justify-content-between align-items-center mb-4">
        <h2 class="mb-0">Gestión de Usuarios</h2>
        <b-button variant="success" @click="openAddModal">
          + Agregar Usuario
        </b-button>
      </div>

      <div v-if="isLoading" class="text-center my-5">
        <b-spinner variant="primary" label="Cargando..."></b-spinner>
        <p class="mt-2 text-muted">Obteniendo datos...</p>
      </div>

      <b-table
          v-else
          striped
          hover
          responsive
          :items="users"
          :fields="tableFields"
      >
        <template #cell(actions)="data">
          <b-button size="sm" variant="primary" class="me-2" @click="openEditModal(data.item)">
            Editar
          </b-button>
          <b-button size="sm" variant="danger" @click="deleteUser(data.item.id)">
            Eliminar
          </b-button>
        </template>
      </b-table>
    </b-card>

    <UserForm
        v-model:show="showModal"
        :user-data="selectedUser"
        :is-editing="isEditing"
        @save="handleSaveUser"
    />
  </b-container>
</template>

<script setup>
import { ref, onMounted } from 'vue'
// 👇 Importamos los componentes de BootstrapVueNext que usamos en este archivo
import { BContainer, BCard, BButton, BSpinner, BTable } from 'bootstrap-vue-next'
import UserForm from './UserForm.vue'

// Estado Local
const users = ref([])
const isLoading = ref(true)

// Estado del Modal
const showModal = ref(false)
const isEditing = ref(false)
const selectedUser = ref(null)

// Configuración de la tabla de BootstrapVue
const tableFields = [
  { key: 'id', label: 'ID', sortable: true },
  { key: 'name', label: 'Nombre Completo' },
  { key: 'username', label: 'Usuario' },
  { key: 'email', label: 'Correo Electrónico' },
  { key: 'phone', label: 'Teléfono' },
  { key: 'actions', label: 'Acciones' }
]

// [GET] Obtener usuarios de la API
const fetchUsers = async () => {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/users')
    const data = await response.json()
    users.value = data.map(u => ({
      id: u.id,
      name: u.name,
      username: u.username,
      email: u.email,
      phone: u.phone
    }))
  } catch (error) {
    console.error('Error al cargar usuarios:', error)
  } finally {
    isLoading.value = false
  }
}

onMounted(() => {
  fetchUsers()
})

const openAddModal = () => {
  isEditing.value = false
  selectedUser.value = null
  showModal.value = true
}

const openEditModal = (user) => {
  isEditing.value = true
  selectedUser.value = { ...user }
  showModal.value = true
}

const deleteUser = (id) => {
  if (window.confirm('¿Estás seguro de que deseas eliminar este usuario?')) {
    users.value = users.value.filter(user => user.id !== id)
  }
}

const handleSaveUser = (userData) => {
  if (isEditing.value) {
    const index = users.value.findIndex(u => u.id === userData.id)
    if (index !== -1) {
      users.value[index] = userData
    }
  } else {
    const newId = users.value.length > 0 ? Math.max(...users.value.map(u => u.id)) + 1 : 1
    users.value.push({ ...userData, id: newId })
  }
  showModal.value = false
}
</script>