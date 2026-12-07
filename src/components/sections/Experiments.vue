<script setup>
import experiment from '../mds/experiment.mdx'
import experiment2 from '../mds/experiment2.mdx'
import experiment3 from '../mds/experiment3.mdx'
import SectionHead from '../SectionHead.vue'
const base = import.meta.env.BASE_URL
</script>

<template>
  <section id="experiments" class="sec">
    <SectionHead
      index="04"
      kicker="Experiments"
      title="What the numbers say"
      lede="Across four benchmark settings and eleven datasets, Skip Tuning is more accurate than prompt tuning and adapter-based methods — at a fraction of the time and memory."
    />

    <div class="exp exp--lead">
      <div class="subhead">
        <h3>Main results</h3>
        <p class="subhead__meta">4 benchmark settings</p>
      </div>

      <figure class="fig lead">
        <div class="lead__fig">
          <div class="fig__frame">
            <img :src="base + 'exp1.png'"
              alt="Time, memory and accuracy of Skip Tuning and prior methods across four benchmark settings"
              width="659" height="695" loading="lazy" decoding="async" />
          </div>
        </div>

        <figcaption class="lead__cap">
          <p class="lead__label">Fig. 03</p>
          <div class="prose lead__text">
            <experiment />
          </div>
        </figcaption>
      </figure>
    </div>

    <div class="exp">
      <div class="subhead">
        <h3>Base-to-new</h3>
        <p class="subhead__meta">11 datasets</p>
      </div>

      <figure class="fig">
        <div class="fig__frame">
          <img :src="base + 'exp2.png'"
            alt="Base, new and harmonic-mean accuracy for Skip Tuning and prior methods on eleven datasets"
            width="1257" height="814" loading="lazy" decoding="async" />
        </div>
        <figcaption class="fig__cap">
          <span class="fig__label">Fig. 04</span>
          <div class="fig__text"><experiment2 /></div>
        </figcaption>
      </figure>
    </div>

    <div class="exp">
      <div class="subhead">
        <h3>Few-shot</h3>
        <p class="subhead__meta">1–16 shots</p>
      </div>

      <figure class="fig">
        <div class="fig__frame">
          <img :src="base + 'exp3.png'"
            alt="Few-shot accuracy and cost of Skip Tuning and prior methods from one to sixteen shots"
            width="1247" height="656" loading="lazy" decoding="async" />
        </div>
        <figcaption class="fig__cap">
          <span class="fig__label">Fig. 05</span>
          <div class="fig__text"><experiment3 /></div>
        </figcaption>
      </figure>
    </div>
  </section>
</template>

<style scoped>
.exp.exp--lead {
  margin-top: 0;
}

.lead {
  display: grid;
  grid-template-columns: minmax(0, 0.95fr) minmax(0, 1.05fr);
  gap: clamp(1.6rem, 4vw, 3rem);
  align-items: center;
  margin-top: 1rem;
}

.lead__fig {
  margin: 0;
}

.lead__cap {
  margin: 0;
  padding-top: 0.9rem;
  border-top: 1px solid var(--line-strong);
}

.lead__label {
  margin: 0 0 0.55rem;
  color: var(--accent);
  font-size: 0.6875rem;
  font-weight: 500;
  letter-spacing: 0.12em;
  line-height: 1.6;
  text-transform: uppercase;
}

/* The main-results paragraph is the figure's caption: keep it at reading
   size rather than shrinking it into the micro caption style. */
.lead__text :deep(p) {
  margin-bottom: 0;
}

@media (max-width: 900px) {
  .lead {
    grid-template-columns: minmax(0, 1fr);
    gap: 1.4rem;
  }

  .lead__fig {
    max-width: 480px;
  }

  .lead__cap {
    max-width: 620px;
  }
}
</style>
