<template>
  <li class="relative flex items-start group pb-6 last:pb-0 sm:pb-8">
    
    <!-- Timeline Vertical Line (handled primarily by parent, but card needs structure) -->
    <!-- Icon circle Container-->
    <div aria-hidden="true" class="absolute left-0 top-0 flex items-center justify-center w-12 h-12 bg-gray-50 dark:bg-[#0B0E14] z-10">
      <div class="w-12 h-12 rounded-full border-2 border-cyan-800 dark:border-cyan-800 flex items-center justify-center bg-gray-50 dark:bg-[#0B0E14] group-hover:border-cyan-500 transition-colors duration-300 shadow-[0_0_15px_rgba(6,182,212,0.15)] group-hover:shadow-[0_0_20px_rgba(6,182,212,0.4)]">
        <component :is="icon" class="w-5 h-5 text-cyan-600 dark:text-cyan-400"/>
      </div>
    </div>

    <!-- Content box -->
    <div class="ml-16 min-w-0 flex-1 border border-gray-200 dark:border-white/5 rounded-xl p-4 sm:ml-20 sm:p-6 bg-white dark:bg-[#0D1117]/80 backdrop-blur-sm group-hover:border-cyan-500/30 transition-all duration-300">
      
      <h3 class="mb-2 text-lg font-bold sm:text-xl">{{ title }}</h3>

      <p class="text-gray-600 dark:text-gray-400 text-sm leading-relaxed">
        {{ description }}
      </p>
    </div>
  </li>
</template>

<script setup>
defineProps({
  title: String,
  description: String,
  icon: Object // Vue component for icon
})
</script>
