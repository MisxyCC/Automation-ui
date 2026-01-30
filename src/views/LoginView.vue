<script setup lang="ts">
  import LoginBanner from '@/components/login/LoginBanner.vue';
  import LoginForm from '@/components/login/LoginForm.vue';
  import AuthLayout from '@/layout/AuthLayout.vue';
</script>

<template>
  <AuthLayout>
    <div
      class="dark:bg-card-dark dark:border-border-dark/50 flex min-h-96 flex-col overflow-hidden rounded-xl border border-gray-200 bg-white shadow-2xl md:flex-row"
    >
      <LoginBanner />
      <LoginForm />
    </div>
  </AuthLayout>
</template>
