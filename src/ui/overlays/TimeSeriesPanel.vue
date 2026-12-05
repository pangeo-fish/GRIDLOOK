<script lang="ts" setup>
import { storeToRefs } from "pinia";
import { computed, ref, shallowRef, watch } from "vue";

import TimeSeriesChart from "./TimeSeriesChart.vue";

import { currentLevel } from "@/lib/data/levels.ts";
import { decodeTime, isTimeUnits } from "@/lib/data/timeHandling.ts";
import {
  loadTimeSeries,
  shownByDefault,
  timeSeriesNames,
  type TTimeSeries,
} from "@/lib/data/timeSeries.ts";
import type { TSources } from "@/lib/types/GlobeTypes.ts";
import { useGlobeControlStore } from "@/store/store.ts";
import CollapsibleCard from "@/ui/common/CollapsibleCard.vue";
import { useLog } from "@/ui/common/useLog.ts";

const props = defineProps<{
  datasources?: TSources;
}>();

const { logError } = useLog();
const store = useGlobeControlStore();
const { varinfo, dimSlidersDisplay, showDistanceScale } = storeToRefs(store);

// the variables of the dataset that are series along a time coordinate
const names = computed(() =>
  props.datasources
    ? timeSeriesNames(currentLevel(props.datasources).datasources)
    : []
);

// which arrays they are: the series are read again only when this changes,
// not with every change inside the dataset (the level picked while zooming)
const seriesKey = computed(() => {
  if (!props.datasources) {
    return "";
  }
  const sources = currentLevel(props.datasources).datasources;
  return names.value
    .map((name) => `${sources[name].store}\n${sources[name].dataset}\n${name}`)
    .join("\n\n");
});

// shallow: the points are plain data, far too many to make reactive
const series = shallowRef<TTimeSeries[]>([]);

// what the user chose to show, by series name; the default for the others
const shown = ref<Record<string, boolean>>({});

function isShown(item: TTimeSeries) {
  return shown.value[item.name] ?? shownByDefault(series.value, item);
}

const visibleSeries = computed(() => series.value.filter(isShown));

function toggleSeries(item: TTimeSeries, event: Event) {
  shown.value = {
    ...shown.value,
    [item.name]: (event.target as HTMLInputElement).checked,
  };
}

watch(
  seriesKey,
  async (key) => {
    const datasources = props.datasources;
    const loaded: TTimeSeries[] = [];
    for (const result of await Promise.allSettled(
      names.value.map((name) => loadTimeSeries(datasources!, name))
    )) {
      if (result.status === "fulfilled") {
        loaded.push(result.value);
      } else {
        logError(result.reason, "Couldn't load a time series");
      }
    }
    // another dataset may have been opened meanwhile
    if (key === seriesKey.value) {
      series.value = loaded;
      shown.value = {};
    }
  },
  { immediate: true }
);

// a record can be much longer than the period of the maps (a tag keeps
// recording after the track ends): the charts show that period by default
const wholeRecord = ref(false);

// the time shown on the globe and the first and last time of the maps, in
// epoch milliseconds
const mapTime = computed(() => {
  const dimInfo = varinfo.value?.dimInfo ?? [];
  for (let i = 0; i < dimInfo.length; i++) {
    const info = dimInfo[i];
    const index = dimSlidersDisplay.value[i];
    if (
      "attrs" in info &&
      isTimeUnits(info.attrs.units) &&
      typeof index === "number" &&
      index < info.values.length
    ) {
      const timeAt = (at: number) =>
        decodeTime(info.values[at], info.attrs).valueOf();
      return {
        dimIndex: i,
        count: info.values.length,
        timeAt,
        now: timeAt(index),
        range: [timeAt(0), timeAt(info.values.length - 1)] as [number, number],
      };
    }
  }
  return undefined;
});

// the period asked for by zooming; the default one when unset
const zoomRange = ref<[number, number]>();

// the time of the line while it is dragged, and after it was dropped until the
// globe has caught up
const pickedTime = ref<number>();

watch(
  () => mapTime.value?.now,
  () => {
    pickedTime.value = undefined;
  }
);

// the globe shows the time step nearest to the time where the line was dropped
function commitTime(time: number) {
  const map = mapTime.value;
  if (!map) {
    return;
  }
  let nearest = 0;
  let distance = Infinity;
  for (let at = 0; at < map.count; at++) {
    const gap = Math.abs(map.timeAt(at) - time);
    if (gap < distance) {
      nearest = at;
      distance = gap;
    }
  }
  pickedTime.value = map.timeAt(nearest);
  store.dimSlidersValues[map.dimIndex] = nearest;
}

function toggleWholeRecord() {
  zoomRange.value = undefined;
}
</script>

<template>
  <div
    v-if="series.length > 0"
    class="time-series-panel"
    :class="{ 'above-distance-scale': showDistanceScale }"
  >
    <CollapsibleCard title="Time series">
      <TimeSeriesChart
        v-for="item in visibleSeries"
        :key="item.name"
        :series="item"
        :now="pickedTime ?? mapTime?.now"
        :range="zoomRange ?? (wholeRecord ? undefined : mapTime?.range)"
        @preview="pickedTime = $event"
        @commit="commitTime"
        @zoom="zoomRange = $event"
      />
      <details v-if="series.length > 1" class="is-size-7 px-2 mb-1">
        <summary>
          Series ({{ visibleSeries.length }}/{{ series.length }})
        </summary>
        <label
          v-for="item in series"
          :key="item.name"
          class="checkbox is-block"
        >
          <input
            type="checkbox"
            :checked="isShown(item)"
            @change="toggleSeries(item, $event)"
          />
          {{ item.label }}
        </label>
      </details>
      <div class="is-flex is-justify-content-space-between is-size-7 px-2">
        <label class="checkbox">
          <input
            v-model="wholeRecord"
            type="checkbox"
            @change="toggleWholeRecord"
          />
          Whole record
        </label>
        <a v-if="zoomRange" role="button" @click="zoomRange = undefined">
          Reset zoom
        </a>
      </div>
    </CollapsibleCard>
  </div>
  <div v-else />
</template>

<style scoped>
.time-series-panel {
  position: absolute;
  left: 8px;
  bottom: 8px;
  width: min(26rem, calc(100% - 16px));
  /* many series: the panel scrolls instead of leaving the screen */
  max-height: calc(100% - 16px);
  overflow-y: auto;
  z-index: 5;
}

/* clears the distance scale (DistanceScale.vue), drawn in the same corner */
.time-series-panel.above-distance-scale {
  bottom: 84px;
}
</style>
