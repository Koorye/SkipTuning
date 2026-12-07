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

          <div class="prose lead__extra">
            <p>
              <strong>Four settings, one direction.</strong> The four rows separate base-to-new,
              cross-dataset, domain and few-shot evaluation. In each one, Skip Tuning sits at lower
              time and memory and higher accuracy than the prompt-tuning baseline.
            </p>
            <p>
              <strong>Beyond prompt tuning.</strong> Against LoRA it is ×3.8 time and ×3.9 memory
              efficient with a +3.59 H gain; against the efficiency-optimized adapter variants the
              advantage is smaller but still present (see Analysis).
            </p>
            <div class="lead__stats">
              <div><b>1002 → 239 s</b><span>training time</span></div>
              <div><b>1846 → 404 M</b><span>memory</span></div>
              <div><b>79.27 → 81.11</b><span>H accuracy</span></div>
            </div>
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

      <div class="prose exp__copy">
        <p>
          <strong>Average result.</strong> Skip Tuning reaches 85.04 base / 77.53 new / 81.11 H,
          versus 84.26 / 76.10 / 79.97 for PromptSRC — +0.78 / +1.43 / +1.14. It does this at
          239 s and 404 M instead of 1735 s and 2041 M, i.e. ×7.2 time and ×5.1 memory efficiency.
        </p>
        <p>
          <strong>Where it helps.</strong> It has the best H on seven of the eleven datasets. The
          largest gains are on DTD (+3.44) and EuroSAT (+5.16), where base-specific channels are
          strongest; ImageNet, Flowers, Food101 and SUN397 remain close to the strongest baseline.
        </p>
      </div>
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

      <div class="prose exp__copy">
        <p>
          <strong>Across shots.</strong> The same advantage holds at 1, 2, 4, 8 and 16 shots. The
          gain is not tied to the 16-shot protocol used in the main tables, and no separate
          hyperparameter tuning is needed per shot.
        </p>
        <p>
          <strong>Cost.</strong> Every row uses the same training recipe and the same model at
          inference: no extra context vectors, no adapter modules, and no change to the CLIP
          architecture.
        </p>
      </div>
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
  align-items: start;
  margin-top: 1rem;
}

.lead__fig {
  margin: 0;
}

.lead__cap {
  margin: 0;
  padding-top: 0;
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

.lead__extra {
  margin-top: 0.8rem;
}

.lead__extra p {
  margin-bottom: 0.8em;
}

.lead__stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.7rem;
  margin-top: 0.9rem;
  padding-top: 0.7rem;
  border-top: 1px solid var(--line);
}

.lead__stats b {
  display: block;
  color: var(--ink);
  font-family: var(--ff-display);
  font-size: 0.92rem;
  font-variant-numeric: tabular-nums;
  font-weight: 500;
  letter-spacing: -0.01em;
  line-height: 1.25;
}

.lead__stats span {
  display: block;
  margin-top: 0.15rem;
  color: var(--ink-mute);
  font-family: var(--ff-mono);
  font-size: 0.56rem;
  letter-spacing: 0.03em;
  line-height: 1.4;
  text-transform: uppercase;
}

.exp__copy {
  margin-top: 1.2rem;
}

.exp__copy p {
  margin-bottom: 0.9em;
}

.exp__copy p:last-child {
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
