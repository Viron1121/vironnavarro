<script setup>
import { ArrowUpRight } from 'lucide-vue-next'
import ProjectPreview from './ProjectPreview.vue'

defineProps({
  project: {
    type: Object,
    required: true,
  },
})

defineEmits(['open'])
</script>

<template>
  <article class="relative flex flex-col overflow-hidden rounded-2xl border border-gray-200 bg-white transition-colors hover:border-cyan-600 focus-within:border-cyan-600 dark:border-gray-800 dark:bg-[#161B22] dark:hover:border-cyan-500 dark:focus-within:border-cyan-500">
    <ProjectPreview :project="project" />

    <div class="flex flex-1 flex-col p-5 sm:p-6">
      <p class="mb-2 text-sm font-semibold text-cyan-700 dark:text-cyan-400">{{ project.role }}</p>
      <h3 class="text-xl font-bold tracking-tight text-gray-900 dark:text-white">
        <button
          type="button"
          aria-haspopup="dialog"
          class="text-left after:absolute after:inset-0 after:z-10 focus-visible:after:ring-2 focus-visible:after:ring-inset focus-visible:after:ring-cyan-500"
          @click="$emit('open')"
        >
          {{ project.title }}
        </button>
      </h3>
      <p class="mb-5 mt-3 text-sm leading-relaxed text-gray-600 dark:text-gray-300">{{ project.summary }}</p>

      <ul class="mt-auto flex flex-wrap gap-2" aria-label="Project tags">
        <li v-for="tag in project.tags" :key="tag" class="rounded-md bg-gray-100 px-2.5 py-1 text-xs font-medium text-gray-700 dark:bg-white/5 dark:text-gray-300">
          {{ tag }}
        </li>
      </ul>

      <div class="mt-5 flex flex-wrap items-center gap-x-4 gap-y-2 border-t border-gray-100 pt-4 text-sm font-semibold dark:border-white/10">
        <span aria-hidden="true" class="text-cyan-700 dark:text-cyan-400">Project details</span>
        <a
          v-if="project.liveUrl"
          :href="project.liveUrl"
          :aria-label="`Visit site for ${project.title}`"
          target="_blank"
          rel="noopener noreferrer"
          class="relative z-20 ml-auto inline-flex items-center gap-1 text-gray-700 hover:text-cyan-700 hover:underline dark:text-gray-300 dark:hover:text-cyan-400"
        >
          Visit site <ArrowUpRight class="h-4 w-4" aria-hidden="true" />
        </a>
      </div>
    </div>
  </article>
</template>
