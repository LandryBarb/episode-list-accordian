<script setup lang="ts">
import { ref } from 'vue';
import EpisodeItem from './EpisodeItem.vue';

interface Episode {
    id: number;
    title: string;
    description: string;
    duration: string;
}

const props = defineProps<{
    episodes: Episode[];
}>();

const openIndex = ref<number | null>(0);

function toggle(index: number) {
    openIndex.value = openIndex.value === index ? null : index;
}

function onKeydown(e : KeyboardEvent, index: number){
    const max = props.episodes.length - 1;

switch (e.key) {
        case "ArrowDown":
    e.preventDefault();
    openIndex.value = index === max ? 0 : index + 1;
    break;
        case "ArrowUp":
    e.preventDefault();
    openIndex.value = index === 0 ? max : index - 1;
    break;
             case "Home":
    e.preventDefault();
    openIndex.value = 0;
    break;
    case "End":
    e.preventDefault();
    openIndex.value = max;
    break;
    case "Enter":
    case " ":
    e.preventDefault();
    toggle(index);
    break;
}
}
</script>

<template>
  <div class="accordion" role="region">
    <h2 class="sr-only">Episode List</h2>

    <ul class="list">
      <li
        v-for="(ep, i) in episodes"
        :key="ep.id"
        class="item"
      >
        <EpisodeItem
          :episode="ep"
          :index="i"
          :open="openIndex === i"
          @toggle="toggle"
          @keydown="onKeydown"
        />
      </li>
    </ul>
  </div>
</template>

<style scoped>
.list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.item + .item {
  margin-top: 0.5rem;
}
</style>