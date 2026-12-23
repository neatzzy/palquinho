<script setup lang="ts">
defineProps<{ sway?: boolean }>()
</script>

<template>
  <!-- Fundo do pai `relative isolate`; esticado de propósito para o feixe acompanhar qualquer proporção -->
  <svg class="absolute inset-0 -z-10 w-full h-full pointer-events-none" viewBox="0 0 100 100" preserveAspectRatio="none" aria-hidden="true">
    <g :class="sway && 'light-sway'">
      <polygon points="44,0 56,0 90,88 10,88" class="light-beam fill-highlight" />
      <ellipse cx="50" cy="88" rx="40" ry="5" class="light-floor fill-hover" />
    </g>
  </svg>
</template>

<style scoped>
.light-beam,
.light-floor {
  transform-origin: 50% 0;
  animation: beam var(--motion-show) var(--ease-show) backwards;
}

.light-floor {
  transform-origin: 50% 88%;
  animation-name: floor;
  animation-delay: 200ms;
}

.light-sway {
  transform-origin: 50% 0;
  animation: sway 9s ease-in-out infinite alternate;
}

@keyframes beam {
  from { opacity: 0; transform: scaleY(0); }
}

@keyframes floor {
  from { opacity: 0; transform: scaleX(0.3); }
}

/* skewX a partir do topo: a lâmpada fica parada e a mancha de luz passeia no chão */
@keyframes sway {
  from { transform: skewX(-4deg); }
  to { transform: skewX(4deg); }
}
</style>
