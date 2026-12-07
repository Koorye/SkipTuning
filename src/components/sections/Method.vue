<script setup>
import method from '../mds/method.mdx'
import SectionHead from '../SectionHead.vue'
const base = import.meta.env.BASE_URL
</script>

<template>
  <section id="method" class="sec">
    <SectionHead
      index="03"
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
        <span class="fig__label">Fig. 02</span>
        <span class="fig__text">
          Skip Tuning keeps the full-finetuning pipeline: LSkip caches the first ω shallow layers
          and trains only the remaining deep layers, while CSkip keeps a small, image-conditioned
          subset of class tokens. Together they shorten and narrow the feature-gradient flow.
        </span>
      </figcaption>
    </figure>

    <div class="prose method__prose">
      <method />
    </div>

    <ol class="method-steps">
      <li>
        <span class="method-steps__n">01</span>
        <b>Shorten</b>
        LSkip caches the outputs of the first <span class="formula">ω = 6</span> shallow layers and
        trains only the remaining <span class="formula">N − ω</span> layers. The flow is shorter,
        and inference still uses the full CLIP model.
      </li>
      <li>
        <span class="method-steps__n">02</span>
        <b>Narrow</b>
        CSkip sorts the class tokens for each image, keeps the top
        <span class="formula">rM = 0.5M</span>, and samples the rest with
        <span class="formula">e<sup>−λ(o − rM)</sup></span>. The ITM loss sees
        <span class="formula">m ≪ M</span> classes instead of all of them.
      </li>
      <li>
        <span class="method-steps__n">03</span>
        <b>Train</b>
        Backpropagation goes only through the remaining deep layers and the sampled classes. No
        context vectors or adapters are added; the tuned CLIP model is still the deployment model.
      </li>
    </ol>

    <p class="method__note">
      Defaults across all datasets: <span class="formula">ω = 6</span>,
      <span class="formula">r = 0.5</span>, <span class="formula">λ = 0.3</span>. Larger values
      reduce cost further but hurt accuracy; the paper chooses these for the best
      accuracy–efficiency balance.
    </p>
  </section>
</template>

<style scoped>

.method__prose {
  margin-top: 1.6rem;
}

.method-steps {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: clamp(1.2rem, 2.4vw, 2rem);
  margin: 2.2rem 0 0;
  padding: 0;
  list-style: none;
}

.method-steps li {
  padding-top: 0.7rem;
  border-top: 1px solid var(--line-strong);
  color: var(--ink-soft);
  font-size: 0.9rem;
  line-height: 1.6;
}

.method-steps__n {
  display: block;
  margin-bottom: 0.35rem;
  color: var(--accent);
  font-family: var(--ff-mono);
  font-size: 0.68rem;
  letter-spacing: 0.08em;
}

.method-steps b {
  display: block;
  margin-bottom: 0.2rem;
  color: var(--ink);
  font-size: 0.95rem;
  font-weight: 600;
}

.formula {
  color: var(--ink);
  font-family: var(--ff-mono);
  font-size: 0.85em;
  white-space: nowrap;
}

.method__note {
  margin: 1.35rem 0 0;
  padding-top: 0.9rem;
  border-top: 1px solid var(--line);
  color: var(--ink-mute);
  font-size: 0.82rem;
  line-height: 1.6;
}

@media (max-width: 760px) {
  .method-steps {
    grid-template-columns: minmax(0, 1fr);
    gap: 1rem;
  }
}
</style>
