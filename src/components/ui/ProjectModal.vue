<script setup>
import { ref, watch } from 'vue'
import { ArrowUpRight, X } from 'lucide-vue-next'
import ProjectPreview from './ProjectPreview.vue'

const props = defineProps({ project: Object })
defineEmits(['close'])

const dialog = ref(null)

watch(() => props.project, (project) => {
  if (project) dialog.value.showModal()
}, { flush: 'post' })
</script>

<template>
  <dialog
    ref="dialog"
    aria-labelledby="project-dialog-title"
    class="fixed inset-0 m-auto max-h-[calc(100dvh-2rem)] w-[calc(100%-2rem)] max-w-2xl overflow-y-auto rounded-2xl border border-gray-200 bg-white p-0 text-gray-900 shadow-2xl backdrop:bg-gray-950/70 dark:border-gray-800 dark:bg-[#161B22] dark:text-white"
    @click.self="dialog.close()"
    @close="$emit('close')"
  >
    <div v-if="project">
      <div class="relative">
        <ProjectPreview :project="project" />
        <button
          type="button"
          autofocus
          aria-label="Close project details"
          class="absolute right-4 top-4 rounded-full bg-white p-2 text-gray-800 shadow hover:bg-gray-100 focus-visible:outline focus-visible:outline-2 focus-visible:outline-cyan-500"
          @click="dialog.close()"
        >
          <X class="h-5 w-5" aria-hidden="true" />
        </button>
      </div>

      <div class="p-6 sm:p-8">
        <p class="mb-2 text-sm font-semibold text-cyan-700 dark:text-cyan-400">{{ project.role }}</p>
        <h2 id="project-dialog-title" class="mb-4 text-3xl font-extrabold tracking-tight">{{ project.title }}</h2>
        <div class="space-y-3 leading-relaxed text-gray-600 dark:text-gray-300">
          <p>{{ project.summary }}</p>
          <p v-for="detail in project.details" :key="detail">{{ detail }}</p>
        </div>
        <a
          v-if="project.liveUrl"
          :href="project.liveUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="mt-6 inline-flex items-center gap-2 rounded-lg bg-cyan-700 px-4 py-2.5 font-semibold text-white hover:bg-cyan-800 dark:bg-cyan-400 dark:text-gray-950 dark:hover:bg-cyan-300"
        >
          Visit site <ArrowUpRight class="h-4 w-4" aria-hidden="true" />
        </a>
      </div>
    </div>
  </dialog>
</template>

<style>
body:has(dialog[open]) {
  overflow: hidden;
}
</style>
