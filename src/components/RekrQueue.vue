<template>
  <div class="min-h-screen bg-slate-50 pb-16">
    <header class="bg-white border-b border-slate-200">
      <div class="mx-auto flex max-w-6xl flex-col gap-4 px-4 py-6 md:flex-row md:items-center md:justify-between">
        <div>
          <h1 class="text-3xl font-semibold text-slate-900">Rekreate Queue</h1>
          <p class="mt-1 text-sm text-slate-500">
            See all reels being rekreated, drafts that are ready, and what’s already posted.
          </p>
        </div>
        <div class="flex flex-col gap-4 md:flex-row md:items-center md:gap-8">
          <div class="flex items-center gap-8 text-sm">
            <div>
              <p class="text-xs uppercase tracking-wide text-slate-400">In queue</p>
              <p class="text-2xl font-semibold text-slate-900">{{ statsSummary.inQueue }}</p>
            </div>
            <div>
              <p class="text-xs uppercase tracking-wide text-slate-400">Drafts ready</p>
              <p class="text-2xl font-semibold text-slate-900">{{ statsSummary.draftsReady }}</p>
            </div>
          </div>
          <button
            class="w-full rounded-full bg-emerald-500 px-4 py-2 text-xs font-semibold text-white shadow-sm transition hover:bg-emerald-400 md:w-auto"
            type="button"
          >
            + New batch
          </button>
        </div>
      </div>
    </header>

    <main class="mx-auto max-w-6xl px-4 py-8 space-y-6">
      <section
        class="flex flex-col gap-4 rounded-2xl border border-slate-200 bg-white px-4 py-4 shadow-sm md:flex-row md:items-center md:justify-between"
      >
        <div class="flex flex-wrap gap-2">
          <button
            v-for="option in statusOptions"
            :key="option.value"
            class="flex items-center gap-2 rounded-full px-3 py-1.5 text-xs font-semibold transition"
            :class="statusFilter === option.value ? 'bg-emerald-500 text-white shadow-sm' : 'bg-slate-100 text-slate-700 hover:bg-slate-200'"
            type="button"
            @click="statusFilter = option.value"
          >
            <span>{{ option.label }}</span>
            <span class="text-[11px] font-medium text-white/80" :class="statusFilter === option.value ? '' : 'text-slate-500'">
              {{ pillCount(option.value) }}
            </span>
          </button>
        </div>
        <div class="flex w-full flex-col gap-3 md:w-auto md:flex-row md:items-center md:gap-3">
          <label class="relative w-full md:w-56">
            <span class="pointer-events-none absolute inset-y-0 left-3 flex items-center text-slate-400">
              <svg class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="m21 21-4.35-4.35m0-5.4a6.4 6.4 0 1 1-12.8 0 6.4 6.4 0 0 1 12.8 0z" />
              </svg>
            </span>
            <input
              v-model="search"
              type="text"
              placeholder="Search handle, caption, ID…"
              class="w-full rounded-xl border border-slate-200 bg-white px-9 py-2 text-sm text-slate-900 placeholder:text-slate-400 focus:border-emerald-400 focus:outline-none focus:ring-2 focus:ring-emerald-100"
            />
          </label>
          <select
            v-model="sourceFilter"
            class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-sm text-slate-900 focus:border-emerald-400 focus:outline-none focus:ring-2 focus:ring-emerald-100 md:w-48"
          >
            <option v-for="option in sourceOptions" :key="option.value" :value="option.value">
              {{ option.label }}
            </option>
          </select>
        </div>
      </section>

      <section>
        <div
          v-if="filteredItems.length === 0"
          class="rounded-2xl border border-dashed border-slate-300 bg-white px-6 py-10 text-center shadow-sm"
        >
          <p class="text-lg font-semibold text-slate-900">Nothing here yet.</p>
          <p class="mt-1 text-sm text-slate-500">
            Start a new batch by selecting reels or dropping a competitor’s Instagram handle.
          </p>
          <button
            class="mt-4 rounded-full bg-emerald-500 px-4 py-2 text-sm font-semibold text-white shadow-sm transition hover:bg-emerald-400"
            type="button"
          >
            + Rekreate reels
          </button>
        </div>

        <div v-else class="space-y-4">
          <article
            v-for="item in filteredItems"
            :key="item.id"
            class="rounded-2xl border border-slate-200 bg-white px-4 py-4 shadow-sm"
          >
            <div class="flex flex-col gap-3 border-b border-slate-100 pb-4 md:flex-row md:items-center md:justify-between">
              <div class="flex flex-wrap items-center gap-3">
                <span class="font-mono text-xs text-slate-500">{{ item.id }}</span>
                <span
                  class="rounded-full px-3 py-1 text-xs font-semibold"
                  :class="statusBadgeClass(item.status)"
                >
                  {{ statusLabel(item.status) }}
                  <template v-if="item.status === 'generating'"> · {{ item.progress }}% generating</template>
                </span>
              </div>
              <div class="flex flex-wrap items-center gap-x-4 gap-y-2 text-xs text-slate-500">
                <span class="rounded-full border px-3 py-1 font-semibold" :class="platformBadgeClass(item.platform)">
                  {{ item.platform }}
                </span>
                <span>Source: @{{ item.sourceHandle }}</span>
                <span>{{ formatDuration(item.durationSeconds) }}</span>
                <span>{{ itemCountLabel(item.batchIndex, item.batchTotal) }}</span>
                <span>Added {{ formatRelativeTime(item.createdAt) }}</span>
              </div>
            </div>

            <div class="grid gap-4 py-4 md:grid-cols-2">
              <div class="space-y-2">
                <p class="text-[11px] uppercase tracking-wide text-slate-500">Original reel</p>
                <div class="relative">
                  <video
                    v-if="item.originalVideoUrl"
                    :src="item.originalVideoUrl"
                    controls
                    class="aspect-[9/16] w-full rounded-xl border border-slate-200 bg-slate-100 object-cover"
                  ></video>
                  <div
                    v-else
                    class="flex aspect-[9/16] w-full items-center justify-center rounded-xl border border-slate-200 bg-slate-100 text-xs text-slate-500"
                  >
                    Original preview not available.
                  </div>
                  <button
                    class="absolute bottom-3 left-3 rounded-full bg-white/90 px-3 py-1 text-[11px] font-semibold text-slate-700 shadow-sm backdrop-blur transition hover:bg-white"
                    type="button"
                    @click="openPreview(item)"
                  >
                    Quick preview
                  </button>
                </div>
                <p class="text-xs text-slate-700 line-clamp-2">
                  {{ item.originalCaption }}
                </p>
              </div>

              <div class="space-y-2">
                <p class="text-[11px] uppercase tracking-wide text-slate-500">Rekreated reel</p>
                <div class="space-y-2">
                  <template v-if="['draft', 'posted'].includes(item.status) && item.recreatedVideoUrl">
                    <video
                      :src="item.recreatedVideoUrl"
                      controls
                      class="aspect-[9/16] w-full rounded-xl border border-slate-200 bg-slate-100 object-cover"
                    ></video>
                  </template>
                  <template v-else-if="item.status === 'queued'">
                    <div
                      class="flex aspect-[9/16] w-full items-center justify-center rounded-xl border border-slate-200 bg-slate-50 text-sm text-slate-500"
                    >
                      Waiting in queue…
                    </div>
                  </template>
                  <template v-else-if="item.status === 'generating'">
                    <div
                      class="flex aspect-[9/16] w-full flex-col items-center justify-center gap-2 rounded-xl border border-slate-200 bg-slate-50 text-sm text-slate-500"
                    >
                      <span>Reel is being rekreated…</span>
                      <div class="h-1.5 w-32 rounded-full bg-slate-100">
                        <div
                          class="h-full rounded-full bg-amber-500 transition-all"
                          :style="{ width: `${item.progress}%` }"
                        ></div>
                      </div>
                    </div>
                  </template>
                  <template v-else-if="item.status === 'failed'">
                    <div
                      class="flex aspect-[9/16] w-full items-center justify-center rounded-xl border border-slate-200 bg-slate-50 text-sm text-rose-500"
                    >
                      We couldn’t generate this reel.
                    </div>
                  </template>
                  <template v-else>
                    <div
                      class="flex aspect-[9/16] w-full items-center justify-center rounded-xl border border-slate-200 bg-slate-50 text-sm text-slate-500"
                    >
                      Rekreated preview not available.
                    </div>
                  </template>
                  <div
                    v-if="item.status === 'generating'"
                    class="h-1.5 w-full rounded-full bg-slate-100"
                  >
                    <div
                      class="h-full rounded-full bg-amber-500 transition-all"
                      :style="{ width: `${item.progress}%` }"
                    ></div>
                  </div>
                </div>
                <p class="text-xs text-slate-700 line-clamp-2">
                  {{ item.generatedCaption ?? 'Caption will be available once draft is ready.' }}
                </p>
              </div>
            </div>

            <div class="flex flex-col gap-3 border-t border-slate-100 pt-4 md:flex-row md:items-center md:justify-between">
              <div class="flex flex-wrap gap-2">
                <button
                  class="rounded-full border border-slate-200 bg-white px-4 py-2 text-xs font-semibold text-slate-700 transition hover:border-slate-300 hover:bg-slate-50"
                  type="button"
                  @click="openPreview(item)"
                >
                  Preview
                </button>
                <button
                  class="rounded-full px-4 py-2 text-xs font-semibold transition"
                  :class="item.status === 'draft' ? 'bg-emerald-500 text-white hover:bg-emerald-400' : 'bg-emerald-100 text-emerald-400 cursor-not-allowed'"
                  :disabled="item.status !== 'draft'"
                  type="button"
                  @click="approveAndPost(item)"
                >
                  Approve &amp; Post
                </button>
                <button
                  class="rounded-full border border-slate-200 px-4 py-2 text-xs font-semibold text-slate-600 transition hover:border-slate-300 hover:bg-slate-50 disabled:cursor-not-allowed disabled:text-slate-300"
                  :disabled="item.status !== 'draft'"
                  type="button"
                  @click="openEditor(item)"
                >
                  Edit in studio
                </button>
                <button
                  class="rounded-full border border-slate-200 px-4 py-2 text-xs font-semibold text-slate-600 transition hover:border-slate-300 hover:bg-slate-50 disabled:cursor-not-allowed disabled:text-slate-300"
                  :disabled="item.status === 'generating'"
                  type="button"
                  @click="regenerate(item)"
                >
                  Regenerate
                </button>
                <button
                  class="rounded-full border border-slate-200 px-4 py-2 text-xs font-semibold text-slate-600 transition hover:border-slate-300 hover:bg-slate-50 disabled:cursor-not-allowed disabled:text-slate-300"
                  :disabled="!canDownload(item)"
                  type="button"
                  @click="download(item)"
                >
                  Download
                </button>
              </div>
              <p class="text-xs text-slate-500">Batch: {{ item.batchLabel }}</p>
            </div>
          </article>
        </div>
      </section>
    </main>

    <transition name="fade">
      <div v-if="showPreview && selectedItem" class="fixed inset-0 z-40 flex items-center justify-center px-4">
        <div class="absolute inset-0 bg-slate-900/40 backdrop-blur-[1px]" @click="closePreview"></div>
        <div class="relative z-10 w-full max-w-4xl overflow-hidden rounded-3xl border border-slate-200 bg-white shadow-2xl">
          <header class="flex items-center justify-between border-b border-slate-100 px-6 py-4">
            <div>
              <p class="font-mono text-xs text-slate-500">{{ selectedItem.id }}</p>
              <h3 class="text-lg font-semibold text-slate-900">Preview original vs rekreated reel</h3>
            </div>
            <button
              class="rounded-full border border-slate-200 bg-white px-3 py-1 text-xs font-semibold text-slate-600 transition hover:bg-slate-50"
              type="button"
              @click="closePreview"
            >
              Close
            </button>
          </header>
          <div class="grid gap-6 px-6 py-6 md:grid-cols-2">
            <div class="space-y-3">
              <p class="text-[11px] uppercase tracking-wide text-slate-500">Original reel</p>
              <video
                v-if="selectedItem.originalVideoUrl"
                :src="selectedItem.originalVideoUrl"
                controls
                autoplay
                class="aspect-[9/16] w-full rounded-2xl border border-slate-200 bg-slate-100 object-cover"
              ></video>
              <div
                v-else
                class="flex aspect-[9/16] w-full items-center justify-center rounded-2xl border border-slate-200 bg-slate-50 text-sm text-slate-500"
              >
                Original preview not available.
              </div>
              <p class="text-xs text-slate-600">
                {{ selectedItem.originalCaption }}
              </p>
            </div>
            <div class="space-y-3">
              <p class="text-[11px] uppercase tracking-wide text-slate-500">Rekreated reel</p>
              <template v-if="['draft', 'posted'].includes(selectedItem.status) && selectedItem.recreatedVideoUrl">
                <video
                  :src="selectedItem.recreatedVideoUrl"
                  controls
                  autoplay
                  class="aspect-[9/16] w-full rounded-2xl border border-slate-200 bg-slate-100 object-cover"
                ></video>
              </template>
              <template v-else-if="selectedItem.status === 'generating'">
                <div
                  class="flex aspect-[9/16] w-full flex-col items-center justify-center gap-2 rounded-2xl border border-slate-200 bg-slate-50 text-sm text-slate-500"
                >
                  <span>Reel is being rekreated…</span>
                  <div class="h-1.5 w-32 rounded-full bg-slate-100">
                    <div
                      class="h-full rounded-full bg-amber-500 transition-all"
                      :style="{ width: `${selectedItem.progress}%` }"
                    ></div>
                  </div>
                </div>
              </template>
              <template v-else-if="selectedItem.status === 'failed'">
                <div
                  class="flex aspect-[9/16] w-full items-center justify-center rounded-2xl border border-slate-200 bg-slate-50 text-sm text-rose-500"
                >
                  We couldn’t generate this reel.
                </div>
              </template>
              <template v-else>
                <div
                  class="flex aspect-[9/16] w-full items-center justify-center rounded-2xl border border-slate-200 bg-slate-50 text-sm text-slate-500"
                >
                  Rekreated preview not available.
                </div>
              </template>
              <p class="text-xs text-slate-600">
                {{ selectedItem.generatedCaption ?? 'Caption will be available once draft is ready.' }}
              </p>
            </div>
          </div>
          <footer class="flex flex-col gap-3 border-t border-slate-100 px-6 py-4 md:flex-row md:items-center md:justify-between">
            <div class="flex flex-wrap gap-2">
              <button
                class="rounded-full px-4 py-2 text-xs font-semibold text-white transition"
                :class="selectedItem.status === 'draft' ? 'bg-emerald-500 hover:bg-emerald-400' : 'bg-emerald-200 text-emerald-500 cursor-not-allowed'"
                :disabled="selectedItem.status !== 'draft'"
                type="button"
                @click="approveAndPost(selectedItem)"
              >
                Approve &amp; Post
              </button>
              <button
                class="rounded-full border border-slate-200 px-4 py-2 text-xs font-semibold text-slate-600 transition hover:border-slate-300 hover:bg-slate-50 disabled:cursor-not-allowed disabled:text-slate-300"
                :disabled="selectedItem.status !== 'draft'"
                type="button"
                @click="openEditor(selectedItem)"
              >
                Edit in studio
              </button>
              <button
                class="rounded-full border border-slate-200 px-4 py-2 text-xs font-semibold text-slate-600 transition hover:border-slate-300 hover:bg-slate-50 disabled:cursor-not-allowed disabled:text-slate-300"
                :disabled="selectedItem.status === 'generating'"
                type="button"
                @click="regenerate(selectedItem)"
              >
                Regenerate
              </button>
              <button
                class="rounded-full border border-slate-200 px-4 py-2 text-xs font-semibold text-slate-600 transition hover:border-slate-300 hover:bg-slate-50 disabled:cursor-not-allowed disabled:text-slate-300"
                :disabled="!canDownload(selectedItem)"
                type="button"
                @click="download(selectedItem)"
              >
                Download
              </button>
            </div>
            <p class="text-xs text-slate-500">
              Source: @{{ selectedItem.sourceHandle }} · {{ formatDuration(selectedItem.durationSeconds) }}
            </p>
          </footer>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

type Status = 'queued' | 'generating' | 'draft' | 'posted' | 'failed'

interface QueueItem {
  id: string
  status: Status
  platform: 'Instagram' | 'TikTok' | 'YouTube Shorts'
  sourceType: 'competitor' | 'uploads'
  sourceHandle: string
  originalPostId: string
  originalVideoUrl: string
  recreatedVideoUrl: string | null
  originalCaption: string
  generatedCaption: string | null
  durationSeconds: number
  createdAt: string
  batchLabel: string
  batchIndex: number
  batchTotal: number
  progress: number
}

const queueItems = ref<QueueItem[]>([
  {
    id: 'RK-0241',
    status: 'queued',
    platform: 'Instagram',
    sourceType: 'competitor',
    sourceHandle: 'fitfuelstudio',
    originalPostId: 'IG-8823',
    originalVideoUrl: 'https://cdn.coverr.co/videos/walking-on-sand-4298/1080p.mp4',
    recreatedVideoUrl: null,
    originalCaption: 'Top 3 shoulder openers before every push day. Save this for your next workout.',
    generatedCaption: null,
    durationSeconds: 23,
    createdAt: new Date(Date.now() - 8 * 60 * 1000).toISOString(),
    batchLabel: '@fitfuelstudio – 12 reels',
    batchIndex: 2,
    batchTotal: 12,
    progress: 0,
  },
  {
    id: 'RK-0242',
    status: 'generating',
    platform: 'Instagram',
    sourceType: 'competitor',
    sourceHandle: 'lowimpactlaura',
    originalPostId: 'IG-8824',
    originalVideoUrl: 'https://cdn.coverr.co/videos/hiking-on-a-sunny-day-3003/1080p.mp4',
    recreatedVideoUrl: null,
    originalCaption: '5 low-impact cardio swaps to keep your knees happy.',
    generatedCaption: null,
    durationSeconds: 32,
    createdAt: new Date(Date.now() - 25 * 60 * 1000).toISOString(),
    batchLabel: '@lowimpactlaura – 18 reels',
    batchIndex: 7,
    batchTotal: 18,
    progress: 62,
  },
  {
    id: 'RK-0243',
    status: 'draft',
    platform: 'TikTok',
    sourceType: 'uploads',
    sourceHandle: 'rekr.ai',
    originalPostId: 'TK-4411',
    originalVideoUrl: 'https://cdn.coverr.co/videos/girl-on-a-laptop-3384/1080p.mp4',
    recreatedVideoUrl: 'https://cdn.coverr.co/videos/girl-on-a-laptop-3384/1080p.mp4',
    originalCaption: 'POV: You repurpose a webinar in under 10 minutes.',
    generatedCaption: 'POV: Your long-form webinar just turned into an 18s TikTok hook. 🔁',
    durationSeconds: 18,
    createdAt: new Date(Date.now() - 55 * 60 * 1000).toISOString(),
    batchLabel: 'Webinar remix – 8 reels',
    batchIndex: 4,
    batchTotal: 8,
    progress: 100,
  },
  {
    id: 'RK-0244',
    status: 'posted',
    platform: 'Instagram',
    sourceType: 'uploads',
    sourceHandle: 'rekr.ai',
    originalPostId: 'IG-8826',
    originalVideoUrl: 'https://cdn.coverr.co/videos/boxing-training-6813/1080p.mp4',
    recreatedVideoUrl: 'https://cdn.coverr.co/videos/boxing-training-6813/1080p.mp4',
    originalCaption: 'We asked Rekr AI to remix our March campaign hero video.',
    generatedCaption: 'New hero reel dropped: 15s of the March launch made for Reels.',
    durationSeconds: 27,
    createdAt: new Date(Date.now() - 3 * 60 * 60 * 1000).toISOString(),
    batchLabel: 'March hero launch – 5 reels',
    batchIndex: 5,
    batchTotal: 5,
    progress: 100,
  },
  {
    id: 'RK-0245',
    status: 'failed',
    platform: 'YouTube Shorts',
    sourceType: 'competitor',
    sourceHandle: 'macro.maria',
    originalPostId: 'YT-9982',
    originalVideoUrl: '',
    recreatedVideoUrl: null,
    originalCaption: 'What 40g of plant protein looks like.',
    generatedCaption: null,
    durationSeconds: 34,
    createdAt: new Date(Date.now() - 26 * 60 * 60 * 1000).toISOString(),
    batchLabel: '@macro.maria – 20 reels',
    batchIndex: 11,
    batchTotal: 20,
    progress: 0,
  },
])

const statusFilter = ref<'all' | Status>('all')
const sourceFilter = ref<'all' | 'competitor' | 'uploads'>('all')
const search = ref('')

const statusOptions: Array<{ value: 'all' | Status; label: string }> = [
  { value: 'all', label: 'All' },
  { value: 'queued', label: 'In queue' },
  { value: 'generating', label: 'Generating' },
  { value: 'draft', label: 'Drafts' },
  { value: 'posted', label: 'Posted' },
  { value: 'failed', label: 'Failed' },
]

const sourceOptions = [
  { value: 'all', label: 'All sources' },
  { value: 'competitor', label: 'Competitor handles' },
  { value: 'uploads', label: 'My uploads' },
] as const

const showPreview = ref(false)
const selectedItem = ref<QueueItem | null>(null)

const stats = computed(() => {
  return queueItems.value.reduce(
    (acc, item) => {
      acc[item.status] += 1
      return acc
    },
    {
      queued: 0,
      generating: 0,
      draft: 0,
      posted: 0,
      failed: 0,
    } as Record<Status, number>,
  )
})

const statsSummary = computed(() => ({
  inQueue: stats.value.queued + stats.value.generating,
  draftsReady: stats.value.draft,
}))

const filteredItems = computed(() => {
  const term = search.value.trim().toLowerCase()
  return queueItems.value.filter((item) => {
    const matchesStatus = statusFilter.value === 'all' || item.status === statusFilter.value
    const matchesSource = sourceFilter.value === 'all' || item.sourceType === sourceFilter.value
    const searchable = [item.id, item.sourceHandle, item.originalCaption, item.generatedCaption ?? '', item.originalPostId]
      .join(' ')
      .toLowerCase()
    const matchesSearch = term === '' || searchable.includes(term)
    return matchesStatus && matchesSource && matchesSearch
  })
})

const statusLabel = (status: Status) => {
  switch (status) {
    case 'queued':
      return 'Queued'
    case 'generating':
      return 'Generating'
    case 'draft':
      return 'Draft ready'
    case 'posted':
      return 'Posted'
    case 'failed':
      return 'Failed'
    default:
      return status
  }
}

const statusBadgeClass = (status: Status) => {
  switch (status) {
    case 'queued':
      return 'bg-slate-100 text-slate-700'
    case 'generating':
      return 'bg-amber-100 text-amber-700'
    case 'draft':
      return 'bg-emerald-100 text-emerald-700'
    case 'posted':
      return 'bg-sky-100 text-sky-700'
    case 'failed':
      return 'bg-rose-100 text-rose-700'
  }
}

const platformBadgeClass = (platform: QueueItem['platform']) => {
  switch (platform) {
    case 'Instagram':
      return 'border-pink-100 bg-pink-50 text-pink-600'
    case 'TikTok':
      return 'border-slate-200 bg-slate-100 text-slate-700'
    case 'YouTube Shorts':
      return 'border-rose-100 bg-rose-50 text-rose-600'
    default:
      return 'border-slate-200 bg-slate-50 text-slate-600'
  }
}

const pillCount = (value: 'all' | Status) => {
  if (value === 'all') {
    return queueItems.value.length
  }
  return stats.value[value]
}

const itemCountLabel = (index: number, total: number) => `Reel ${index}/${total}`

const formatDuration = (seconds: number) => {
  if (seconds < 60) {
    return `${seconds}s`
  }
  const minutes = Math.floor(seconds / 60)
  const remaining = seconds % 60
  return `${minutes}m ${remaining.toString().padStart(2, '0')}s`
}

const formatRelativeTime = (isoDate: string) => {
  const elapsed = Date.now() - new Date(isoDate).getTime()
  const minute = 60 * 1000
  const hour = 60 * minute
  const day = 24 * hour

  if (elapsed < minute) return 'just now'
  if (elapsed < hour) return `${Math.floor(elapsed / minute)} min ago`
  if (elapsed < day) return `${Math.floor(elapsed / hour)} h ago`
  return `${Math.floor(elapsed / day)} d ago`
}

const openPreview = (item: QueueItem) => {
  selectedItem.value = item
  showPreview.value = true
}

const closePreview = () => {
  showPreview.value = false
  selectedItem.value = null
}

const approveAndPost = (item: QueueItem) => {
  console.log('Approve & Post', item.id)
}

const openEditor = (item: QueueItem) => {
  console.log('Open editor for', item.id)
}

const regenerate = (item: QueueItem) => {
  console.log('Regenerate reel', item.id)
}

const download = (item: QueueItem) => {
  if (!canDownload(item)) return
  console.log('Download reel', item.id)
}

const canDownload = (item: QueueItem) =>
  !!item.recreatedVideoUrl && item.status !== 'queued' && item.status !== 'generating'
</script>
