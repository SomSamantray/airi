<script setup lang="ts">
import type { AnnouncementContent } from '../../../composables/announcements'

import { Badge, ScrollableArea } from '@proj-airi/ui'
import { intlFormat, parseISO } from 'date-fns'
import { TabsContent, TabsList, TabsRoot, TabsTrigger } from 'reka-ui'
import { computed, ref, useTemplateRef, watch } from 'vue'
import { useI18n } from 'vue-i18n'

const props = withDefaults(defineProps<{
  items: AnnouncementContent[]
  /**
   * `modal` renders a desktop reading board with a rounded scrollable list when several announcements exist.
   * `drawer` renders a frameless mobile layout with a horizontal title switcher inside `BottomDrawer`.
   * @default 'modal'
   */
  surface?: 'modal' | 'drawer'
  /** Announcement IDs not yet read by the current user, shown as subtle indicators in the switcher. */
  unreadIds?: ReadonlySet<string>
}>(), { surface: 'modal' })

const emit = defineEmits<{
  /** Fired when the user clicks an announcement's external call-to-action link. */
  actionClick: [item: AnnouncementContent]
}>()

const { locale, t } = useI18n()

const isDrawer = computed(() => props.surface === 'drawer')
const hasMultiple = computed(() => props.items.length > 1)

// Keep the selected ID owned by the host so reopening remembers the last announcement,
// while falling back to the newest active entry when the stored ID is empty or expired.
const selectedId = defineModel<string>('selectedId', { default: '' })
const activeId = computed({
  get: () => {
    const matched = props.items.find(item => item.id === selectedId.value)
    return matched ? matched.id : (props.items[0]?.id ?? '')
  },
  set: (value: string) => {
    selectedId.value = value
  },
})

const currentIndex = computed(() => Math.max(0, props.items.findIndex(item => item.id === activeId.value)))
const selectedItem = computed(() => props.items[currentIndex.value])
const failedCovers = ref(new Set<string>())
const readingArea = useTemplateRef<InstanceType<typeof ScrollableArea>>('readingArea')

watch(activeId, () => {
  readingArea.value?.viewport?.scrollTo({ top: 0 })
})

watch(() => props.items.map(item => item.id), (ids) => {
  if (!ids.includes(selectedId.value))
    selectedId.value = ids[0] ?? ''
}, { immediate: true })

function hasCover(item: AnnouncementContent): boolean {
  return Boolean(item.coverUrl) && !failedCovers.value.has(item.coverUrl)
}

function isUnread(id: string): boolean {
  return Boolean(props.unreadIds?.has(id))
}

function markCoverFailed(coverUrl: string) {
  const next = new Set(failedCovers.value)
  next.add(coverUrl)
  failedCovers.value = next
}

function formatShortDate(startsAt: string): string {
  return intlFormat(parseISO(startsAt), { month: '2-digit', day: '2-digit' }, { locale: locale.value })
}

function formatFullDate(startsAt: string): string {
  return intlFormat(parseISO(startsAt), { year: 'numeric', month: '2-digit', day: '2-digit' }, { locale: locale.value })
}

const ctaLinkClasses = [
  'inline-flex shrink-0 items-center gap-1 rounded-full px-3.5 py-1.5 text-xs font-medium',
  'transition-all duration-150 active:scale-97 motion-reduce:transition-none',
  'bg-primary-500/12 text-primary-700 hover:bg-primary-500/20',
  'dark:bg-primary-400/16 dark:text-primary-200 dark:hover:bg-primary-400/26',
  'focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary-500',
]
</script>

<template>
  <!-- Mobile BottomDrawer layout: calm header, horizontal title pills, and full-width detail reading. -->
  <div
    v-if="isDrawer && selectedItem"
    :class="['flex flex-col text-neutral-900 dark:text-neutral-100']"
  >
    <div :class="['mb-3 flex items-center justify-between gap-3']">
      <div :class="['flex items-center gap-1.5']">
        <slot name="leading" />
        <span :class="['font-sans-rounded text-base font-semibold tracking-tight text-neutral-900 dark:text-neutral-100']">
          {{ t('stage.announcements.title') }}
        </span>
      </div>
      <span
        v-if="hasMultiple"
        :class="['text-xs font-medium tabular-nums text-neutral-500 dark:text-neutral-400']"
      >
        {{ currentIndex + 1 }}/{{ items.length }}
      </span>
    </div>

    <TabsRoot
      v-if="hasMultiple"
      v-model="activeId"
      orientation="horizontal"
      :class="['mb-4']"
    >
      <TabsList
        :aria-label="t('stage.announcements.title')"
        :class="['flex items-center gap-2 overflow-x-auto pb-1 scrollbar-none']"
      >
        <TabsTrigger
          v-for="item in items"
          :key="item.id"
          :value="item.id"
          :class="[
            'inline-flex max-w-48 shrink-0 items-center gap-1.5 rounded-full px-3.5 py-1.5 text-xs font-medium transition-colors',
            'bg-neutral-900/5 text-neutral-600 hover:bg-neutral-900/8 hover:text-neutral-900',
            'dark:bg-white/8 dark:text-neutral-300 dark:hover:bg-white/12 dark:hover:text-neutral-50',
            'data-[state=active]:bg-primary-500/14 data-[state=active]:text-primary-700',
            'dark:data-[state=active]:bg-primary-400/22 dark:data-[state=active]:text-primary-200',
            'focus-visible:outline-2 focus-visible:outline-primary-500',
          ]"
        >
          <span :class="['truncate']">{{ item.title }}</span>
          <Badge v-if="isUnread(item.id)" dot :class="['shrink-0']" />
        </TabsTrigger>
      </TabsList>
    </TabsRoot>

    <article
      :key="selectedItem.id"
      :aria-label="selectedItem.title"
      :class="['min-w-0 break-words pb-1']"
    >
      <div
        :class="[
          selectedItem.layout === 'portrait' && hasCover(selectedItem)
            ? 'flex items-start gap-4'
            : 'flex flex-col gap-3',
        ]"
      >
        <div
          v-if="selectedItem.layout !== 'portrait' && hasCover(selectedItem)"
          :class="['overflow-hidden rounded-2xl bg-neutral-950/[0.03] dark:bg-white/[0.04]']"
        >
          <img
            :key="selectedItem.coverUrl"
            :src="selectedItem.coverUrl"
            :alt="t('stage.announcements.cover')"
            referrerpolicy="no-referrer"
            :class="['max-h-44 w-full object-contain']"
            @error="markCoverFailed(selectedItem.coverUrl)"
          >
        </div>

        <div :class="['min-w-0 flex flex-1 flex-col gap-1.5']">
          <div :class="['flex items-center gap-1.5 text-xs font-medium tabular-nums text-neutral-500 dark:text-neutral-400']">
            <span aria-hidden="true" :class="['i-mingcute:calendar-2-line size-3.5 text-primary-500 dark:text-primary-400']" />
            <time :datetime="selectedItem.startsAt">{{ formatFullDate(selectedItem.startsAt) }}</time>
          </div>
          <div :class="['flex items-start justify-between gap-3']">
            <h2 :class="['font-sans-rounded text-lg font-semibold leading-snug text-neutral-900 dark:text-neutral-50']">
              {{ selectedItem.title }}
            </h2>
            <a
              v-if="selectedItem.actionUrl && selectedItem.actionLabel"
              :href="selectedItem.actionUrl"
              target="_blank"
              rel="noopener noreferrer"
              :class="ctaLinkClasses"
              @click="emit('actionClick', selectedItem)"
            >
              <span>{{ selectedItem.actionLabel }}</span>
              <span aria-hidden="true" :class="['i-mingcute:arrow-right-up-line size-3.5']" />
            </a>
          </div>
          <p :class="['mt-1 whitespace-pre-wrap text-sm leading-relaxed text-neutral-600 dark:text-neutral-300']">
            {{ selectedItem.body }}
          </p>
        </div>

        <div
          v-if="selectedItem.layout === 'portrait' && hasCover(selectedItem)"
          :class="['w-26 shrink-0 overflow-hidden rounded-2xl bg-neutral-950/[0.03] dark:bg-white/[0.04]']"
        >
          <img
            :key="selectedItem.coverUrl"
            :src="selectedItem.coverUrl"
            :alt="t('stage.announcements.cover')"
            referrerpolicy="no-referrer"
            :class="['h-auto w-full object-contain']"
            @error="markCoverFailed(selectedItem.coverUrl)"
          >
        </div>
      </div>
    </article>
  </div>

  <!-- Desktop centered modal: airy inset rounded-xl scrollable list + open reading pane. -->
  <TabsRoot
    v-else-if="hasMultiple"
    v-model="activeId"
    orientation="vertical"
    :class="['min-h-0 flex flex-1 gap-3.5 overflow-hidden px-3.5 pb-3.5 pt-1.5 text-neutral-900 dark:text-neutral-100']"
  >
    <ScrollableArea
      :class="[
        'w-58 shrink-0 rounded-xl',
        'bg-neutral-200/55 dark:bg-neutral-800/60',
      ]"
      viewport-class="p-1.5"
    >
      <TabsList
        :aria-label="t('stage.announcements.title')"
        :class="['flex flex-col gap-1']"
      >
        <TabsTrigger
          v-for="item in items"
          :key="item.id"
          :value="item.id"
          :class="[
            'group relative w-full rounded-lg px-3 py-2.5 text-left transition-colors duration-150',
            'focus-visible:outline-2 focus-visible:outline-primary-500',
            item.id === activeId
              ? 'bg-white text-neutral-900 shadow-sm dark:bg-neutral-700/70 dark:text-neutral-50'
              : 'text-neutral-600 hover:bg-white/60 hover:text-neutral-900 dark:text-neutral-300 dark:hover:bg-neutral-800/60 dark:hover:text-neutral-50',
          ]"
        >
          <span
            v-if="item.id === activeId"
            aria-hidden="true"
            :class="['absolute inset-y-2.5 left-1.5 w-1 rounded-full bg-primary-500 dark:bg-primary-400']"
          />
          <div :class="['pl-2']">
            <div :class="['flex items-start justify-between gap-2']">
              <span :class="['line-clamp-2 text-sm font-medium leading-snug']">
                {{ item.title }}
              </span>
              <Badge v-if="isUnread(item.id)" dot :class="['mt-1.5 shrink-0']" />
            </div>
            <time
              :datetime="item.startsAt"
              :class="[
                'mt-1 block text-xs tabular-nums',
                item.id === activeId
                  ? 'text-neutral-500 dark:text-neutral-400'
                  : 'text-neutral-400 dark:text-neutral-500',
              ]"
            >
              {{ formatShortDate(item.startsAt) }}
            </time>
          </div>
        </TabsTrigger>
      </TabsList>
    </ScrollableArea>

    <ScrollableArea ref="readingArea" :class="['min-w-0 flex-1']" viewport-class="pb-3 pl-2 pr-0.5 pt-1">
      <TabsContent
        v-for="item in items"
        :key="item.id"
        :value="item.id"
        :class="['outline-none']"
      >
        <article :aria-label="item.title" :class="['min-w-0 break-words']">
          <div :class="['flex items-start justify-between gap-4']">
            <div :class="['min-w-0']">
              <h2 :class="['font-sans-rounded text-xl font-semibold leading-snug tracking-tight text-neutral-900 dark:text-neutral-50']">
                {{ item.title }}
              </h2>
              <div :class="['mt-1.5 flex items-center gap-1.5 text-xs font-medium tabular-nums text-neutral-500 dark:text-neutral-400']">
                <span aria-hidden="true" :class="['i-mingcute:calendar-2-line size-3.5 text-primary-500 dark:text-primary-400']" />
                <time :datetime="item.startsAt">{{ formatFullDate(item.startsAt) }}</time>
              </div>
            </div>
            <a
              v-if="item.actionUrl && item.actionLabel"
              :href="item.actionUrl"
              target="_blank"
              rel="noopener noreferrer"
              :class="ctaLinkClasses"
              @click="emit('actionClick', item)"
            >
              <span>{{ item.actionLabel }}</span>
              <span aria-hidden="true" :class="['i-mingcute:arrow-right-up-line size-3.5']" />
            </a>
          </div>

          <div
            :class="[
              'mt-5',
              item.layout === 'portrait' && hasCover(item) ? 'flex items-start gap-6' : 'flex flex-col gap-4',
            ]"
          >
            <div
              v-if="item.layout !== 'portrait' && hasCover(item)"
              :class="['overflow-hidden rounded-xl bg-neutral-950/[0.03] dark:bg-white/[0.04]']"
            >
              <img
                :key="item.coverUrl"
                :src="item.coverUrl"
                :alt="t('stage.announcements.cover')"
                referrerpolicy="no-referrer"
                :class="['max-h-56 w-full object-contain']"
                @error="markCoverFailed(item.coverUrl)"
              >
            </div>
            <p :class="['min-w-0 flex-1 whitespace-pre-wrap text-sm leading-7 text-neutral-700 dark:text-neutral-300']">
              {{ item.body }}
            </p>
            <div
              v-if="item.layout === 'portrait' && hasCover(item)"
              :class="['w-40 shrink-0 overflow-hidden rounded-xl bg-neutral-950/[0.03] dark:bg-white/[0.04]']"
            >
              <img
                :key="item.coverUrl"
                :src="item.coverUrl"
                :alt="t('stage.announcements.cover')"
                referrerpolicy="no-referrer"
                :class="['h-auto w-full object-contain']"
                @error="markCoverFailed(item.coverUrl)"
              >
            </div>
          </div>
        </article>
      </TabsContent>
    </ScrollableArea>
  </TabsRoot>

  <!-- Desktop centered modal: single-column reading view when only one announcement is active. -->
  <ScrollableArea
    v-else-if="selectedItem"
    :class="['min-h-0 flex-1 text-neutral-900 dark:text-neutral-100']"
    viewport-class="px-4 pb-5 pt-1.5"
  >
    <article :aria-label="selectedItem.title" :class="['min-w-0 min-h-full flex flex-col break-words']">
      <div :class="['flex items-start justify-between gap-4']">
        <div :class="['min-w-0']">
          <h2 :class="['font-sans-rounded text-xl font-semibold leading-snug tracking-tight text-neutral-900 dark:text-neutral-50']">
            {{ selectedItem.title }}
          </h2>
          <div :class="['mt-1.5 flex items-center gap-1.5 text-xs font-medium tabular-nums text-neutral-500 dark:text-neutral-400']">
            <span aria-hidden="true" :class="['i-mingcute:calendar-2-line size-3.5 text-primary-500 dark:text-primary-400']" />
            <time :datetime="selectedItem.startsAt">{{ formatFullDate(selectedItem.startsAt) }}</time>
          </div>
        </div>
        <a
          v-if="selectedItem.actionUrl && selectedItem.actionLabel"
          :href="selectedItem.actionUrl"
          target="_blank"
          rel="noopener noreferrer"
          :class="ctaLinkClasses"
          @click="emit('actionClick', selectedItem)"
        >
          <span>{{ selectedItem.actionLabel }}</span>
          <span aria-hidden="true" :class="['i-mingcute:arrow-right-up-line size-3.5']" />
        </a>
      </div>

      <div
        :class="[
          'mt-5',
          selectedItem.layout === 'portrait' && hasCover(selectedItem) ? 'flex items-start gap-6' : 'flex flex-col gap-4',
        ]"
      >
        <div
          v-if="selectedItem.layout !== 'portrait' && hasCover(selectedItem)"
          :class="['overflow-hidden rounded-xl bg-neutral-950/[0.03] dark:bg-white/[0.04]']"
        >
          <img
            :key="selectedItem.coverUrl"
            :src="selectedItem.coverUrl"
            :alt="t('stage.announcements.cover')"
            referrerpolicy="no-referrer"
            :class="['max-h-56 w-full object-contain']"
            @error="markCoverFailed(selectedItem.coverUrl)"
          >
        </div>
        <p :class="['min-w-0 flex-1 whitespace-pre-wrap text-sm leading-7 text-neutral-700 dark:text-neutral-300']">
          {{ selectedItem.body }}
        </p>
        <div
          v-if="selectedItem.layout === 'portrait' && hasCover(selectedItem)"
          :class="['w-38 shrink-0 overflow-hidden rounded-xl bg-neutral-950/[0.03] dark:bg-white/[0.04]']"
        >
          <img
            :key="selectedItem.coverUrl"
            :src="selectedItem.coverUrl"
            :alt="t('stage.announcements.cover')"
            referrerpolicy="no-referrer"
            :class="['h-auto w-full object-contain']"
            @error="markCoverFailed(selectedItem.coverUrl)"
          >
        </div>
      </div>
    </article>
  </ScrollableArea>
</template>
