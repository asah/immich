<script lang="ts">
  import { searchManager } from '#lib/managers/search-manager.svelte.ts';
  import { Field, NumberInput, Text } from '@immich/ui';
  import { t } from 'svelte-i18n';
  import SearchButton from './SearchButton.svelte';
  import { SEARCH_DIMENSION_PRESETS, formatDimensions } from './search-bar-utils';

  let filters = $derived(searchManager.filter.dimensions);

  const isActive = (minWidth: number, minHeight: number) =>
    filters.minWidth === minWidth && filters.minHeight === minHeight;

  const togglePreset = (minWidth: number, minHeight: number) => {
    searchManager.filter.dimensions = isActive(minWidth, minHeight) ? {} : { minWidth, minHeight };
  };
</script>

<div id="dimensions-selection">
  <Text class="pb-5">{$t('search_filter_dimensions_description')}</Text>
  {#each SEARCH_DIMENSION_PRESETS as { scale, presets } (scale)}
    <Text class="mb-2" fontWeight="medium">
      {scale === 1 ? $t('search_filter_dimensions_full_size') : $t('search_filter_dimensions_half_size')}
    </Text>
    <div class="flex flex-wrap gap-2 pb-5">
      {#each presets as { labelKey, minWidth, minHeight } (labelKey)}
        <SearchButton checked active={isActive(minWidth, minHeight)} onclick={() => togglePreset(minWidth, minHeight)}>
          {$t(labelKey)} ({formatDimensions(minWidth, minHeight)})
        </SearchButton>
      {/each}
    </div>
  {/each}
  <div class="grid grid-auto-fit-40 gap-5">
    <Field label={$t('min_width_px')}>
      <NumberInput min={1} step={1} bind:value={filters.minWidth} />
    </Field>
    <Field label={$t('min_height_px')}>
      <NumberInput min={1} step={1} bind:value={filters.minHeight} />
    </Field>
  </div>
</div>
