<script setup lang="ts">
import { ref } from 'vue';
import type { Project } from '../../types';
import ProjectCard from '../common/ProjectCard.vue';

const projects = ref<Project[]>([
  {
    id: 1,
    title: 'FisioClinic',
    description: 'Plataforma SaaS multi-tenant para clínicas de fisioterapia e pilates: pacientes, planos, agenda, evolução clínica com anamnese e anexos de prontuário, faturamento e dashboard financeiro. Cada clínica tem endereço e identidade visual próprios, com dados isolados por Row-Level Security no PostgreSQL. Segurança em camadas: JWT em cookie HttpOnly com CSRF, RBAC com 4 perfis, criptografia de dados pessoais e máscara LGPD. 36 especificações entregues, cobertura mínima de 90% no back-end exigida pelo pipeline e deploy em VPS própria com CI/CD no GitLab, HTTPS via Caddy e backup cifrado.',
    imageUrl: '/fisioclinic.png',
    technologies: ['Java 25', 'Spring Boot 4.1', 'React 19', 'PostgreSQL', 'Docker', 'GitLab CI'],
    githubUrl: 'https://github.com/ramons02/Clinica_fisio.back',
    demoUrl: 'https://fisioapp-nu.vercel.app/'
  }
]);
</script>

<template>
  <section id="projects" class="py-24">
    <div class="container mx-auto px-6 max-w-6xl">
      <div v-reveal3d class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-white mb-4 tracking-tight">Projetos em Destaque</h2>
        <p class="text-slate-400 text-lg max-w-2xl mx-auto font-light">
          Uma seleção de projetos recentes que demonstram minhas habilidades técnicas e foco em experiência do usuário.
        </p>
      </div>

      <div class="flex flex-wrap justify-center gap-8">
        <div
          v-for="(project, index) in projects"
          :key="project.id"
          v-reveal3d="{ delay: index * 0.1 }"
          class="w-full sm:w-[380px]"
        >
          <ProjectCard :project="project" />
        </div>
      </div>
    </div>
  </section>
</template>
