<script setup lang="ts">
useHead({
  title: "Yizack Rangel's Portfolio"
});

const visibleProjectCount = ref(25);
const isProjectModalOpen = ref(false);
const selectedProject = ref<(typeof portfolio.projects)[number] | null>(null);

const technologyIcons = new Map(
  portfolio.skills.flatMap(skill =>
    skill.stack.map(stack => [stack.name.toLowerCase(), stack.icon] as const)
  )
);

const visibleProjects = computed(() =>
  portfolio.projects.slice(0, visibleProjectCount.value)
);

const projectTechnologies = computed(() =>
  (selectedProject.value?.technologies ?? []).map(name => ({
    name,
    icon: technologyIcons.get(name.toLowerCase())
      ?? [...technologyIcons].find(([skill]) => name.toLowerCase().startsWith(skill))?.[1]
  }))
);

const showMoreProjects = () => {
  visibleProjectCount.value = Math.min(
    visibleProjectCount.value + 6,
    portfolio.projects.length
  );
};

const openProjectDetails = (project: (typeof portfolio.projects)[number]) => {
  selectedProject.value = project;
  isProjectModalOpen.value = true;
};
</script>

<template>
  <main>
    <UContainer class="py-6">
      <section
        id="about"
        class="grid grid-cols-1 gap-6 scroll-mt-24 lg:grid-cols-3 lg:gap-8"
      >
        <div class="lg:col-span-2">
          <h2 class="mb-4 flex items-center gap-2 text-2xl font-bold sm:text-3xl">
            <Icon name="solar:user-id-outline" size="2rem" aria-hidden="true" />
            About Me
          </h2>
          <div class="space-y-4 text-toned">
            <p>
              I like developing web applications and API integrations, mainly using
              <NuxtLink
                to="https://nuxt.com"
                target="_blank"
                rel="noopener noreferrer"
                class="underline underline-offset-4"
              >
                Nuxt
              </NuxtLink>, the
              <NuxtLink
                to="https://vuejs.org"
                target="_blank"
                rel="noopener noreferrer"
                class="underline underline-offset-4"
              >
                Vue
              </NuxtLink>
              framework, and serverless services for high performance at low cost.
            </p>
            <p>
              My passion for computers began at 14. I created blogs, explored HTML editors, and
              learned Java and JavaScript through tutorials, driven by curiosity and a desire to learn.
            </p>
            <p>
              I studied Computer Systems Engineering at the Technological University of Panama and
              remain passionate about computers and emerging technologies. My experience includes
              web and mobile app development, API integrations, server management, domain
              administration, automation, databases, testing, and continuous integration.
            </p>
          </div>
          <div class="mt-5 flex flex-wrap items-center gap-4">
            <UButton :to="`mailto:${portfolio.email}`" color="primary" leading-icon="solar:mailbox-linear">
              Email me
            </UButton>
            <nav aria-label="Social links" class="flex items-center gap-3">
              <NuxtLink
                v-for="social in portfolio.socials"
                :key="social.name"
                :to="social.url"
                :aria-label="social.name"
                :title="social.name"
                target="_blank"
                rel="noopener noreferrer"
                class="text-toned hover:text-default"
              >
                <Icon :name="social.icon" size="1.75rem" aria-hidden="true" />
              </NuxtLink>
            </nav>
          </div>
        </div>
        <aside class="flex flex-col gap-5">
          <div>
            <h3 class="mb-2 flex items-center gap-2 text-lg font-semibold">
              <Icon name="solar:map-point-hospital-linear" size="1.5rem" aria-hidden="true" />
              <span>Location</span>
            </h3>
            <p class="flex items-center gap-2 text-toned">
              <img :src="portfolio.flag" alt="" class="size-5">
              <span>{{ portfolio.location }}</span>
            </p>
          </div>
          <div>
            <h3 class="mb-2 flex items-center gap-2 text-lg font-semibold">
              <Icon name="bi:translate" size="1.5rem" aria-hidden="true" />
              Languages
            </h3>
            <ul class="flex flex-col gap-3 text-sm">
              <li
                v-for="language in portfolio.languages"
                :key="language.name"
                class="flex flex-col gap-1"
              >
                <span>{{ language.name }}: {{ language.level }}</span>
                <UProgress :model-value="language.p" size="xl" />
              </li>
            </ul>
          </div>
        </aside>
      </section>

      <USeparator class="my-6" />

      <section id="projects" class="scroll-mt-24">
        <h2 class="mb-4 flex items-center gap-2 text-2xl font-bold sm:text-3xl">
          <Icon name="solar:programming-linear" size="2rem" aria-hidden="true" />
          Projects
          <span class="text-base font-normal">(<span class="text-primary">{{ portfolio.projects.length }}</span>)</span>
        </h2>
        <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 xl:grid-cols-3">
          <article
            v-for="project in visibleProjects"
            :key="project.name"
            class="group relative flex h-full flex-col overflow-hidden rounded-md bg-elevated"
          >
            <ImageCarousel
              v-if="project.images && project.images.length"
              :images="project.images"
              class="relative z-10 cursor-pointer"
              @click="openProjectDetails(project)"
            />
            <div class="relative flex flex-1 flex-col p-4">
              <button
                type="button"
                :aria-label="`View details for ${project.name}`"
                class="absolute inset-0 z-0 rounded-md focus-visible:outline focus-visible:outline-2 focus-visible:outline-primary"
                @click="openProjectDetails(project)"
              />
              <div class="pointer-events-none relative z-10 flex flex-1 flex-col">
                <h3 class="mb-2 text-lg font-semibold underline-offset-4 group-hover:underline group-focus-within:underline">
                  {{ project.name }}
                </h3>
                <p class="text-sm text-muted">
                  {{ project.period }}
                </p>
                <p class="text-toned">
                  {{ project.description }}
                </p>
                <div class="ms-auto">
                  <UButton
                    color="neutral"
                    variant="link"
                    size="sm"
                    class="pointer-events-auto relative z-20 p-0"
                    trailing-icon="tabler:chevron-right"
                    @click="openProjectDetails(project)"
                  >
                    View details
                  </UButton>
                </div>
              </div>
            </div>
            <div v-if="project.url || project.github" class="mt-auto flex w-full">
              <UButton
                v-if="project.github"
                :to="project.github"
                target="_blank"
                rel="noopener noreferrer"
                color="neutral"
                variant="soft"
                class="light:bg-slate-700 light:text-inverted light:hover:bg-slate-700/90
                  dark:bg-accented dark:hover:bg-accented/75 flex items-center justify-center
                  rounded-none px-4 py-3"
                :class="project.url ? 'w-1/2' : 'w-full'"
              >
                <Icon name="bi:github" size="1rem" aria-hidden="true" />
                <strong class="ms-1">View source</strong>
              </UButton>
              <UButton
                v-if="project.url"
                :to="project.url"
                target="_blank"
                rel="noopener noreferrer"
                color="primary"
                variant="solid"
                class="flex items-center justify-center rounded-none px-4 py-3"
                :class="project.github ? 'w-1/2' : 'w-full'"
              >
                <Icon name="solar:square-bottom-up-linear" size="1rem" aria-hidden="true" />
                <strong class="ms-1">Visit site</strong>
              </UButton>
            </div>
          </article>
        </div>
        <div class="mt-4 flex justify-center">
          <UButton
            v-if="visibleProjectCount < portfolio.projects.length"
            color="neutral"
            variant="outline"
            trailing-icon="tabler:chevron-down"
            @click="showMoreProjects"
          >
            Show more
          </UButton>
        </div>
      </section>

      <USeparator class="my-6" />

      <section id="experience" class="scroll-mt-24">
        <h2 class="mb-4 flex items-center gap-2 text-2xl font-bold sm:text-3xl">
          <Icon name="solar:suitcase-linear" size="2rem" aria-hidden="true" />
          Experience
        </h2>
        <div class="flex flex-col gap-3">
          <article
            v-for="work in portfolio.works"
            :key="work.company"
            class="w-full overflow-hidden rounded-md bg-elevated px-4 py-3"
          >
            <div class="flex flex-wrap items-start justify-between gap-3">
              <div>
                <h3 class="text-lg font-semibold sm:text-xl">
                  <strong>{{ work.position }}</strong>
                  <span class="font-normal"> at </span>
                  <strong>{{ work.company }}</strong>
                </h3>
                <p class="text-toned">
                  {{ work.city }}
                </p>
                <p class="text-muted">
                  {{ work.period }}
                </p>
              </div>
              <div class="flex items-center gap-3">
                <ULink
                  v-if="work.website"
                  :to="work.website"
                  :aria-label="`Visit ${work.company} website`"
                  title="Visit company website"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-toned hover:text-default"
                >
                  <Icon name="bi:globe" size="1.3rem" aria-hidden="true" />
                </ULink>
                <ULink
                  v-if="work.linkedin"
                  :to="work.linkedin"
                  :aria-label="`${work.company} on LinkedIn`"
                  title="LinkedIn"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-toned hover:text-default"
                >
                  <Icon name="bi:linkedin" size="1.3rem" aria-hidden="true" />
                </ULink>
              </div>
            </div>
            <ul v-if="work.bullets?.length" class="mt-3 list-disc space-y-1 ps-5 text-toned">
              <li v-for="task in work.bullets" :key="task">
                {{ task }}
              </li>
            </ul>
          </article>
        </div>
      </section>

      <USeparator class="my-6" />

      <section id="education">
        <h2 class="mb-4 flex items-center gap-2 text-2xl font-bold sm:text-3xl">
          <Icon name="solar:square-academic-cap-2-linear" size="2rem" aria-hidden="true" />
          Education
        </h2>
        <div class="flex flex-col gap-3">
          <article
            v-for="education in portfolio.education"
            :key="education.institution"
            class="w-full overflow-hidden rounded-md bg-elevated px-4 py-3"
          >
            <h3 class="text-lg font-semibold sm:text-xl">
              <strong>{{ education.diploma }}</strong>
              <span class="font-normal"> at </span>
              <strong>{{ education.institution }}</strong>
            </h3>
            <div class="mt-1 flex flex-wrap gap-x-4 gap-y-1 text-sm">
              <span class="text-toned">{{ education.city }}</span>
              <span class="text-muted">{{ education.period }}</span>
            </div>
          </article>
        </div>
      </section>

      <USeparator class="my-6" />

      <section id="skills">
        <h2 class="mb-4 flex items-center gap-2 text-2xl font-bold sm:text-3xl">
          <Icon name="solar:bolt-linear" size="2rem" aria-hidden="true" />
          Skills
        </h2>
        <div class="grid grid-cols-1 gap-x-6 gap-y-8 sm:grid-cols-2 xl:grid-cols-3">
          <section
            v-for="skill in portfolio.skills"
            :key="skill.title"
            class="rounded-md bg-elevated p-4"
          >
            <h3 class="mb-3 text-lg font-semibold">
              {{ skill.title }}
            </h3>
            <ul class="flex flex-wrap gap-x-3 gap-y-2">
              <li
                v-for="stack in skill.stack"
                :key="stack.name"
                class="flex items-center gap-1.5 rounded-md border border-accented bg-accented/50 px-2 py-1 text-sm text-toned"
              >
                <Icon :name="stack.icon" size="1rem" aria-hidden="true" />
                <span>{{ stack.name }}</span>
              </li>
            </ul>
          </section>
        </div>
      </section>

      <USeparator class="my-6" />

      <GHContributions />

      <UModal
        v-if="selectedProject"
        v-model:open="isProjectModalOpen"
        :title="selectedProject?.name"
        :description="selectedProject?.period"
        :ui="{
          content: 'w-[calc(100vw-2rem)] max-w-4xl',
          footer: 'p-0!',
        }"
        close-icon="tabler:x"
      >
        <template #body>
          <div class="space-y-6">
            <p class="text-toned">
              {{ selectedProject.description }}
            </p>
            <ImageCarousel
              v-if="selectedProject.images && selectedProject.images.length"
              :images="selectedProject.images"
            />
            <ul
              v-if="selectedProject.bullets?.length"
              class="list-disc space-y-2 ps-5 text-toned"
            >
              <li v-for="bullet in selectedProject.bullets" :key="bullet">
                {{ bullet }}
              </li>
            </ul>
            <section v-if="projectTechnologies.length">
              <h3 class="mb-3 text-lg font-semibold">
                Technologies
              </h3>
              <ul class="flex flex-wrap gap-x-4 gap-y-2">
                <li
                  v-for="technology in projectTechnologies"
                  :key="technology.name"
                  class="flex items-center gap-1.5 rounded-md border border-accented bg-accented/50 px-2 py-1 text-sm text-toned"
                >
                  <Icon
                    v-if="technology.icon"
                    :name="technology.icon"
                    size="1rem"
                    aria-hidden="true"
                  />
                  <span>{{ technology.name }}</span>
                </li>
              </ul>
            </section>
          </div>
        </template>
        <template #footer>
          <div v-if="selectedProject.url || selectedProject.github" class="mt-auto flex w-full">
            <UButton
              v-if="selectedProject.github"
              :to="selectedProject.github"
              target="_blank"
              rel="noopener noreferrer"
              color="neutral"
              variant="soft"
              class="light:bg-slate-700 light:text-inverted light:hover:bg-slate-700/90
                  dark:bg-accented dark:hover:bg-accented/75 flex items-center justify-center
                  rounded-none px-4 py-3"
              :class="selectedProject.url ? 'w-1/2' : 'w-full'"
            >
              <Icon name="bi:github" size="1rem" aria-hidden="true" />
              <strong class="ms-1">View source</strong>
            </UButton>
            <UButton
              v-if="selectedProject.url"
              :to="selectedProject.url"
              target="_blank"
              rel="noopener noreferrer"
              color="primary"
              variant="solid"
              class="flex items-center justify-center rounded-none px-4 py-3"
              :class="selectedProject.github ? 'w-1/2' : 'w-full'"
            >
              <Icon name="solar:square-bottom-up-linear" size="1rem" aria-hidden="true" />
              <strong class="ms-1">Visit site</strong>
            </UButton>
          </div>
        </template>
      </UModal>
    </UContainer>
  </main>
</template>
