<template>
    <div class="flex flex-wrap items-center justify-center gap-6">
        <span v-for="logo in techLogos" :key="logo.name" :title="logo.name" class="inline-flex">
            <a :href="logo.url" target="_blank" rel="noreferrer">
                <img :src="logo.logo" :alt="logo.name" class="w-12 object-contain transition duration-150 ease-out grayscale opacity-80
                 hover:opacity-100 hover:grayscale-0 hover:scale-180 cursor-pointer" />
            </a>
        </span>
    </div>
</template>

<script setup lang="ts">
import { techLogos } from "../assets/database";
</script>
