<script setup>
    import ExperienceCard from '../ui/ExperienceCard.vue'

    const experiences = [
    {
        company: "REIS Holdings, Inc.",
        role: "Full-Stack Web Developer",
        year: "07/2026 - Present",
        techStack: ["Shopify Liquid", "WordPress", "Microsoft Power Automate", "SharePoint", "GitHub Actions", "PHP", "MongoDB", "ERPNext"],
        achievements: [
            "Maintain business systems used by 120 branches across the Philippines and support the migration of ERP workflows to ERPNext.",
            "Build reusable Shopify Liquid components from Figma designs and contribute to WordPress-to-Shopify migrations.",
            "Maintain and improve the SkinStation, Overdoughs, and Fragrance Factory websites.",
            "Created a GitHub Actions workflow for the internal ticketing system and enabled teammates to run and test the ticketing system, Overdoughs, and Fragrance Factory locally, independently of production.",
            "Automate internal memo announcements with Microsoft Power Automate."
        ]
    },
    {
        company: "Freelance",
        role: "Web Developer",
        year: "09/2025 - Present",
        location: "Remote",
        techStack: ["Laravel", "React", "MySQL", "Tailwind"],
        achievements: [
            "Build and maintain client websites.",
            "Scope features from client requirements and create prototypes to gather feedback.",
            "Implement features, fix bugs, and improve application performance."
        ]
    },
    {
        company: "RareJob Philippines Inc.",
        role: "Systems Engineer",
        year: "02/2025 - 10/2025",
        location: "Remote",
        techStack: ["Laravel", "Vue.js", "Yii", "MySQL", "GitLab CI/CD", "Figma", "AWS", "Jira", "Confluence", "Postman"],
        achievements: [
            "Supported RareJob’s tutor and student websites, investigated issues, and deployed fixes and feature updates.",
            "Implemented authentication and role-based access and optimized database queries.",
            "Reviewed code and estimated project timelines with the Website Support Team.",
        ]
    },
    {
        company: "National Center for Mental Health",
        role: "Full-Stack Developer",
        year: "09/2023 - 01/2025",
        location: "Onsite",
        techStack: ["Laravel", "React", "TypeScript", "MySQL", "GitLab CI/CD", "Figma", "Postman"],
        achievements: [
            "Developed the Mental Health Information System with interfaces in Blade, React, and TypeScript and backend logic in Laravel and MySQL.",
            "Built APIs to exchange data between systems and resolved issues across the application.",
            "Worked with stakeholders to gather requirements and share development updates."
        ]
    }
    ]
</script>

<template>
    <section class="bg-gray-50 dark:bg-[#0B0E14] text-gray-900 dark:text-white py-24 transition-colors duration-300" id="experience">

        <div class="max-w-7xl mx-auto px-6">

            <span class="text-cyan-600 dark:text-cyan-400 text-sm tracking-widest uppercase">
                Career Journey
            </span>

            <h2 class="mt-4 text-4xl md:text-5xl font-extrabold">
                Experience
            </h2>

            <div class="mt-16 space-y-10">

                <ExperienceCard
                    v-for="exp in experiences"
                    :key="exp.company"
                    :company="exp.company"
                    :role="exp.role"
                    :year="exp.year"
                    :location="exp.location"
                    :techStack="exp.techStack"
                    :achievements="exp.achievements"
                />

            </div>

        </div>

    </section>
</template>
