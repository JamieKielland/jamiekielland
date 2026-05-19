<template>
  <div class="grid grid-cols-2 gap-3 sm:grid-cols-3 lg:grid-cols-5 xl:grid-cols-7">
    <a
      v-for="logo in techLogos"
      :key="logo.name"
      :href="logo.url"
      :aria-label="`Learn more about ${logo.name}`"
      target="_blank"
      rel="noopener noreferrer"
      class="group flex min-h-28 flex-col items-center justify-center gap-3 border border-[#d8d0c3] bg-white/75 p-4 text-center shadow-sm transition hover:-translate-y-1 hover:border-[#123c38] hover:bg-[#123c38] hover:shadow-xl focus:outline-none focus:ring-2 focus:ring-[#ff7f59] focus:ring-offset-2 focus:ring-offset-[#f6f2ea]"
    >
      <span class="flex h-12 w-12 items-center justify-center">
        <img
          :src="logo.logo"
          :alt="`${logo.name} logo`"
          class="max-h-11 max-w-11 object-contain transition duration-200 group-hover:scale-110"
        />
      </span>
      <span class="text-sm font-bold text-[#17211f] transition group-hover:text-[#f6f2ea]">
        {{ logo.name }}
      </span>
    </a>
  </div>
</template>

<script setup lang="ts">
import { techLogos } from "../assets/database";
</script>
