<template>
  <main class="min-h-screen overflow-hidden bg-[#f6f2ea] text-[#17211f]">
    <section class="relative bg-[#123c38] px-5 py-6 text-[#f6f2ea] sm:px-8 lg:px-12">
      <div class="mx-auto flex max-w-7xl flex-col gap-10">
        <nav class="flex items-center justify-between text-[#f6f2ea]">
          <a href="#top" class="text-sm font-bold uppercase tracking-[0.2em]">
            Jamie Kielland
          </a>
          <div class="flex items-center gap-3 text-sm">
            <a class="hidden transition hover:text-[#ff7f59] sm:inline" href="#work">Work</a>
            <a class="hidden transition hover:text-[#ff7f59] sm:inline" href="#stack">Stack</a>
            <a
              class="rounded-full border border-[#f6f2ea]/35 px-4 py-2 font-semibold transition hover:border-[#ff7f59] hover:bg-[#ff7f59] hover:text-[#17211f]"
              href="mailto:post@jamiekielland.com"
            >
              Email me
            </a>
          </div>
        </nav>

        <div id="top" class="grid min-h-[calc(100vh-6rem)] items-center gap-10 py-10 lg:grid-cols-[1.08fr_0.92fr]">
          <div class="max-w-3xl">
            <div class="mb-6 flex flex-wrap gap-2">
              <span
                v-for="tag in tags"
                :key="tag"
                class="rounded-full border border-[#b7eadf]/35 bg-[#f6f2ea]/10 px-3 py-1 text-xs font-bold uppercase tracking-[0.16em] text-[#b7eadf]"
              >
                {{ tag }}
              </span>
            </div>

            <h1 class="max-w-4xl text-5xl font-black leading-none sm:text-6xl lg:text-7xl">
              I build tidy, fast web experiences with a human pulse.
            </h1>
            <p class="mt-6 max-w-2xl text-lg leading-8 text-[#dce7df]">
              Hi, I'm Jamie, a Norway-based developer and photographer turning practical ideas into
              websites that feel sharp, calm, and easy to use.
            </p>

            <div class="mt-8 flex flex-col gap-3 sm:flex-row">
              <a
                class="inline-flex items-center justify-center rounded-full bg-[#ff7f59] px-6 py-3 font-bold text-[#17211f] shadow-[0_18px_35px_rgba(255,127,89,0.22)] transition hover:-translate-y-0.5 hover:bg-[#ff936f]"
                href="mailto:post@jamiekielland.com"
              >
                Start a project
              </a>
              <a
                class="inline-flex items-center justify-center rounded-full border border-[#f6f2ea]/30 px-6 py-3 font-bold text-[#f6f2ea] transition hover:-translate-y-0.5 hover:border-[#b7eadf] hover:text-[#b7eadf]"
                href="#work"
              >
                See what I do
              </a>
            </div>
          </div>

          <div class="mx-auto w-full max-w-sm lg:max-w-md">
            <div class="border border-[#b7eadf]/25 bg-[#f6f2ea]/8 p-5 shadow-2xl backdrop-blur">
              <div class="relative mx-auto aspect-square max-w-80">
                <div class="absolute inset-6 bg-[#ff7f59]" aria-hidden="true"></div>
                <img
                  :src="portraitImage"
                  alt="Portrait of Jamie Kielland"
                  class="relative h-full w-full rounded-full border-8 border-[#f6f2ea] bg-[#f6f2ea] object-cover shadow-xl"
                />
              </div>
              <div class="mt-6 border-t border-[#b7eadf]/25 pt-5">
                <p class="text-sm font-bold uppercase tracking-[0.18em] text-[#b7eadf]">Currently</p>
                <p class="mt-2 text-lg font-black">Building thoughtful websites from Norway.</p>
                <a
                  class="mt-4 inline-flex font-bold text-[#ff7f59] transition hover:text-[#ffad93]"
                  href="mailto:post@jamiekielland.com"
                >
                  post@jamiekielland.com
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="work" class="px-5 py-16 sm:px-8 lg:px-12">
      <div class="mx-auto max-w-7xl">
        <div class="grid gap-10 lg:grid-cols-[0.9fr_1.1fr] lg:items-start">
          <div class="max-w-2xl">
            <p class="text-sm font-bold uppercase tracking-[0.18em] text-[#c65138]">What I bring</p>
            <h2 class="mt-3 text-3xl font-black leading-tight sm:text-5xl">
              Calm front-end work for people who need the web to feel easy.
            </h2>
            <p class="mt-5 leading-7 text-[#52605d]">
              I can help shape the idea, design the interface, build the site, and get it ready to
              share. The focus is practical: clear messaging, responsive layouts, fast pages, and
              small details that make the whole thing feel cared for.
            </p>
          </div>

          <div class="border-y border-[#d8d0c3]">
            <article
              v-for="service in services"
              :key="service.title"
              class="grid gap-4 border-b border-[#d8d0c3] py-6 last:border-b-0 sm:grid-cols-[8rem_1fr]"
            >
              <div class="flex items-center gap-3">
                <span class="h-3 w-3 bg-[#ff7f59]" aria-hidden="true"></span>
                <span class="text-sm font-black uppercase tracking-[0.16em] text-[#123c38]">
                  {{ service.mark }}
                </span>
              </div>
              <div>
                <h3 class="text-2xl font-black">{{ service.title }}</h3>
                <p class="mt-2 max-w-2xl leading-7 text-[#52605d]">{{ service.copy }}</p>
              </div>
            </article>
          </div>
        </div>
      </div>
    </section>

    <section class="bg-[#17211f] px-5 py-14 text-[#f6f2ea] sm:px-8 lg:px-12">
      <div class="mx-auto grid max-w-7xl gap-8 lg:grid-cols-[0.7fr_1.3fr] lg:items-center">
        <div>
          <p class="text-sm font-bold uppercase tracking-[0.18em] text-[#ff7f59]">Good fit for</p>
          <h2 class="mt-3 text-3xl font-black leading-tight sm:text-4xl">
            Small teams, makers, and creative businesses.
          </h2>
        </div>

        <div class="grid gap-4 md:grid-cols-3">
          <article
            v-for="fit in fitItems"
            :key="fit.title"
            class="border border-[#b7eadf]/20 bg-[#f6f2ea]/5 p-5"
          >
            <p class="text-sm font-black uppercase tracking-[0.16em] text-[#b7eadf]">{{ fit.label }}</p>
            <h3 class="mt-4 text-xl font-black">{{ fit.title }}</h3>
            <p class="mt-3 text-sm leading-6 text-[#cbd8d1]">{{ fit.copy }}</p>
          </article>
        </div>
      </div>
    </section>

    <section id="stack" class="px-5 py-14 sm:px-8 lg:px-12">
      <div class="mx-auto max-w-7xl">
        <div class="mb-8">
          <div>
            <p class="text-sm font-bold uppercase tracking-[0.18em] text-[#c65138]">Tools I use</p>
            <h2 class="mt-3 text-3xl font-black sm:text-4xl">A practical front-end stack.</h2>
          </div>
        </div>
        <Logos />
      </div>
    </section>

    <footer class="px-5 pb-8 sm:px-8 lg:px-12">
      <div
        class="mx-auto flex max-w-7xl flex-col justify-between gap-4 border-t border-[#d8d0c3] pt-6 text-sm text-[#52605d] sm:flex-row"
      >
        <p>Designed and built by Jamie Kielland.</p>
        <a class="font-bold text-[#123c38] transition hover:text-[#c65138]" href="mailto:post@jamiekielland.com">
          post@jamiekielland.com
        </a>
      </div>
    </footer>
  </main>
</template>

<script setup lang="ts">
import Logos from "./components/Logos.vue";
import portraitImage from "./assets/images/jamieB&W.png";

const tags = ["Web developer", "UX minded", "Photographer"];

const services = [
  {
    mark: "Plan",
    title: "Turn loose ideas into a clear direction",
    copy: "Map the pages, content, user journeys, and visual tone so the project has shape before the build starts.",
  },
  {
    mark: "Build",
    title: "Create responsive interfaces that feel polished",
    copy: "Develop clean Vue, JavaScript, and CSS with accessible structure, strong spacing, and details that hold up on mobile.",
  },
  {
    mark: "Ship",
    title: "Get the site live and easy to maintain",
    copy: "Handle deployment, tidy project structure, performance checks, and handover notes so the site is not fragile after launch.",
  },
];

const fitItems = [
  {
    label: "New",
    title: "A first proper website",
    copy: "For a project, service, or portfolio that needs to look credible and be easy to update.",
  },
  {
    label: "Refresh",
    title: "A cleaner version of what exists",
    copy: "For sites that have the right idea, but need better structure, spacing, copy, or mobile polish.",
  },
  {
    label: "Support",
    title: "Front-end help on a build",
    copy: "For designers, founders, or teams who need someone to turn screens and ideas into working pages.",
  },
];
</script>
