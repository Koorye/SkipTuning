<script setup>
import SectionHead from '../SectionHead.vue'
const base = import.meta.env.BASE_URL
</script>

<template>
  <section id="method" class="sec">
    <SectionHead
      index="03"
      kicker="Method"
      title="Skip the layers, skip the classes"
      lede="Two structure-level shortcuts on the full-finetuning graph — no extra context vectors, no adapter modules."
    />

    <div class="method-lead">
      <figure class="fig method-lead__fig">
        <div class="fig__frame">
          <img :src="base + 'method.png'"
            alt="Overview of Layer-wise Skipping and Classwise Skipping in Skip Tuning"
            width="1283" height="379" loading="lazy" decoding="async" />
        </div>
        <figcaption class="fig__cap">
          <span class="fig__label">Fig. 02</span>
          <span class="fig__text">
            LSkip caches the first ω shallow layers and trains only the remaining deep layers;
            CSkip keeps a small, image-conditioned subset of class tokens. Together they shorten
            and narrow the feature-gradient propagation flow.
          </span>
        </figcaption>
      </figure>

      <aside class="method-side">
        <p class="method-side__lead">Two skips, one training graph.</p>

        <div class="method-side__item">
          <h4>LSkip · shorten</h4>
          <p>
            Layer sensitivity <span class="formula">FS<sub>l</sub>(x) = ‖f<sub>l</sub> −
            f′<sub>l</sub>‖₂</span> shows that the shallow layers contribute little. Cache the
            first <span class="formula">ω = 6</span> layers and update only the remaining
            <span class="formula">N − ω</span>.
          </p>
        </div>

        <div class="method-side__item">
          <h4>CSkip · narrow</h4>
          <p>
            Class-token dependence <span class="formula">GD<sub>c</sub>(x) = ‖∇f<sub>l</sub> −
            ∇f<sub>l</sub><sup>(c)</sup>‖₂</span> is concentrated in a few tokens. Keep the top
            <span class="formula">rM = 0.5M</span>, then sample the rest with
            <span class="formula">p<sub>j</sub> = e<sup>−λ(o<sub>j</sub>−rM)</sup></span>,
            using <span class="formula">λ = 0.3</span>; the loss sees
            <span class="formula">m ≪ M</span> classes.
          </p>
        </div>

        <p class="method-side__note">
          Both operations only change the training graph. At inference the model is still the
          standard CLIP encoder.
        </p>
      </aside>
    </div>

    <div class="prose method__prose">
      <p>
        <strong>Why both.</strong> LSkip alone reaches 81.00 H at 388 s / 861 M; CSkip alone
        reaches 79.29 H at 440 s / 919 M. Together they give the best of both: 81.11 H at 239 s /
        404 M, about 24% of the FT training time and 22% of its memory.
      </p>
    </div>
  </section>
</template>

<style scoped>
.method-lead {
  display: grid;
  grid-template-columns: minmax(0, 1.5fr) minmax(0, 0.9fr);
  gap: clamp(1.4rem, 3.5vw, 2.4rem);
  align-items: start;
}

.method-lead__fig {
  margin: 0;
}

.method-side {
  color: var(--ink-soft);
  font-size: 0.82rem;
  line-height: 1.62;
}

.method-side__lead {
  margin: 0 0 0.8rem;
  color: var(--ink);
  font-size: 0.88rem;
  font-weight: 600;
}

.method-side__item + .method-side__item {
  margin-top: 0.95rem;
}

.method-side__item h4 {
  margin: 0 0 0.22rem;
  color: var(--accent);
  font-family: var(--ff-mono);
  font-size: 0.62rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.method-side__item p {
  margin: 0;
}

.formula {
  color: var(--ink);
  font-family: var(--ff-mono);
  font-size: 0.92em;
  white-space: nowrap;
}

.method-side__note {
  margin: 1rem 0 0;
  padding-top: 0.7rem;
  border-top: 1px solid var(--line);
  color: var(--ink-mute);
  font-size: 0.72rem;
  line-height: 1.55;
}

.method__prose {
  margin-top: 1.7rem;
}

@media (max-width: 900px) {
  .method-lead {
    grid-template-columns: minmax(0, 1fr);
    gap: 1.5rem;
  }

  .method-lead__fig {
    max-width: 100%;
  }
}
</style>
