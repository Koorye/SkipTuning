<script setup>
import SectionHead from '../SectionHead.vue'
</script>

<template>
  <section id="analysis" class="sec">
    <SectionHead
      index="05"
      kicker="Analysis"
      title="Where the efficiency comes from"
      lede="Component ablation, adapter comparison, hyperparameters, and the scope of the evaluation."
    />

    <div class="subhead">
      <h3>LSkip and CSkip</h3>
      <p class="subhead__meta">FT baseline · 11 datasets</p>
    </div>

    <p class="table-label">Table 01 · Accuracy and cost with each skipping strategy</p>
    <div class="table-wrap">
      <table class="result-table">
        <thead>
          <tr>
            <th scope="col">Setting</th>
            <th scope="col">Base</th>
            <th scope="col">New</th>
            <th scope="col">H</th>
            <th scope="col">Time (s)</th>
            <th scope="col">Mem. (M)</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Full fine-tuning</td>
            <td>84.99</td>
            <td>74.26</td>
            <td>79.27</td>
            <td>1002</td>
            <td>1846</td>
          </tr>
          <tr>
            <td>+ LSkip</td>
            <td>85.08</td>
            <td>77.30</td>
            <td>81.00</td>
            <td>388</td>
            <td>861</td>
          </tr>
          <tr>
            <td>+ CSkip</td>
            <td>84.77</td>
            <td>74.48</td>
            <td>79.29</td>
            <td>440</td>
            <td>919</td>
          </tr>
          <tr class="is-best">
            <td>+ LSkip + CSkip (Skip Tuning)</td>
            <td>85.04</td>
            <td>77.53</td>
            <td>81.11</td>
            <td>239</td>
            <td>404</td>
          </tr>
        </tbody>
      </table>
    </div>
    <p class="table-note">
      H is the harmonic mean of base and new accuracy. LSkip delivers most of the new-task gain;
      CSkip adds the large cost reduction. Applying both gives the best H while cutting time to
      24% and memory to 22% of the FT baseline.
    </p>

    <div class="subhead analysis__subhead">
      <h3>Against adapter-based methods</h3>
      <p class="subhead__meta">ViT-B/16 · base-to-new</p>
    </div>

    <p class="table-label">Table 02 · Skip Tuning versus CLIP-adapter and LoRA</p>
    <div class="table-wrap">
      <table class="result-table">
        <thead>
          <tr>
            <th scope="col">Method</th>
            <th scope="col">Base</th>
            <th scope="col">New</th>
            <th scope="col">H</th>
            <th scope="col">Time (s)</th>
            <th scope="col">Mem. (M)</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Full fine-tuning</td>
            <td>84.99</td>
            <td>74.26</td>
            <td>79.27</td>
            <td>1002</td>
            <td>1846</td>
          </tr>
          <tr>
            <td>CLIP-adapter</td>
            <td>74.48</td>
            <td>73.81</td>
            <td>74.14</td>
            <td>888</td>
            <td>1784</td>
          </tr>
          <tr>
            <td>LoRA</td>
            <td>80.53</td>
            <td>74.73</td>
            <td>77.52</td>
            <td>910</td>
            <td>1580</td>
          </tr>
          <tr class="is-best">
            <td>Skip Tuning</td>
            <td>85.04</td>
            <td>77.53</td>
            <td>81.11</td>
            <td>239</td>
            <td>404</td>
          </tr>
          <tr>
            <td>CLIP-adapter †</td>
            <td>76.75</td>
            <td>73.56</td>
            <td>75.12</td>
            <td>137</td>
            <td>175</td>
          </tr>
          <tr>
            <td>Skip Tuning †</td>
            <td>82.66</td>
            <td>75.56</td>
            <td>78.95</td>
            <td>115</td>
            <td>67</td>
          </tr>
        </tbody>
      </table>
    </div>
    <p class="table-note">
      † efficiency-optimized variants from the paper. Against the standard LoRA comparison, Skip
      Tuning gives ×3.8 time and ×3.9 memory efficiency with a +3.59 H gain.
    </p>

    <div class="subhead analysis__subhead">
      <h3>Hyperparameters</h3>
      <p class="subhead__meta">ω · r · λ</p>
    </div>
    <div class="prose analysis__copy">
      <p>
        <strong>ω = 6.</strong> LSkip was tested with ω ∈ {2, 4, 6, 8, 10}; H peaks at 6 and then
        falls for larger ω, while smaller ω costs more memory and time.
      </p>
      <p>
        <strong>r = 0.5.</strong> CSkip keeps the top 50% of class tokens per image. Larger r
        increases cost; smaller r removes too much text signal.
      </p>
      <p>
        <strong>λ = 0.3.</strong> The exponential decay is stable for λ between 0.1 and 0.7. H
        drops as λ approaches 1.0, and larger λ also increases cost.
      </p>
    </div>

    <div class="subhead analysis__subhead">
      <h3>Generalization and scope</h3>
      <p class="subhead__meta">Cross-dataset · domain · few-shot</p>
    </div>
    <div class="prose analysis__copy">
      <p>
        <strong>Cross-dataset.</strong> On ImageNet → 10 datasets, Skip Tuning reaches 72.77 source
        ACC and 67.00 target ACC in 1139 s with 656 M memory. Against PromptSRC, that is ×44 time
        and ×21.5 memory efficiency, with +1.5 source and +1.19 target ACC.
      </p>
      <p>
        <strong>Domain generalization.</strong> On the four ImageNet variants, it reaches 61.20
        average target ACC, +0.55 over PromptSRC, while keeping the same +1.5 source gain and the
        ×44 / ×21.5 cost advantage.
      </p>
      <p>
        <strong>Few-shot.</strong> The advantage holds at 1, 2, 4, 8 and 16 shots. The paper
        evaluates 11 image-classification datasets with CLIP ViT-B/16; detection, segmentation,
        retrieval and other backbones are outside the reported experiments. Hyperparameters are
        fixed across datasets, and the method still trains through the full-FT pipeline, with
        caching for the skipped layers.
      </p>
    </div>
  </section>
</template>

<style scoped>
.subhead {
  margin-top: 2.1rem;
}

.analysis__subhead {
  margin-top: 2.6rem;
}

.table-label {
  margin: 1rem 0 0.45rem;
  color: var(--accent);
  font-family: var(--ff-mono);
  font-size: 0.62rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

.table-wrap {
  overflow-x: auto;
  margin-top: 0.3rem;
}

.result-table {
  width: 100%;
  border-collapse: collapse;
  color: var(--ink-soft);
  font-size: 0.8rem;
  line-height: 1.45;
}

.result-table th,
.result-table td {
  padding: 0.55rem 0.6rem;
  border-bottom: 1px solid var(--line);
  text-align: right;
  white-space: nowrap;
}

.result-table th:first-child,
.result-table td:first-child {
  padding-left: 0;
  text-align: left;
  white-space: normal;
}

.result-table thead th {
  color: var(--ink-mute);
  font-family: var(--ff-mono);
  font-size: 0.58rem;
  font-weight: 500;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  border-bottom-color: var(--line-strong);
}

.result-table tbody tr:last-child td {
  border-bottom: 0;
}

.result-table .is-best td {
  color: var(--ink);
}

.table-note {
  margin: 0.55rem 0 0;
  color: var(--ink-mute);
  font-size: 0.72rem;
  line-height: 1.55;
}

.analysis__copy {
  margin-top: 0.35rem;
}

.analysis__copy p {
  margin-bottom: 1em;
}

@media (max-width: 640px) {
  .result-table {
    font-size: 0.74rem;
  }

  .result-table th,
  .result-table td {
    padding: 0.48rem 0.45rem;
  }
}
</style>
