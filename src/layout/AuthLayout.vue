<template>
  <div class="relative flex min-h-screen flex-col items-center justify-center overflow-hidden p-4">
    <div class="pointer-events-none fixed inset-0 overflow-hidden">
      <div
        class="bg-primary/5 absolute -top-[20%] -left-[10%] h-[50%] w-[50%] rounded-full blur-[120px]"
      ></div>
      <div
        class="bg-secondary/5 absolute top-[20%] -right-[10%] h-[40%] w-[40%] rounded-full blur-[100px]"
      ></div>
    </div>

    <div class="layout-container relative z-10 w-full max-w-5xl">
      <slot />
    </div>

    <div class="relative z-10 mt-6 text-center">
      <p class="text-xs text-gray-500 dark:text-gray-500">
        © 2026 Provincial Electricity Authority. All rights reserved.
      </p>
    </div>
  </div>
</template>
