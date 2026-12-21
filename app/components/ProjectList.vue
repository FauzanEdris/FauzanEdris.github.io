<script setup>
import { computed } from 'vue'
import { projects } from '~/data/projects'

const props = defineProps({
  group: {
    type: String,
    default: '',
  },
})

const filteredProjects = computed(() => (
  props.group ? projects.filter(project => project.group === props.group) : projects
))
</script>

<template>
  <article v-for="project in filteredProjects" :key="project.title" class="project">
    <div class="project-meta">
      <span class="project-category">{{ project.category }}</span>
      {{ project.role }}
    </div>
    <div>
      <h4>{{ project.title }}</h4>
      <p>{{ project.description }}</p>
      <div class="tags">{{ project.technologies.join(' / ') }}</div>
      <p v-if="project.slug"><NuxtLink class="text-link" :to="`/projects/${project.slug}/`">Explore {{ project.title }} ↗</NuxtLink></p>
      <p v-if="project.links?.length">
        <template v-for="(link, linkIndex) in project.links" :key="link.url">
          <span v-if="linkIndex"> · </span><a class="text-link" :href="link.url">{{ link.label }} ↗</a>
        </template>
      </p>
    </div>
  </article>
</template>
