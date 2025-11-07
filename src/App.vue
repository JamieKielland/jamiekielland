<template>
    <div class="min-h-screen flex items-center justify-center px-4 py-8">
        <div class="w-full max-w-5xl border border-slate-200/70 rounded-2xl shadow-2xl p-6 md:p-10 flex flex-col gap-8">
            <div class="flex flex-col md:flex-row md:items-center gap-8">
                <div class="flex-1 flex flex-col">
                    <div>
                        <p
                            class="inline-block border border-slate-500/40 px-3 py-1 rounded-full text-sm uppercase w-fit mr-2">
                            Web Developer
                        </p>
                        <p
                            class="inline-block border border-slate-500/40 px-3 py-1 rounded-full text-sm uppercase w-fit mr-2">
                            Photographer
                        </p>
                        <p
                            class="inline-block border border-slate-500/40 px-3 py-1 rounded-full text-sm uppercase w-fit">
                            UX
                        </p>
                    </div>

                    <h1 class="text-4xl md:text-5xl font-bold mt-6">
                        Jamie Kielland
                    </h1>
                    <div class="leading-relaxed max-w-3xl mt-4">
                        Hi, I’m Jamie — a web developer who loves turning ideas into functional,
                        beautiful websites. I work primarily with JavaScript and React, and I’m
                        passionate about crafting sites that not only look great, but feel intuitive
                        to use. Based in Norway, I help clients — from creatives to small businesses —
                        launch their online presence with confidence.
                    </div>
                    <div class="mt-4 mb-2">If you want to do some work together just send me a mail!</div>
                    <a href="mailto:jamiekielland@gmail.com">
                        jamiekielland@gmail.com
                    </a>
                </div>
                <div class="flex-1 flex justify-center md:justify-end">
                    <div class="max-w-xs">
                        <img src="/src/assets/images/jamieB&W.png" alt="portrait of Jamie"
                            class="w-full h-full object-cover rounded-lg grayscale" />
                    </div>
                </div>
            </div>
            <div>
                <h2 class="text-sm font-semibold mb-3">Technologies:</h2>
                <Logos />
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import Logos from "./components/Logos.vue";
</script>



farmlyandelsapp@gmail.com
isthatpooponyourhead1990
