<script setup lang="ts">
import { ref, onMounted, watch } from "vue";

const props = defineProps<{
  episode: {
    id: number;
    title: string;
    description: string;
    duration: string;
  };
  index: number;
  open: boolean;
}>();

const emit = defineEmits(["toggle", "keydown"]);

const panel = ref<HTMLElement | null>(null);
const height = ref("0px");

function updateHeight() {
  if (panel.value) {
    height.value = props.open ? panel.value.scrollHeight + "px" : "0px";
  }
}

onMounted(updateHeight);
watch(() => props.open, updateHeight);
</script>

<template>
  <div class="episode">
    <h3>
      <button
        class="header"
        :aria-expanded="open"
        :aria-controls="`panel-${index}`"
        :id="`header-${index}`"
        @click="emit('toggle', index)"
        @keydown="emit('keydown', $event, index)"
      >
        <span>{{ episode.title }}</span>
        <span class="duration">{{ episode.duration }}</span>
      </button>
    </h3>

    <div
      class="panel-wrapper"
      :id="`panel-${index}`"
      role="region"
      :aria-labelledby="`header-${index}`"
      :style="{ height }"
    >
      <div class="panel" ref="panel">
        <p>{{ episode.description }}</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.header {
  width: 100%;
  background: var(--color-surface);
  padding: 1rem;
  border: none;
  text-align: left;
  font-size: 1rem;
  display: flex;
  justify-content: space-between;
  border-radius: var(--radius-md);
  cursor: pointer;
}

.header:hover {
  background: #202020;
}

.panel-wrapper {
  overflow: hidden;
  transition: height var(--transition-slow);
}

.panel {
  padding: 1rem;
  background: #121212;
  border-radius: 0 0 var(--radius-md) var(--radius-md);
}

.duration {
  color: var(--color-text-muted);
}
</style>
