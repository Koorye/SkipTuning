<script setup>
import method from '../mds/method.mdx'
import SectionHead from '../SectionHead.vue'
const base = import.meta.env.BASE_URL
</script>

<template>
  <section id="method" class="sec">
    <SectionHead
      index="04"
      kicker="Method"
      title="Skip the layers, skip the classes"
      lede="Two structure-level shortcuts on the full-finetuning baseline — no extra context vectors, no adapter modules."
    />

    <figure class="fig">
      <div class="fig__frame">
        <img :src="base + 'method.png'" alt="Overview of Layer-wise Skipping and Classwise Skipping in Skip Tuning"
          width="1283" height="379" loading="lazy" decoding="async" />
      </div>
      <figcaption class="fig__cap">
        <span class="fig__label">Fig. 03</span>
        <span class="fig__text">
          Skip Tuning keeps the full-finetuning pipeline: LSkip caches features from the deeper
          layers, CSkip filters unimportant class tokens, and together they shorten and narrow the
          feature-gradient propagation flow.
        </span>
      </figcaption>
    </figure>

    <div class="prose method__prose">
      <method />
    </div>
  </section>
</template>

<style scoped>
.method__prose {
  margin-top: 1.8rem;
}
</style>
