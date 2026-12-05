<script setup>
import { ArrowDownRight, FileText, Mail } from 'lucide-vue-next'
</script>

<template>
  <section id="top" class="overflow-hidden bg-gray-50 text-gray-900 dark:bg-[#0B0E14] dark:text-white">
    <div class="mx-auto grid max-w-7xl gap-10 px-6 py-14 sm:py-20 md:grid-cols-[minmax(0,1fr)_auto] md:items-center lg:gap-20 lg:py-24">
      <div>
        <h1 class="text-xl font-semibold text-cyan-700 dark:text-cyan-400">Viron Navarro</h1>
        <p class="mt-4 max-w-3xl text-[clamp(1.65rem,8.2vw,3rem)] font-extrabold leading-[1.06] tracking-tight sm:text-6xl lg:text-7xl">
          Full-stack developer
          <span class="block text-gray-500 dark:text-gray-400">&amp; systems engineer</span>
        </p>
        <p class="mt-6 max-w-2xl text-lg leading-relaxed text-gray-600 dark:text-gray-300">
          I build and maintain web applications with Laravel, Vue.js, and React.
          My work spans customer-facing websites, retail systems, and internal operations tools.
        </p>

        <div class="mt-8 flex flex-wrap items-center gap-3">
          <a href="#projects" class="inline-flex items-center gap-2 rounded-lg bg-cyan-700 px-5 py-3 font-semibold text-white transition hover:bg-cyan-800 dark:bg-cyan-400 dark:text-gray-950 dark:hover:bg-cyan-300">
            View projects <ArrowDownRight class="h-4 w-4" aria-hidden="true" />
          </a>
          <a href="/Viron_Resume.pdf" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 rounded-lg border border-gray-300 px-5 py-3 font-semibold transition hover:bg-gray-100 dark:border-white/20 dark:hover:bg-white/10">
            <FileText class="h-4 w-4" aria-hidden="true" /> Résumé
          </a>
          <a href="#Contact" class="hidden items-center gap-2 rounded-lg px-3 py-3 font-semibold text-cyan-700 transition hover:underline dark:text-cyan-400 sm:inline-flex">
            <Mail class="h-4 w-4" aria-hidden="true" /> Contact
          </a>
        </div>
      </div>

      <div class="relative mx-auto hidden md:block">
        <div class="absolute inset-0 rounded-full bg-cyan-400/20 blur-3xl dark:bg-cyan-400/15" aria-hidden="true"></div>
        <img src="/profile.jpg" alt="Viron Navarro" width="320" height="320" class="relative aspect-square w-56 rounded-full border border-gray-200 object-cover shadow-xl dark:border-white/15 lg:w-72" />
      </div>
    </div>
  </section>
</template>
