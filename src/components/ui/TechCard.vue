<script setup>
defineProps({
  title: String,
  icon: Object,
  items: Array,
})
</script>

<template>
  <article class="rounded-2xl border border-gray-200 bg-gray-50 p-5 dark:border-gray-800 dark:bg-[#161B22]">
    <div class="mb-4 flex items-center gap-3">
      <span class="grid h-9 w-9 shrink-0 place-items-center rounded-lg bg-cyan-100 text-cyan-800 dark:bg-cyan-950 dark:text-cyan-300" aria-hidden="true">
        <component :is="icon" class="h-4 w-4" />
      </span>
      <h3 class="text-base font-bold">{{ title }}</h3>
    </div>

    <ul class="flex flex-wrap gap-2">
      <li
        v-for="item in items"
        :key="item"
        class="rounded-md border border-gray-200 bg-white px-2.5 py-1 text-sm leading-snug text-gray-700 dark:border-white/10 dark:bg-white/5 dark:text-gray-200"
      >
        {{ item }}
      </li>
    </ul>
  </article>
</template>
