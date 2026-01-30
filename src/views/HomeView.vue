<template>
  <OnboardingLayout>
    <WelcomeHeader />

    <main class="grow flex items-center justify-center p-6 lg:p-12">
      <div class="max-w-4xl w-full">
        <HeroCard />

        <div class="mt-12 grid grid-cols-1 md:grid-cols-3 gap-6">
          <div
            v-for="step in steps"
            :key="step.id"
            class="bg-white/50 backdrop-blur-sm p-6 rounded-2xl border border-white flex flex-col items-center text-center transition-transform hover:-translate-y-1 duration-300"
            :class="step.opacity"
          >
            <div
              :class="[
                'size-12 rounded-xl flex items-center justify-center mb-4',
                step.bgClass,
                step.colorClass,
              ]"
            >
              <span class="material-symbols-outlined text-3xl">{{ step.icon }}</span>
            </div>
            <h4 class="text-lg font-bold text-gray-800">{{ step.id }}. {{ step.title }}</h4>
            <p class="text-base text-gray-500 mt-1">{{ step.desc }}</p>
          </div>
        </div>
      </div>
    </main>

    <footer class="w-full py-10 px-6 mt-auto">
      <div class="max-w-6xl mx-auto flex flex-col md:flex-row justify-between items-center gap-6">
        <div class="flex items-center gap-2 text-primary font-medium">
          <span class="material-symbols-outlined">favorite</span>
          <span>การไฟฟ้าส่วนภูมิภาค ลิขสิทธิ์ 2569</span>
        </div>
        <div class="flex gap-8 text-sm font-bold text-gray-400">
          <a href="#" class="hover:text-primary transition-colors">Need a Hand?</a>
          <a href="#" class="hover:text-primary transition-colors">Employee Guide</a>
          <a href="#" class="hover:text-primary transition-colors">PEA Policy</a>
        </div>
      </div>
    </footer>
  </OnboardingLayout>
</template>
<script setup lang="ts">
  import HeroCard from '@/components/onboarding/HeroCard.vue';
  import WelcomeHeader from '@/components/onboarding/WelcomeHeader.vue';
  import OnboardingLayout from '@/layout/OnboardingLayout.vue';

  const steps = [
    {
      id: 1,
      title: 'กรอกข้อมูลการไปปฏิบัติราชการ',
      desc: 'Just a few quick fields about your day.',
      icon: 'stylus',
      colorClass: 'text-accent-blue',
      bgClass: 'bg-accent-blue/10',
    },
    {
      id: 2,
      title: 'ตรวจสอบและบันทึกข้อมูล',
      desc: 'Double check your entry and hit save!',
      icon: 'task_alt',
      colorClass: 'text-accent-pink',
      bgClass: 'bg-accent-pink/10',
    },
    {
      id: 3,
      title: 'ดูประวัติการบันทึกข้อมูล',
      desc: 'See your growing list of records.',
      icon: 'history',
      colorClass: 'text-accent-yellow',
      bgClass: 'bg-accent-yellow/10',
      opacity: '',
    },
  ];
</script>
