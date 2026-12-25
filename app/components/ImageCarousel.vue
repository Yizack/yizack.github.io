<script setup lang="ts">
const props = defineProps<{
  images: { src: string, alt?: string }[];
}>();

const currentIndex = ref(0);

const next = () => {
  currentIndex.value = (currentIndex.value + 1) % props.images.length;
};

const prev = () => {
  currentIndex.value = (currentIndex.value - 1 + props.images.length) % props.images.length;
};

const goTo = (index: number) => {
  currentIndex.value = index;
};
</script>

<template>
  <div class="group/carousel">
    <div class="relative mx-auto aspect-video w-full overflow-hidden">
      <div
        class="flex h-full transition-transform duration-300"
        :style="{ transform: `translateX(-${currentIndex * 100}%)` }"
      >
        <div v-for="(image, index) in images" :key="index" class="relative h-full w-full shrink-0">
          <img
            :src="image.src"
            :alt="image.alt ?? ''"
            class="h-full w-full object-cover"
            loading="lazy"
            decoding="async"
          >
          <div
            v-if="image.alt"
            aria-hidden="true"
            class="pointer-events-none absolute inset-x-0 bottom-0 bg-accented/75 px-3 py-1 text-center text-sm text-toned opacity-100 transition-opacity md:opacity-0 md:group-hover/carousel:opacity-100 md:group-focus-within/carousel:opacity-100"
          >
            {{ image.alt }}
          </div>
        </div>
      </div>
      <div
        v-if="images.length > 1"
        class="pointer-events-none absolute inset-y-0 flex w-full items-center justify-between px-3"
      >
        <UButton
          color="neutral"
          variant="subtle"
          class="pointer-events-auto relative z-20 size-9 rounded-md opacity-100 transition-opacity md:invisible md:opacity-0 md:group-hover/carousel:visible md:group-hover/carousel:opacity-100 md:group-focus-within/carousel:visible md:group-focus-within/carousel:opacity-100"
          aria-label="Previous screenshot"
          @click.stop="prev"
        >
          <Icon name="tabler:chevron-left" size="1.2rem" aria-hidden="true" />
        </UButton>
        <UButton
          color="neutral"
          variant="subtle"
          class="pointer-events-auto relative z-20 size-9 rounded-md opacity-100 transition-opacity md:invisible md:opacity-0 md:group-hover/carousel:visible md:group-hover/carousel:opacity-100 md:group-focus-within/carousel:visible md:group-focus-within/carousel:opacity-100"
          aria-label="Next screenshot"
          @click.stop="next"
        >
          <Icon name="tabler:chevron-right" size="1.2rem" aria-hidden="true" />
        </UButton>
      </div>
    </div>
    <div v-if="images.length > 1" class="flex justify-center gap-1.5 bg-accented py-2">
      <button
        v-for="(image, index) in images"
        :key="index"
        type="button"
        :aria-label="`Show screenshot ${index + 1}`"
        :aria-pressed="currentIndex === index"
        class="pointer-events-auto relative z-20 size-2 rounded-full focus-visible:outline focus-visible:outline-2 focus-visible:outline-primary"
        :class="currentIndex === index ? 'bg-inverted' : 'bg-inverted/25'"
        @click.stop="goTo(index)"
      />
    </div>
  </div>
</template>
