<template>
  <label :for="id" class="flex items-center gap-2 cursor-pointer group select-none">
    <input
      :id="id"
      type="checkbox"
      :checked="modelValue"
      @change="handleChange"
      class="w-4 h-4 rounded border-gray-300 text-primary focus:ring-primary dark:bg-input-dark dark:border-border-dark transition-colors"
    />
    <span
      v-if="label"
      class="text-sm text-gray-600 dark:text-gray-400 group-hover:text-gray-900 dark:group-hover:text-gray-200 transition-colors"
    >
      {{ label }}
    </span>
  </label>
</template>
<script setup lang="ts">
  defineProps({
    modelValue: {
      type: Boolean,
      default: false,
    },
    label: {
      type: String,
      default: '',
    },
    id: {
      type: String,
      default: null,
    },
  });

  const emit = defineEmits(['update:modelValue']);

  const handleChange = (event: Event) => {
    emit('update:modelValue', (event.target as HTMLInputElement).checked);
  };
</script>
