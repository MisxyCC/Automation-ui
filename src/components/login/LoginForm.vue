<template>
  <div class="relative flex w-full flex-col justify-center p-8 md:w-1/2 md:p-12">
    <div class="mb-8 flex items-center gap-3">
      <div
        class="bg-primary shadow-primary/20 flex h-12 w-12 items-center justify-center rounded-lg text-xl font-bold text-white shadow-lg"
      >
        PEA
      </div>
      <div>
        <h1 class="text-2xl font-bold tracking-tight text-gray-900 dark:text-white">DCT NE1</h1>
        <p class="text-sm text-gray-500 dark:text-gray-400">การไฟฟ้าส่วนภูมิภาค กฟฉ.1</p>
      </div>
    </div>

    <form @submit.prevent="handleLogin" class="flex flex-col gap-5">
      <BaseButton type="submit" class="cursor-pointer">
        เข้าสู่ระบบ
        <span
          class="material-symbols-outlined text-[20px] transition-transform group-hover:translate-x-0.5"
          >arrow_forward</span
        >
      </BaseButton>
    </form>

    <div
      class="dark:border-border-dark mt-8 flex items-center justify-between border-t border-gray-200 pt-6 text-xs text-gray-500 dark:text-gray-400"
    >
      <div class="flex gap-4">
        <a href="#" class="hover:text-primary transition-colors">Help Center</a>
        <a href="#" class="hover:text-primary transition-colors">Privacy Policy</a>
      </div>
      <div
        class="flex cursor-pointer items-center gap-1 transition-colors hover:text-gray-700 dark:hover:text-gray-200"
      >
        <span class="material-symbols-outlined text-[16px]">language</span>
        <span>TH</span>
      </div>
    </div>

    <div
      class="from-primary via-primary to-secondary absolute bottom-0 left-0 h-1 w-full bg-linear-to-r"
    ></div>
  </div>
</template>
<script setup lang="ts">
  import BaseButton from '@/components/ui/BaseButton.vue';
  import { ref } from 'vue';

  const form = ref({
    username: '',
    password: '',
    rememberMe: false,
  });

  const handleLogin = () => {
    // Logic การ Login
    console.log('Logging in with:', form);
    alert(`Login attempt: ${form.value.username}`);
  };
</script>
