<script setup>
import { computed, ref } from 'vue'
import ProjectCard from '../ui/ProjectCard.vue'
import ProjectModal from '../ui/ProjectModal.vue'

const categories = ['All Projects', 'Websites', 'Full-Stack', 'Laravel', 'Vue.js', 'React', 'Mobile']
const activeCategory = ref('All Projects')
const selectedProject = ref(null)

const projects = [
  {
    id: 'overdoughs',
    title: 'Overdoughs Store Platform',
    role: 'Retail systems · Test/demo',
    summary: 'A retail platform that connects self-service ordering, cashier checkout, kitchen preparation, and ERP records.',
    details: [
      'A self-service kiosk and Android cashier app support ordering and checkout. Kitchen and pickup displays track orders through preparation and handoff.',
      'Offline checkout queues sales for replay when the connection returns. The local and cloud ERPNext environments synchronize sales and stock data.',
    ],
    preview: 'overdoughs',
    category: 'Full-Stack',
    tags: ['Android', 'Python', 'ERPNext', 'Frappe'],
  },
  {
    id: 'overdoughs-website',
    title: 'Overdoughs.ph',
    role: 'Shopify storefront maintenance',
    summary: 'I help maintain Overdoughs’ online storefront, where customers can browse baked goods and coffee and place orders.',
    details: [
      'Customers can build assorted crinkle boxes and find nearby cafés through the store directory.',
    ],
    preview: 'overdoughs-website',
    category: 'Websites',
    tags: ['Shopify', 'E-commerce'],
    liveUrl: 'https://overdoughs.ph/',
  },
  {
    id: 'skinstation',
    title: 'SkinStation.ph',
    role: 'Website maintenance',
    summary: 'I maintain SkinStation’s public website, where customers explore treatments, find clinics, and access booking and shopping links.',
    preview: 'skinstation',
    category: 'Websites',
    tags: ['Site maintenance', 'Service catalog'],
    liveUrl: 'https://skinstation.ph/',
  },
  {
    id: 'fragrance-factory',
    title: 'Fragrance Factory by Chemworld',
    role: 'E-commerce website',
    summary: 'A perfumery supplies storefront with a product catalog, online shopping, and a physical store locator.',
    details: [
      'Shoppers can browse fragrance oils, bottles, premixes, and raw materials. The site also features perfume-making workshops.',
    ],
    preview: 'fragrance',
    category: 'Websites',
    tags: ['E-commerce', 'Product catalog'],
    liveUrl: 'https://fragrancefactory.ph/',
  },
  {
    id: 'rarejob',
    title: 'RareJob Online English School',
    role: 'Systems engineer',
    summary: 'Supported RareJob’s tutor and student websites, delivering fixes and feature updates and resolving 50+ technical tickets per month.',
    image: '/rarejob.png',
    category: 'Full-Stack',
    tags: ['Laravel', 'Yii', 'Vue.js', 'TypeScript'],
    liveUrl: 'https://www.rarejob.com.ph',
  },
  {
    id: 'curemed',
    title: 'Curemed Pharmacy Information System',
    role: 'Internal application',
    summary: 'Built a hospital pharmacy system with inventory and sales dashboards, plus patient record management.',
    image: '/curemed.png',
    category: 'Full-Stack',
    tags: ['Laravel', 'React', 'PHP'],
  },
  {
    id: 'mms',
    title: 'MMS Inventory Management System',
    role: 'Internal application',
    summary: 'Maintained the inventory management platform, shipped feature updates, and resolved 30+ technical tickets per month.',
    image: '/mms.png',
    category: 'Full-Stack',
    tags: ['Laravel', 'Blade', 'MySQL'],
  },
  {
    id: 'habit-tracker',
    title: 'Habit Tracker',
    role: 'Personal mobile project',
    summary: 'A mobile app that tracks daily habits and progress and supports sign-in with Google OAuth.',
    image: '/habit.png',
    category: 'Full-Stack',
    tags: ['Laravel', 'React Native', 'Google Cloud', 'Mobile'],
  },
  {
    id: 'readme-generator',
    title: 'README Generator',
    role: 'Developer tool',
    summary: 'A web tool for drafting and previewing project README files.',
    image: '/readme.png',
    category: 'React',
    tags: ['React', 'CSS'],
    liveUrl: 'https://readme-generator.viron3210.workers.dev/',
  },
]

const filteredProjects = computed(() => {
  if (activeCategory.value === 'All Projects') return projects

  return projects.filter(project =>
    project.category === activeCategory.value || project.tags.includes(activeCategory.value)
  )
})
</script>

<template>
  <section id="projects" aria-labelledby="projects-heading" class="bg-white py-16 text-gray-900 dark:bg-[#121218] dark:text-white sm:py-20">
    <div class="mx-auto max-w-7xl px-6">
      <h2 id="projects-heading" class="text-4xl font-extrabold tracking-tight md:text-5xl">
        Featured <span class="text-cyan-700 dark:text-cyan-400">projects</span>
      </h2>

      <div role="group" aria-label="Filter projects" class="mb-8 mt-6 flex flex-wrap gap-2 sm:gap-3">
        <button
          v-for="category in categories"
          :key="category"
          type="button"
          :aria-pressed="activeCategory === category"
          class="rounded-lg border px-4 py-2 text-sm font-semibold transition-colors"
          :class="activeCategory === category
            ? 'border-cyan-700 bg-cyan-700 text-white dark:border-cyan-400 dark:bg-cyan-400 dark:text-gray-950'
            : 'border-gray-200 bg-gray-50 text-gray-700 hover:border-cyan-600 dark:border-gray-800 dark:bg-[#161B22] dark:text-gray-300 dark:hover:border-cyan-500'"
          @click="activeCategory = category"
        >
          {{ category }}
        </button>
      </div>

      <p class="sr-only" role="status">{{ filteredProjects.length }} projects shown</p>
      <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
        <ProjectCard
          v-for="project in filteredProjects"
          :key="project.id"
          :project="project"
          @open="selectedProject = project"
        />
      </div>
    </div>

    <Teleport to="body">
      <ProjectModal :project="selectedProject" @close="selectedProject = null" />
    </Teleport>
  </section>
</template>
