<template>
  <div
    class="bg-background-playful text-text-main font-body min-h-screen selection:bg-primary-soft relative overflow-hidden flex flex-col"
  >
    <div class="fixed inset-0 pointer-events-none">
      <div
        class="blob w-125 h-125 bg-accent-pink/30 rounded-full -top-20 -left-20 mix-blend-multiply blur-3xl"
      ></div>

      <div
        class="blob w-150 h-150 bg-accent-blue/30 rounded-full top-1/2 -translate-y-1/2 -left-40 mix-blend-multiply blur-3xl"
      ></div>

      <div
        class="blob w-125 h-125 bg-accent-yellow/30 rounded-full -bottom-20 -left-20 mix-blend-multiply blur-3xl"
      ></div>
    </div>

    <div class="relative z-10 flex flex-col min-h-screen w-full overflow-x-hidden">
      <slot />
    </div>
  </div>
</template>
