<script setup>
import ProcessCard from '../ui/ProcessCard.vue'
import { Map, Code2, TestTube, ShieldCheck, Rocket, Wrench } from "lucide-vue-next"

const processes = [
  {
    title: "Planning & Architecture",
    description: "Requirements analysis, system design, technical specifications, and architectural decision records.",
    icon: Map
  },
  {
    title: "Development",
    description: "Test-driven development, code reviews, pair programming, and continuous integration.",
    icon: Code2
  },
  {
    title: "Testing & QA",
    description: "Unit tests, integration tests, E2E testing, performance testing, and security audits.",
    icon: TestTube
  },
  {
    title: "Security & Compliance",
    description: "Security scanning, vulnerability assessment, compliance checks, and penetration testing.",
    icon: ShieldCheck
  },
  {
    title: "Deployment",
    description: "Continuous deployment, rolling updates, and rollback procedures.",
    icon: Rocket
  },
  {
    title: "Maintenance & Support",
    description: "On-call support, incident management, and ongoing maintenance.",
    icon: Wrench
  }
]
</script>

<template>
  <section
    id="Process-Timeline"
    aria-labelledby="workflow-heading"
    class="bg-gray-50 py-16 text-gray-900 dark:bg-[#0B0E14] dark:text-white sm:py-20"
  >
    <div class="mx-auto max-w-7xl px-6">
      <h2 id="workflow-heading" class="text-4xl font-extrabold tracking-tight md:text-5xl">How I build</h2>

      <ol class="ml-6 mt-8 max-w-4xl border-l-2 border-cyan-900/40 dark:border-cyan-900/60">
        <ProcessCard
          v-for="process in processes"
          :key="process.title"
          class="-ml-6"
          :title="process.title"
          :description="process.description"
          :icon="process.icon"
        />
      </ol>
    </div>
  </section>
</template>
