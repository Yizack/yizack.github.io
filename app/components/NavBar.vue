<script setup lang="ts">
import type { NavigationMenuItem } from "@nuxt/ui";

const route = useRoute();

const pages = computed<NavigationMenuItem[]>(() => [
  {
    label: "Projects",
    to: "#projects",
    active: route.hash === "#projects"
  },
  {
    label: "Experience",
    to: "#experience",
    active: route.hash === "#experience"
  },
  {
    label: "About",
    to: "#about",
    active: route.hash === "#about"
  },
  {
    label: "Resume",
    to: "/Eliezer_RANGEL_Resume_EN.pdf",
    external: true
  }
]);
</script>

<template>
  <UHeader
    class="top-0 z-50 border-b border-default bg-default/90 py-1 backdrop-blur-sm"
    toggle-side="left"
    :toggle="{
      icon: 'tabler:menu-2',
    }"
    :ui="{
      center: 'w-full',
    }"
  >
    <UNavigationMenu
      :items="pages"
      color="neutral"
      class="ms-auto"
      :ui="{
        list: 'gap-4',
        link: [
          'text-sm text-toned underline-offset-4',
          'hover:text-default hover:underline',
          'data-active:text-primary data-active:underline',
          'focus-visible:outline focus-visible:outline-2 focus-visible:outline-primary',
          'before:hidden',
        ].join(' '),
        linkLabel: 'text-default',
      }"
    />

    <template #right>
      <UColorModeButton />
    </template>

    <template #title>
      <div class="flex items-center gap-2">
        <h1>Yizack Rangel</h1>
      </div>
    </template>

    <template #body>
      <UNavigationMenu :items="pages" orientation="vertical" class="-mx-2.5" />
    </template>
  </UHeader>
</template>
