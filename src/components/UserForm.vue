<template>
  <b-modal
      :model-value="show"
      @update:model-value="$emit('update:show', $event)"
      :title="isEditing ? 'Editar Usuario' : 'Nuevo Usuario'"
  >
    <b-form id="miFormulario" @submit.prevent="onSubmit">

      <b-form-group label="Nombre Completo:" label-for="name" class="mb-3">
        <b-form-input id="name" v-model="form.name" required placeholder="Ej. Juan Pérez"></b-form-input>
      </b-form-group>

      <b-form-group label="Nombre de Usuario:" label-for="username" class="mb-3">
        <b-form-input id="username" v-model="form.username" required placeholder="Ej. Juan99"></b-form-input>
      </b-form-group>

      <b-form-group label="Correo Electrónico:" label-for="email" class="mb-3">
        <b-form-input id="email" type="email" v-model="form.email" required placeholder="Ej. juan@email.com"></b-form-input>
      </b-form-group>

      <b-form-group label="Teléfono:" label-for="phone" class="mb-4">
        <b-form-input id="phone" v-model="form.phone" required placeholder="Ej. 953451212"></b-form-input>
      </b-form-group>

    </b-form>

    <template #footer>
      <div class="d-flex justify-content-end w-100">
        <b-button variant="outline-secondary" class="me-2" @click="closeModal">
          Cancelar
        </b-button>

        <b-button type="submit" form="miFormulario" variant="primary">
          {{ isEditing ? 'Actualizar' : 'Guardar' }}
        </b-button>
      </div>
    </template>
  </b-modal>
</template>

<script setup>
import { ref, watch } from 'vue'
import { BModal, BForm, BFormGroup, BFormInput, BButton } from 'bootstrap-vue-next'

const props = defineProps({
  show: Boolean,
  isEditing: Boolean,
  userData: Object
})

const emit = defineEmits(['update:show', 'save'])

const form = ref({
  name: '',
  username: '',
  email: '',
  phone: ''
})

watch(() => props.userData, (newVal) => {
  if (newVal) {
    form.value = { ...newVal }
  } else {
    form.value = { name: '', username: '', email: '', phone: '' }
  }
}, { immediate: true })

const closeModal = () => {
  emit('update:show', false)
}

const onSubmit = () => {
  emit('save', { ...form.value })
}
</script>