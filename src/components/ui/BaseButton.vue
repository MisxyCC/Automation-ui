<template>
  <button
    :type="type"
    class="bg-primary hover:bg-primary/90 shadow-primary/25 group flex w-full items-center justify-center gap-2 rounded-lg px-4 py-3.5 font-semibold text-white shadow-lg transition-all duration-200"
  >
    <slot />
  </button>
</template>
<script setup lang="ts">
  import type { PropType } from 'vue';

  defineProps({
    type: {
      type: String as PropType<'button' | 'submit' | 'reset'>,
      default: 'button',
    },
  });
</script>
