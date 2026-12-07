<script setup>
/**
 * The notes rail: the right-hand counterpart of the contents.
 *
 * It glosses the vocabulary a section has just used. It follows the section
 * rather than the scroll position, so it reads as part of the page's typography
 * — no card, no fill, no rule beyond the hairline under its heading.
 */
import { computed } from 'vue'
import { useActiveSection } from '@/composables/useActiveSection'
import { useHeroVisible } from '@/composables/useHeroVisible'

const props = defineProps({
  sections: { type: Array, required: true },
})

const notes = {
  abstract: [
    {
      term: 'Prompt tuning (PT)',
      gloss: 'Learns a handful of context vectors with the VLM frozen; the baseline the paper re-examines.',
    },
    {
      term: 'Feature-gradient propagation flow',
      gloss: 'The path gradients take through the encoder during finetuning. Skip Tuning shortens it with LSkip and narrows it with CSkip.',
    },
    {
      term: 'Full finetuning (FT)',
      gloss: 'Updates every weight. It is the starting point for Skip Tuning, not the thing it avoids.',
    },
  ],
  motivation: [
    {
      term: 'Parameter budget',
      gloss: 'Prompt tuning learns 1/51200 of full finetuning’s weights, yet the figure shows only a 6.3% memory and 15.8% time saving.',
    },
    {
      term: 'Layer depth',
      gloss: 'Feature-gradient signal is concentrated in the deepest encoder layers — the observation behind LSkip.',
    },
    {
      term: 'Class tokens',
      gloss: 'Gradient density varies sharply across class tokens, so many contribute little — the observation behind CSkip.',
    },
  ],
  method: [
    {
      term: 'LSkip',
      gloss: 'Layer-wise Skipping: caches the first ω shallow layers and trains the remaining N − ω layers, reducing the flow’s length.',
    },
    {
      term: 'CSkip',
      gloss: 'Classwise Skipping: keeps the top rM class tokens per image and samples the rest with exponential decay, reducing the flow’s width.',
    },
    {
      term: 'Adapter-free',
      gloss: 'No context vectors and no adapter modules are added; the pre-trained VLM itself is the adapter.',
    },
  ],
  experiments: [
    {
      term: 'Base-to-new',
      gloss: 'Train on base classes and test on base and new classes; H ACC is the harmonic mean of the two.',
    },
    {
      term: 'Cross-dataset / domain',
      gloss: 'Transfer to unseen datasets or domains without target training.',
    },
    {
      term: 'Few-shot',
      gloss: '1, 2, 4, 8 and 16 labelled examples per class across the 11 datasets.',
    },
  ],
  analysis: [
    {
      term: 'LSkip ablation',
      gloss: 'With only LSkip, new-task accuracy rises from 74.26 to 77.30 while time and memory fall sharply.',
    },
    {
      term: 'CSkip ablation',
      gloss: 'With only CSkip, the cost falls further, but the accuracy gain is smaller; both together give the best H.',
    },
    {
      term: 'ω / r / λ',
      gloss: 'The three defaults: 6 skipped shallow layers, 0.5 class-token sampling ratio, and 0.3 exponential decay.',
    },
    {
      term: 'Scope',
      gloss: 'The paper reports 11 image-classification datasets with CLIP ViT-B/16; other tasks and backbones are not evaluated.',
    },
  ],
  citation: [
    {
      term: 'BibTeX',
      gloss: 'The citation entry for the CVPR 2025 paper; copying it is a single click.',
    },
    {
      term: 'Venue',
      gloss: 'IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2025.',
    },
  ],
}

const active = useActiveSection(props.sections)
const heroVisible = useHeroVisible()

const current = computed(
  () => props.sections.find((section) => section.id === active.value) ?? props.sections[0],
)
const currentNumber = computed(() => {
  const index = props.sections.findIndex((section) => section.id === current.value?.id)
  return index >= 0 ? String(index + 1).padStart(2, '0') : ''
})
const currentNotes = computed(() => notes[active.value] ?? [])
</script>

<template>
  <aside
    class="notes"
    :data-hidden="heroVisible ? 'true' : 'false'"
    :aria-hidden="heroVisible ? 'true' : 'false'"
    aria-label="Notes"
  >
    <p class="notes__label">Notes</p>
    <p class="notes__ctx">
      <span v-if="currentNumber" class="notes__num">{{ currentNumber }}</span>
      {{ current?.label }}
    </p>

    <dl :key="active" class="notes__list">
      <div v-for="note in currentNotes" :key="note.term" class="notes__item">
        <dt class="notes__term">{{ note.term }}</dt>
        <dd class="notes__gloss">{{ note.gloss }}</dd>
      </div>
    </dl>
  </aside>
</template>

<style scoped>
.notes {
  position: fixed;
  right: max(1.25rem, calc(50% - var(--article-w) / 2 - var(--toc-w) - var(--toc-gap)));
  top: calc(var(--nav-h) + 2.8rem);
  z-index: 40;
  width: var(--toc-w);
  max-height: calc(100vh - var(--nav-h) - 3.6rem);
  overflow-y: auto;
  scrollbar-width: none;
  transition: opacity var(--dur-3) var(--ease), transform var(--dur-3) var(--ease);
}

.notes::-webkit-scrollbar {
  display: none;
}

.notes[data-hidden='true'] {
  opacity: 0;
  transform: translateY(-0.4rem);
  pointer-events: none;
}

.notes__label {
  margin: 0 0 1rem;
  color: var(--ink-mute);
  font-size: 0.6875rem;
  font-weight: 500;
  letter-spacing: 0.18em;
  text-transform: uppercase;
}

.notes__ctx {
  display: flex;
  align-items: baseline;
  gap: 0.45em;
  margin: 0;
  padding-bottom: 0.6rem;
  border-bottom: 1px solid var(--line);
  color: var(--ink-soft);
  font-family: var(--ff-mono);
  font-size: 0.66rem;
  letter-spacing: 0.1em;
  line-height: 1.4;
  text-transform: uppercase;
}

.notes__num {
  color: var(--ink-mute);
}

.notes__list {
  margin: 0.85rem 0 0;
  animation: notes-in var(--dur-2) var(--ease) both;
}

@keyframes notes-in {
  from {
    opacity: 0;
    transform: translateY(2px);
  }
  to {
    opacity: 1;
    transform: none;
  }
}

.notes__item + .notes__item {
  margin-top: 0.9rem;
}

.notes__term {
  margin: 0 0 0.16rem;
  color: var(--ink);
  font-size: var(--fs-micro);
  font-weight: 620;
  letter-spacing: -0.005em;
  line-height: 1.4;
}

.notes__gloss {
  margin: 0;
  color: var(--ink-soft);
  font-size: var(--fs-micro);
  line-height: 1.55;
  text-wrap: pretty;
}

@media (max-width: 1359px) {
  .notes {
    display: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .notes__list {
    animation: none;
  }
}
</style>
