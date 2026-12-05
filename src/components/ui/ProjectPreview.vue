<script setup>
import { Cookie, CookingPot, Database, FlaskConical, ScanLine, Sparkles } from 'lucide-vue-next'

defineProps({
  project: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <div class="relative grid h-44 place-items-center overflow-hidden sm:h-48" :class="project.preview || 'bg-gray-100 dark:bg-[#0D1117]'">
    <figure v-if="project.preview === 'overdoughs'" class="flex w-full items-center justify-center gap-2 px-3 text-center text-xs font-semibold text-amber-50">
      <div class="grid flex-1 justify-items-center gap-2 rounded-xl border border-amber-100/20 bg-[#241a21]/80 px-1 py-4">
        <ScanLine class="h-6 w-6 text-amber-200" aria-hidden="true" />
        Kiosk / POS
      </div>
      <div class="grid flex-1 justify-items-center gap-2 rounded-xl border border-amber-100/20 bg-[#241a21]/80 px-1 py-4">
        <CookingPot class="h-6 w-6 text-amber-200" aria-hidden="true" />
        Kitchen
      </div>
      <div class="grid flex-1 justify-items-center gap-2 rounded-xl border border-amber-100/20 bg-[#241a21]/80 px-1 py-4">
        <Database class="h-6 w-6 text-amber-200" aria-hidden="true" />
        ERPNext
      </div>
    </figure>

    <div v-else-if="project.preview" class="emblem grid h-24 w-24 place-items-center rounded-full" aria-hidden="true">
      <Sparkles v-if="project.preview === 'skinstation'" class="h-10 w-10" :stroke-width="1.4" />
      <Cookie v-else-if="project.preview === 'overdoughs-website'" class="h-10 w-10" :stroke-width="1.4" />
      <FlaskConical v-else class="h-10 w-10" :stroke-width="1.4" />
    </div>

    <img v-else-if="project.image" :src="project.image" alt="" loading="lazy" class="absolute inset-0 h-full w-full object-contain" />
  </div>
</template>

<style scoped>
.overdoughs {
  background:
    radial-gradient(ellipse at 55% 105%, #965644 0%, transparent 65%),
    linear-gradient(135deg, #30272e, #542b31);
}

.overdoughs figure {
  max-width: 25rem;
}

.overdoughs-website {
  --emblem-ink: #783d4a;
  --emblem-ring: #8b465548;
  --emblem-fill: #fff4efcc;
  background:
    radial-gradient(ellipse at 18% 0%, #fbe8d9 0%, transparent 55%),
    linear-gradient(135deg, #f4dbdc, #cb899b);
}

.skinstation {
  --emblem-ink: #244a45;
  --emblem-ring: #437c7040;
  --emblem-fill: #ecf8efc7;
  background:
    radial-gradient(ellipse at 13% 10%, #f6f8e5 0%, transparent 50%),
    linear-gradient(120deg, #d7eee2, #9cc6b8);
}

.fragrance {
  --emblem-ink: #62422f;
  --emblem-ring: #92684b50;
  --emblem-fill: #fff5e5cc;
  background:
    radial-gradient(ellipse at 85% 0%, #fff4d6 0%, transparent 55%),
    linear-gradient(135deg, #f5e0c8, #c9987c);
}

.emblem {
  color: var(--emblem-ink);
  background: var(--emblem-fill);
  border: 1px solid var(--emblem-ring);
  box-shadow: 0 0 0 1rem #ffffff25, 0 0 0 2rem #ffffff15;
}
</style>
