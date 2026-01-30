<template>
  <div
    class="bg-white rounded-2xl shadow-floating border-2 border-primary/5 p-8 md:p-16 relative overflow-hidden"
  >
    <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
      <div class="text-center md:text-left space-y-6 relative z-10">
        <div
          class="inline-block px-4 py-1.5 rounded-full bg-accent-yellow/10 text-yellow-700 font-bold text-sm mb-2"
        >
          ยินดีต้อนรับ 👋
        </div>
        <h2 class="text-4xl md:text-5xl font-display font-bold text-gray-900 leading-tight">
          พร้อมสำหรับ <br /><span class="text-primary italic">การบันทึกไปราชการหรือยัง?</span>
        </h2>
        <p class="text-xl text-gray-500 font-light leading-relaxed">
          ไม่ต้องกังวล 😊 เราจะแนะนำขั้นตอนการบันทึกการปฏิบัติงานให้คุณทีละขั้นตอน
        </p>
        <div class="flex flex-col sm:flex-row gap-4 pt-4 justify-center md:justify-start">
          <button
            class="cursor-pointer flex items-center justify-center gap-2 bg-primary hover:bg-primary/90 text-white px-8 py-4 rounded-2xl font-bold text-lg shadow-lg hover:shadow-xl transition-all transform hover:-translate-y-1 group"
          >
            เริ่มต้นใช้งาน
          </button>
          <button
            class="cursor-pointer flex items-center justify-center gap-2 bg-white hover:bg-gray-50 text-gray-600 border-2 border-gray-100 px-8 py-4 rounded-2xl font-bold text-lg hover:shadow-xl transition-all"
          >
            ตรวจสอบประวัติการบันทึก
          </button>
        </div>
      </div>

      <div class="relative hidden md:flex justify-center items-center">
        <div class="absolute size-64 bg-primary/10 rounded-full blur-2xl"></div>

        <div class="relative z-10 float-animation">
          <div
            class="bg-white p-6 rounded-3xl shadow-2xl rotate-3 border-b-8 border-primary/10 w-64"
          >
            <div class="flex flex-col gap-4">
              <div class="flex items-center gap-3">
                <div
                  class="size-12 rounded-2xl bg-accent-pink/10 text-accent-pink flex items-center justify-center"
                >
                  <span class="material-symbols-outlined text-2xl">edit_square</span>
                </div>
                <div class="h-4 w-24 bg-gray-100 rounded-full"></div>
              </div>
              <div class="space-y-3 pt-2">
                <div class="h-3 w-full bg-gray-100 rounded-full"></div>
                <div class="h-3 w-4/5 bg-gray-100 rounded-full"></div>
                <div class="h-3 w-2/3 bg-gray-100 rounded-full"></div>
              </div>
              <div class="mt-4 flex justify-end">
                <div class="h-10 w-20 bg-primary/20 rounded-xl"></div>
              </div>
            </div>
          </div>

          <div
            class="absolute -top-6 -right-6 size-14 bg-accent-yellow rounded-2xl flex items-center justify-center text-white shadow-lg -rotate-12 border-4 border-white"
          >
            <span class="material-symbols-outlined text-2xl">lightbulb</span>
          </div>
        </div>
      </div>
    </div>

    <div
      class="absolute -bottom-24 -left-24 size-64 bg-primary/5 rounded-full pointer-events-none mix-blend-multiply"
    ></div>
  </div>
</template>
