<script setup>
import { Cloud, Code2, Database, GitBranch, ShoppingBag, Workflow } from 'lucide-vue-next'
import TechCard from '../ui/TechCard.vue'

const skillGroups = [
  {
    title: 'Web development',
    icon: Code2,
    items: ['PHP', 'Laravel', 'React', 'Vue.js', 'TypeScript', 'Python'],
  },
  {
    title: 'E-commerce & CMS',
    icon: ShoppingBag,
    items: ['Shopify', 'Liquid', 'WordPress'],
  },
  {
    title: 'Business systems & automation',
    icon: Workflow,
    items: ['Microsoft Power Automate', 'SharePoint', 'ERPNext'],
  },
  {
    title: 'Development workflows',
    icon: GitBranch,
    items: ['GitHub Actions', 'GitLab CI/CD', 'Git', 'Local development'],
  },
  {
    title: 'Databases & storage',
    icon: Database,
    items: ['MySQL', 'PostgreSQL', 'SQL Server', 'MongoDB', 'Redis', 'Supabase'],
  },
  {
    title: 'Cloud & infrastructure',
    icon: Cloud,
    items: ['AWS', 'Ubuntu', 'Nginx', 'SSH', 'Linux permissions', 'systemd', 'UFW'],
  },
]

const supportingTools = [
  {
    title: 'Design & collaboration',
    items: ['Figma', 'Postman', 'Jira', 'Confluence', 'Slack'],
  },
  {
    title: 'AI-assisted development',
    items: ['ChatGPT', 'Gemini', 'Cursor'],
  },
]
</script>

<template>
  <section
    id="Tech-Stack"
    aria-labelledby="skills-heading"
    class="bg-white py-16 text-gray-900 dark:bg-[#121218] dark:text-white sm:py-20"
  >
    <div class="mx-auto max-w-7xl px-6">
      <h2 id="skills-heading" class="text-4xl font-extrabold tracking-tight md:text-5xl">
        Technical <span class="text-cyan-700 dark:text-cyan-400">skills</span>
      </h2>

      <div class="mt-8 grid gap-4 md:grid-cols-2 lg:grid-cols-3">
        <TechCard
          v-for="group in skillGroups"
          :key="group.title"
          :title="group.title"
          :icon="group.icon"
          :items="group.items"
        />
      </div>

      <div class="mt-6 grid gap-5 rounded-2xl border border-cyan-200 bg-cyan-50 p-5 dark:border-cyan-900 dark:bg-[#102127] sm:grid-cols-[minmax(0,1fr)_minmax(0,2fr)] sm:items-center sm:p-6">
        <h3 class="text-xl font-bold tracking-tight">Local development at REIS Holdings</h3>
        <p class="text-sm leading-relaxed text-gray-700 dark:text-gray-300 sm:text-base">
          I created a GitHub Actions workflow for our internal ticketing system and set up local
          environments for the ticketing system, Overdoughs, and Fragrance Factory so teammates
          could run and test changes independently of production.
        </p>
      </div>

      <dl class="mt-6 grid gap-4 border-t border-gray-200 pt-5 text-sm dark:border-gray-800 md:grid-cols-2">
        <div v-for="group in supportingTools" :key="group.title">
          <dt class="font-semibold text-gray-800 dark:text-gray-200">{{ group.title }}</dt>
          <dd class="mt-1 text-gray-600 dark:text-gray-400">{{ group.items.join(' · ') }}</dd>
        </div>
      </dl>
    </div>
  </section>
</template>
