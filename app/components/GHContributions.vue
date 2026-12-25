<script setup lang="ts">
import type { TabsItem } from "@nuxt/ui";

const { data, error } = useFetch<Contributions>("https://prs.yizack.com/api/contributions", {
  key: "contributions",
  lazy: true,
  server: !!import.meta.dev
});

const route = useRoute();
const router = useRouter();
const visiblePrCount = ref(6);
const visibleIssueCount = ref(6);

const pullRequests = computed(() =>
  data.value?.prs.slice(0, visiblePrCount.value) ?? []
);

const issues = computed(() =>
  data.value?.issues.slice(0, visibleIssueCount.value) ?? []
);

const tabs = computed<TabsItem[]>(() => {
  const items: TabsItem[] = [];

  if (data.value?.prs.length) {
    items.push({ label: "Pull requests", slot: "prs", value: "prs" });
  }

  if (data.value?.issues.length) {
    items.push({ label: "Issues", slot: "issues", value: "issues" });
  }

  return items;
});

const activeTab = computed<string | number>({
  get: () => {
    if (route.query.contributions === "issues" && data.value?.issues.length) {
      return "issues";
    }

    return data.value?.prs.length ? "prs" : "issues";
  },
  set: (value) => {
    if (value !== "prs" && value !== "issues") return;

    router.replace({
      query: {
        ...route.query,
        contributions: value
      }
    });
  }
});

const hasContributions = computed(() =>
  Boolean(data.value?.prs.length || data.value?.issues.length)
);

const showMorePullRequests = () => {
  visiblePrCount.value += 6;
};

const showMoreIssues = () => {
  visibleIssueCount.value += 6;
};
</script>

<template>
  <section v-if="hasContributions" id="contributions" class="scroll-mt-24">
    <h2 class="mb-4 flex items-center gap-2 text-2xl font-bold sm:text-3xl">
      <Icon name="bi:github" size="2rem" aria-hidden="true" />
      Open source
    </h2>
    <UTabs v-model="activeTab" :items="tabs" color="neutral" variant="link">
      <template #prs>
        <div class="flex flex-col gap-2">
          <div
            v-for="pr in pullRequests"
            :key="pr.url"
            class="group relative flex items-center gap-2 rounded-md bg-elevated p-3 sm:gap-4 sm:p-4"
          >
            <NuxtLink
              :to="pr.url"
              :aria-label="`View pull request #${pr.number}: ${pr.title}`"
              target="_blank"
              rel="noopener noreferrer"
              class="absolute inset-0 z-0 rounded-md focus-visible:outline focus-visible:outline-2 focus-visible:outline-primary"
            >
              <span class="sr-only">View pull request</span>
            </NuxtLink>
            <NuxtLink
              :to="`https://github.com/${pr.repo}`"
              :aria-label="`Open ${pr.repo} on GitHub`"
              target="_blank"
              rel="noopener noreferrer"
              :class="[
                'pointer-events-auto relative z-20 size-10 shrink-0 overflow-hidden border border-muted shadow-xs sm:size-12',
                pr.type === 'Organization' ? 'rounded-lg' : 'rounded-full',
              ]"
            >
              <img
                :src="`https://github.com/${pr.repo.split('/')[0]}.png`"
                :alt="`${pr.repo.split('/')[0]} avatar`"
                class="size-full"
                loading="lazy"
                decoding="async"
              >
            </NuxtLink>
            <div class="pointer-events-none relative z-10 flex min-w-0 flex-1 justify-between gap-2 lg:gap-4">
              <div class="flex min-w-0 flex-1 flex-col gap-0.5 sm:gap-1">
                <div class="flex min-w-0 items-center gap-1">
                  <Icon
                    :name="mapPrIcons(pr.state)"
                    class="shrink-0"
                    :class="{
                      'text-green-500 dark:text-green-400': pr.state === 'open',
                      'text-slate-500 dark:text-slate-400': pr.state === 'draft',
                      'text-purple-500 dark:text-purple-400': pr.state === 'merged',
                      'text-red-500 dark:text-red-400': pr.state === 'closed',
                    }"
                    size="1.2em"
                    aria-hidden="true"
                  />
                  <ContributionTitle
                    :text="pr.title"
                    class="min-w-0 flex-1 truncate text-sm underline-offset-2 group-hover:underline group-focus-within:underline sm:text-base"
                  />
                </div>
                <div class="flex min-w-0 items-center gap-2 text-sm">
                  <NuxtLink
                    :to="`https://github.com/${pr.repo}`"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="pointer-events-auto relative z-20 inline-flex min-w-0 items-center gap-1"
                  >
                    <span class="shrink-0 text-muted">{{ pr.repo.split('/')[0] }}</span>
                    <span class="shrink-0 text-muted" aria-hidden="true">/</span>
                    <span class="truncate text-default">{{ pr.repo.split('/')[1] }}</span>
                  </NuxtLink>
                  <NuxtLink
                    :to="`https://github.com/${pr.repo}`"
                    :aria-label="`${formatStars(pr.stars)} repository stars`"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="pointer-events-auto relative z-20 hidden shrink-0 items-center gap-1 text-muted hover:text-default sm:inline-flex"
                  >
                    <Icon name="octicon:star" class="text-yellow-400" aria-hidden="true" />
                    <span>{{ formatStars(pr.stars) }}</span>
                  </NuxtLink>
                  <NuxtLink
                    :to="pr.url"
                    :aria-label="`${formatStars(pr.comments)} pull request comments`"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="pointer-events-auto relative z-20 hidden shrink-0 items-center gap-1 text-muted hover:text-default sm:inline-flex"
                  >
                    <Icon name="octicon:comment-16" aria-hidden="true" />
                    <span>{{ formatStars(pr.comments) }}</span>
                  </NuxtLink>
                </div>
              </div>
              <div class="pointer-events-none relative z-10 flex shrink-0 flex-col justify-between gap-1 text-right text-xs sm:text-sm">
                <span class="underline-offset-2 group-hover:underline group-focus-within:underline">
                  #{{ pr.number }}
                </span>
                <time :datetime="pr.created_at" class="whitespace-nowrap text-muted">
                  {{ useTimeAgo(new Date(pr.created_at)) }}
                </time>
              </div>
            </div>
          </div>
          <UButton
            v-if="data && visiblePrCount < data.prs.length"
            color="neutral"
            variant="outline"
            trailing-icon="tabler:chevron-down"
            class="self-center"
            @click="showMorePullRequests"
          >
            Show more
          </UButton>
        </div>
      </template>
      <template #issues>
        <div class="flex flex-col gap-2">
          <div
            v-for="issue in issues"
            :key="issue.url"
            class="group relative flex items-center gap-2 rounded-md bg-elevated p-3 sm:gap-4 sm:p-4"
          >
            <NuxtLink
              :to="issue.url"
              :aria-label="`View issue #${issue.number}: ${issue.title}`"
              target="_blank"
              rel="noopener noreferrer"
              class="absolute inset-0 z-0 rounded-md focus-visible:outline focus-visible:outline-2 focus-visible:outline-primary"
            >
              <span class="sr-only">View issue</span>
            </NuxtLink>
            <NuxtLink
              :to="`https://github.com/${issue.repo}`"
              :aria-label="`Open ${issue.repo} on GitHub`"
              target="_blank"
              rel="noopener noreferrer"
              :class="[
                'pointer-events-auto relative z-20 size-10 shrink-0 overflow-hidden border border-muted shadow-xs sm:size-12',
                issue.type === 'Organization' ? 'rounded-lg' : 'rounded-full',
              ]"
            >
              <img
                :src="`https://github.com/${issue.repo.split('/')[0]}.png`"
                :alt="`${issue.repo.split('/')[0]} avatar`"
                class="size-full"
                loading="lazy"
                decoding="async"
              >
            </NuxtLink>
            <div class="pointer-events-none relative z-10 flex min-w-0 flex-1 justify-between gap-2 lg:gap-4">
              <div class="flex min-w-0 flex-1 flex-col gap-0.5 sm:gap-1">
                <div class="flex min-w-0 items-center gap-1">
                  <Icon
                    :name="mapIssueIcons(issue.state)"
                    class="shrink-0"
                    :class="{
                      'text-green-500 dark:text-green-400': issue.state === 'open',
                      'text-slate-500 dark:text-slate-400': issue.state === 'not-planned',
                      'text-purple-500 dark:text-purple-400': issue.state === 'completed',
                    }"
                    size="1.2em"
                    aria-hidden="true"
                  />
                  <ContributionTitle
                    :text="issue.title"
                    class="min-w-0 flex-1 truncate text-sm underline-offset-2 group-hover:underline group-focus-within:underline sm:text-base"
                  />
                </div>
                <div class="flex min-w-0 items-center gap-2 text-sm">
                  <NuxtLink
                    :to="`https://github.com/${issue.repo}`"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="pointer-events-auto relative z-20 inline-flex min-w-0 items-center gap-1"
                  >
                    <span class="shrink-0 text-muted">{{ issue.repo.split('/')[0] }}</span>
                    <span class="shrink-0 text-muted" aria-hidden="true">/</span>
                    <span class="truncate text-default">{{ issue.repo.split('/')[1] }}</span>
                  </NuxtLink>
                  <NuxtLink
                    :to="`https://github.com/${issue.repo}`"
                    :aria-label="`${formatStars(issue.stars)} repository stars`"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="pointer-events-auto relative z-20 hidden shrink-0 items-center gap-1 text-muted hover:text-default sm:inline-flex"
                  >
                    <Icon name="octicon:star" class="text-yellow-400" aria-hidden="true" />
                    <span>{{ formatStars(issue.stars) }}</span>
                  </NuxtLink>
                  <NuxtLink
                    :to="issue.url"
                    :aria-label="`${formatStars(issue.comments)} issue comments`"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="pointer-events-auto relative z-20 hidden shrink-0 items-center gap-1 text-muted hover:text-default sm:inline-flex"
                  >
                    <Icon name="octicon:comment-16" aria-hidden="true" />
                    <span>{{ formatStars(issue.comments) }}</span>
                  </NuxtLink>
                </div>
              </div>
              <div class="pointer-events-none relative z-10 flex shrink-0 flex-col justify-between gap-1 text-right text-xs sm:text-sm">
                <span class="underline-offset-2 group-hover:underline group-focus-within:underline">
                  #{{ issue.number }}
                </span>
                <time :datetime="issue.created_at" class="whitespace-nowrap text-muted">
                  {{ useTimeAgo(new Date(issue.created_at)) }}
                </time>
              </div>
            </div>
          </div>
          <UButton
            v-if="data && visibleIssueCount < data.issues.length"
            color="neutral"
            variant="outline"
            trailing-icon="tabler:chevron-down"
            class="self-center"
            @click="showMoreIssues"
          >
            Show more
          </UButton>
        </div>
      </template>
    </UTabs>
  </section>
  <section v-else-if="error" id="contributions" role="alert" class="scroll-mt-24">
    <h2 class="mb-4 flex items-center gap-2 text-2xl font-bold sm:text-3xl">
      <Icon name="bi:github" size="2rem" aria-hidden="true" />
      Open source
    </h2>
    <p class="text-toned">
      Contributions are temporarily unavailable.
    </p>
  </section>
  <section v-else-if="!data" id="contributions" aria-busy="true" class="scroll-mt-24">
    <h2 class="mb-4 flex items-center gap-2 text-2xl font-bold sm:text-3xl">
      <Icon name="bi:github" size="2rem" aria-hidden="true" />
      Open source
    </h2>
    <div class="flex flex-col gap-2">
      <div
        v-for="row in 3"
        :key="row"
        class="flex items-center gap-2 rounded-md bg-elevated p-3 sm:gap-4 sm:p-4"
      >
        <div class="size-10 shrink-0 rounded-full bg-accented sm:size-12" />
        <div class="flex min-w-0 flex-1 justify-between gap-2 sm:gap-4">
          <div class="flex min-w-0 flex-1 flex-col gap-1">
            <div class="h-4 w-2/3 rounded-sm bg-accented" />
            <div class="h-3 w-1/2 rounded-sm bg-accented" />
            <div class="hidden h-3 w-1/4 rounded-sm bg-accented sm:block" />
          </div>
          <div class="flex shrink-0 flex-col items-end justify-between gap-2">
            <div class="h-3 w-8 rounded-sm bg-accented" />
            <div class="h-3 w-16 rounded-sm bg-accented" />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
