<template>
  <div class="space-y-1">
    <label
      v-if="label"
      :for="id"
      class="block text-sm font-medium text-gray-700 dark:text-gray-300"
    >
      {{ label }}
    </label>
    <div class="relative">
      <span v-if="icon" class="absolute inset-y-0 left-0 flex items-center pl-3 text-gray-400">
        <span class="material-symbols-outlined text-[20px]">{{ icon }}</span>
      </span>

      <input
        :id="id"
        :type="inputType"
        :value="modelValue"
        @input="emit('update:modelValue', ($event.target as HTMLInputElement).value)"
        :placeholder="placeholder"
        class="dark:border-border-dark dark:bg-input-dark focus:ring-primary/50 focus:border-primary w-full rounded-lg border border-gray-300 bg-gray-50 py-3 text-gray-900 placeholder-gray-400 transition-colors focus:ring-2 focus:outline-none dark:text-white"
        :class="[icon ? 'pl-10' : 'pl-4', type === 'password' ? 'pr-10' : 'pr-4']"
      />

      <button
        v-if="type === 'password'"
        type="button"
        @click="showPassword = !showPassword"
        class="absolute inset-y-0 right-0 flex items-center pr-3 text-gray-400 hover:text-gray-600 dark:hover:text-gray-200"
      >
        <span class="material-symbols-outlined text-[20px]">
          {{ showPassword ? 'visibility_off' : 'visibility' }}
        </span>
      </button>
    </div>
  </div>
</template>
<script setup lang="ts">
  import { computed, ref } from 'vue';

  const props = defineProps({
    modelValue: String,
    label: String,
    type: {
      type: String,
      default: 'text',
    },
    placeholder: String,
    icon: String, // ชื่อ Material Icon
    id: String,
  });

  const emit = defineEmits(['update:modelValue']);

  // Logic สำหรับ Show/Hide Password
  const showPassword = ref(false);
  const inputType = computed(() => {
    if (props.type === 'password') {
      return showPassword.value ? 'text' : 'password';
    }
    return props.type;
  });
</script>
