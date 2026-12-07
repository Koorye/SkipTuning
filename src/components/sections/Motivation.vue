<script setup>
import motivation from '../mds/motivation.mdx'
import motivationInsight from '../mds/motivation_insight.mdx'
import SectionHead from '../SectionHead.vue'
const base = import.meta.env.BASE_URL
</script>

<template>
  <section id="motivation" class="sec">
    <SectionHead
      index="02"
      kicker="Motivation"
      title="Freezing is not the efficiency win"
      lede="Prompt tuning cuts the parameter count, but barely dents the memory and time cost."
    />

    <div class="split">
      <figure class="fig split__fig">
        <div class="fig__frame">
          <img :src="base + 'motivation.png'"
            alt="Prompt tuning versus full finetuning cost, and the layerwise and classwise gradient distributions"
            width="661" height="539" loading="lazy" decoding="async" />
        </div>
        <figcaption class="fig__cap">
          <span class="fig__label">Fig. 01</span>
          <span class="fig__text">
            Prompt tuning learns 1/51200 of the parameters (a) but cuts memory by only 6.3% and time
            by 15.8%; the gradient signal stays concentrated in the deepest encoder layers (b) and in
            a few class tokens (c).
          </span>
        </figcaption>
      </figure>

      <div class="prose split__text">
        <motivation />
      </div>
    </div>

    <div class="insight">
      <motivationInsight />
    </div>
  </section>
</template>

<style scoped>
.split {
  display: grid;
  grid-template-columns: minmax(0, 0.9fr) minmax(0, 1.1fr);
  gap: clamp(1.6rem, 4vw, 3rem);
  align-items: stretch;
}

.split__fig {
  align-self: start;
  margin: 0;
}

/* Stand the copy against the height of the figure, so the two columns read
   as one block rather than a caption beside a picture. */
.split__text {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.split__text :deep(p) {
  margin-bottom: 0;
}

.insight {
  margin-top: clamp(2rem, 4vw, 3rem);
  padding: 1.1rem 1.4rem;
  border-top: 1px solid var(--line);
  border-bottom: 1px solid var(--line);
  border-left: 3px solid var(--accent);
  background: var(--accent-tint);
}

.insight :deep(p) {
  margin: 0;
  color: var(--ink-soft);
  font-size: var(--fs-lead);
  line-height: 1.6;
}

.insight :deep(strong) {
  color: var(--ink);
}

@media (max-width: 1000px) {
  .split {
    grid-template-columns: minmax(0, 1fr);
    gap: 1.6rem;
  }

  .split__text {
    justify-content: flex-start;
  }

  .split__fig {
    max-width: 520px;
  }
}
</style>
