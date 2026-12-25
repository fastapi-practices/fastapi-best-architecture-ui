<script setup lang="ts">
import { cn } from '@vben-core/shared/utils';

import { CircleHelp } from '@lucide/vue';

import Tooltip from './tooltip.vue';

defineOptions({
  inheritAttrs: false,
});

defineProps<{ triggerClass?: string }>();
</script>

<template>
  <Tooltip
    :delay-duration="300"
    content-class="max-w-[min(20rem,var(--reka-tooltip-content-available-width)_-_0.5rem)] text-wrap wrap-anywhere"
    side="right"
  >
    <template #trigger>
      <slot name="trigger">
        <CircleHelp
          :class="
            cn(
              'text-foreground/80 hover:text-foreground inline-flex size-5 shrink-0 cursor-pointer',
              triggerClass,
            )
          "
        />
      </slot>
    </template>
    <slot></slot>
  </Tooltip>
</template>
