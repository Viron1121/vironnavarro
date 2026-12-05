<template>
  <Navbar />
  <main id="main-content" tabindex="-1">
    <Hero />
    <Projects />
    <Experience />
    <About />
    <Techstack />
    <ProcessTimeline />
    <ContactSection />
  </main>
  <Footer />
</template>

<script setup>
    import Navbar from '../components/layout/Navbar.vue'
    import Hero from '../components/sections/Hero.vue'
    import About from '../components/sections/About.vue'
    import Techstack from '../components/sections/TechStack.vue'
    import Experience from '../components/sections/Experience.vue'
    import Projects from '../components/sections/Projects.vue'
    import ProcessTimeline from '../components/sections/ProcessTimeline.vue'
    import ContactSection from '../components/sections/ContactSection.vue'
    import Footer from '../components/layout/Footer.vue'
</script>
