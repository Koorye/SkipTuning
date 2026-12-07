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

    <figure class="fig method-figure">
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

    <div class="method-grid">
      <div class="method-item">
        <span class="method-item__n">01</span>
        <h4>LSkip · shorten</h4>
        <p>
          Layer sensitivity <span class="formula">FS<sub>l</sub>(x) = ‖f<sub>l</sub> −
          f′<sub>l</sub>‖₂</span> shows that shallow layers contribute little. Cache the first
          <span class="formula">ω = 6</span> layers and update only the remaining
          <span class="formula">N − ω</span>.
        </p>
      </div>

      <div class="method-item">
        <span class="method-item__n">02</span>
        <h4>CSkip · narrow</h4>
        <p>
          Class-token dependence <span class="formula">GD<sub>c</sub>(x) = ‖∇f<sub>l</sub> −
          ∇f<sub>l</sub><sup>(c)</sup>‖₂</span> is concentrated in a few tokens. Keep the top
          <span class="formula">rM = 0.5M</span>, then sample the rest with
          <span class="formula">p<sub>j</sub> = e<sup>−λ(o<sub>j</sub>−rM)</sup></span>,
          using <span class="formula">λ = 0.3</span>.
        </p>
      </div>

      <div class="method-item">
        <span class="method-item__n">03</span>
        <h4>Full FT · keep</h4>
        <p>
          Gradients flow only through the remaining layers and sampled classes. Cost drops from
          <span class="formula">N(C<sub>V</sub> + C<sub>T</sub>M)</span> to
          <span class="formula">(N − ω)(C<sub>V</sub> + C<sub>T</sub>m)</span>. No new
          parameters are added; inference is still standard CLIP.
        </p>
      </div>
    </div>

    <div class="prose method__prose">
      <p>
        <strong>Why both.</strong> LSkip alone reaches 81.00 H at 388 s / 861 M; CSkip alone
        reaches 79.29 H at 440 s / 919 M. Together they give the best of both: 81.11 H at 239 s /
        404 M, about 24% of the FT training time and 22% of its memory.
      </p>
      <p>
        <strong>No extra modules.</strong> The method does not learn context vectors and does not
        insert adapters. It keeps the full-finetuning objective; it only removes shallow layers and
        most class tokens from each training step, which is why the deployment model is unchanged.
      </p>
    </div>
  </section>
</template>

<style scoped>
.method-figure {
  margin: 1.2rem 0 0;
}

.method-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: clamp(1.2rem, 2.4vw, 2rem);
  margin-top: 2rem;
}

.method-item {
  padding-top: 0.7rem;
  border-top: 1px solid var(--line-strong);
}

.method-item__n {
  display: block;
  margin-bottom: 0.25rem;
  color: var(--accent);
  font-family: var(--ff-mono);
  font-size: 0.66rem;
  letter-spacing: 0.08em;
}

.method-item h4 {
  margin: 0 0 0.3rem;
  color: var(--ink);
  font-size: 0.92rem;
  font-weight: 600;
}

.method-item p {
  margin: 0;
  color: var(--ink-soft);
  font-size: 0.84rem;
  line-height: 1.62;
}

.formula {
  color: var(--ink);
  font-family: var(--ff-mono);
  font-size: 0.9em;
  white-space: nowrap;
}

.method__prose {
  margin-top: 1.7rem;
}

.method__prose p {
  margin-bottom: 0.9em;
}

@media (max-width: 760px) {
  .method-grid {
    grid-template-columns: minmax(0, 1fr);
    gap: 1rem;
  }
}
</style>
