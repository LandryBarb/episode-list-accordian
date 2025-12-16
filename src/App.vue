<script setup lang="ts">
import EpisodeAccordion from "./components/EpisodeAccordian.vue";

const episodes = [
  {
    id: 1,
    title: "Episode 1: The Pilot",
    description: "The world is introduced, and chaos begins.",
    duration: "48m",
  },
  {
    id: 2,
    title: "Episode 2: Into the Depths",
    description: "Our heroes dive deeper into the unknown.",
    duration: "52m",
  },
  {
    id: 3,
    title: "Episode 3: Revelation",
    description: "Secrets come to light, changing everything.",
    duration: "45m",
  },
];
</script>

<template>
  <main style="max-width: 600px; margin: 2rem auto;">
    <EpisodeAccordion :episodes="episodes" />
  </main>
</template>
