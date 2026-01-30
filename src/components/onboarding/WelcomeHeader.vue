<!-- <template>
  <header class="w-full px-6 lg:px-12 py-6 flex items-center justify-between">
    <div class="flex items-center gap-4">
      <div
        class="flex items-center justify-center size-12 rounded-2xl bg-primary text-white shadow-playful rotate-3"
      >
        <span class="material-symbols-outlined text-3xl">celebration</span>
      </div>
      <div>
        <h1 class="text-2xl font-display font-bold tracking-tight text-primary italic">
          AUTO SYSTEM
        </h1>
        <p class="text-sm font-medium text-primary/70">Employee Onboarding</p>
      </div>
    </div>

    <div class="flex items-center gap-4">
      <div class="hidden sm:flex flex-col items-end mr-2">
        <span class="text-base font-bold text-gray-900">{{ username }}</span>
        <span class="text-base bg-primary/10 px-2 py-0.5 rounded-full text-primary font-bold"
          >ผสซ. กดส.(ฉ1) ฝสบ.(ฉ1) กฟฉ.1 สายงาน (ฉ) ผวก.</span
        >
      </div>
      <div class="size-12 rounded-2xl border-4 border-white shadow-lg -rotate-3 overflow-hidden">
        <img :src="userImage" alt="Profile" class="w-full h-full object-cover" />
      </div>
    </div>
  </header>
</template>
<script setup lang="ts">
  defineProps({
    username: { type: String, default: 'ศุภกร ชูประภาวรรณ' },
    userImage: {
      type: String,
      default:
        'https://lh3.googleusercontent.com/aida-public/AB6AXuA3citFcKCqHTfrWXLvwjUSFCg0SgZ072tDLV9x2ptfEcb4QrD1YbfThRN2OqPUTXfxWOTe7hAtsq2jR4vEKJyoJoaw8wtF-HJ22-sBS2-fVJcGAF6DE37EiWpNCEsIWpTVFQqNrm_6Z6CgOxjmnCnHWzSUK-sRGr4zEUxw5nUmC8gtqjV7S1vVtMikHJaVHTeXUIOHEpwr-0m7PiU3-1TrcyZVwl_vy5hWe9ZEKYN_ZPLdVVch28aFGkp7JYo43yv_hO0HY-RzKGdl',
    },
  });
</script> -->

<template>
  <header class="w-full px-6 lg:px-12 py-6 flex items-center justify-between relative z-50">
    <div class="flex items-center gap-4">
      <div
        class="flex items-center justify-center size-12 rounded-2xl bg-primary text-white shadow-playful rotate-3"
      >
        <span class="material-symbols-outlined text-3xl">celebration</span>
      </div>
      <div>
        <h1 class="text-2xl font-display font-bold text-gray-900 tracking-tight">Hello, PEA!</h1>
        <p class="text-sm font-medium text-primary/70">Employee Onboarding</p>
      </div>
    </div>

    <div class="flex items-center gap-4 relative">
      <div class="hidden sm:flex flex-col items-end mr-2">
        <span class="text-base font-bold text-gray-900">{{ username }}</span>
        <span class="text-sm bg-primary/10 px-2 py-0.5 rounded-full text-primary font-bold">{{
          position
        }}</span>
      </div>

      <button
        @click="toggleDropdown"
        class="size-12 rounded-2xl border-4 border-white shadow-lg -rotate-3 overflow-hidden cursor-pointer transition-transform hover:scale-105 active:scale-95 focus:outline-none focus:ring-4 focus:ring-primary/20 relative z-50"
      >
        <img :src="userImage" alt="Profile" class="w-full h-full object-cover" />
      </button>

      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-1 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-1 opacity-0"
      >
        <div
          v-if="isDropdownOpen"
          class="absolute top-full right-0 mt-4 w-48 bg-white rounded-2xl shadow-xl border border-gray-100 py-2 origin-top-right z-50 overflow-hidden"
        >
          <div class="px-4 py-3 border-b border-gray-100 sm:hidden bg-gray-50">
            <p class="text-sm font-bold text-gray-900 truncate">{{ username }}</p>
            <p class="text-xs text-primary font-medium">New Starter</p>
          </div>

          <a
            href="#"
            class="flex items-center gap-3 px-4 py-2.5 text-sm text-gray-700 hover:bg-primary/5 hover:text-primary transition-colors"
          >
            <span
              class="material-symbols-outlined text-[20px] text-gray-400 group-hover:text-primary"
              >person</span
            >
            My Profile
          </a>
          <a
            href="#"
            class="flex items-center gap-3 px-4 py-2.5 text-sm text-gray-700 hover:bg-primary/5 hover:text-primary transition-colors"
          >
            <span
              class="material-symbols-outlined text-[20px] text-gray-400 group-hover:text-primary"
              >settings</span
            >
            Settings
          </a>

          <div class="h-px bg-gray-100 my-1"></div>

          <button
            @click="handleLogout"
            class="w-full text-left flex items-center gap-3 px-4 py-2.5 text-sm text-red-600 hover:bg-red-50 transition-colors"
          >
            <span class="material-symbols-outlined text-[20px]">logout</span>
            Logout
          </button>
        </div>
      </transition>

      <div
        v-if="isDropdownOpen"
        @click="isDropdownOpen = false"
        class="fixed inset-0 z-40 bg-transparent cursor-default"
      ></div>
    </div>
  </header>
</template>
<script setup lang="ts">
  import { ref } from 'vue';
  import { useRouter } from 'vue-router';

  defineProps({
    username: { type: String, default: 'ศุภกร ชูประภาวรรณ' },
    position: { type: String, default: 'ผสซ. กดส.(ฉ1) ฝสบ.(ฉ1) กฟฉ.1 สายงาน (ฉ) ผวก.' },
    userImage: {
      type: String,
      default:
        'https://lh3.googleusercontent.com/aida-public/AB6AXuA3citFcKCqHTfrWXLvwjUSFCg0SgZ072tDLV9x2ptfEcb4QrD1YbfThRN2OqPUTXfxWOTe7hAtsq2jR4vEKJyoJoaw8wtF-HJ22-sBS2-fVJcGAF6DE37EiWpNCEsIWpTVFQqNrm_6Z6CgOxjmnCnHWzSUK-sRGr4zEUxw5nUmC8gtqjV7S1vVtMikHJaVHTeXUIOHEpwr-0m7PiU3-1TrcyZVwl_vy5hWe9ZEKYN_ZPLdVVch28aFGkp7JYo43yv_hO0HY-RzKGdl',
    },
  });

  const router = useRouter();
  const isDropdownOpen = ref(false);

  const toggleDropdown = () => {
    isDropdownOpen.value = !isDropdownOpen.value;
  };

  const handleLogout = () => {
    // ตรงนี้สามารถเพิ่ม logic ลบ token หรือ clear state ได้
    console.log('Logging out...');
    router.push('/login');
  };
</script>
