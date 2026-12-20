<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue';
import { useRoute } from 'vue-router';
import { Search } from 'lucide-vue-next';
import { failStatus, loadBoards, loadCatalog, type LoadStatus, type Post } from '../lib/api';
import { archiveOf, boardPath, countArchive, loadArchivePage, searchArchive } from '../lib/archives';
import { stats, toCard, type ThreadCard } from '../lib/cards';
import { skeletonRatios, tile } from '../lib/media';
import { stored } from '../lib/storage';
import { setTitle } from '../lib/title';
import { hintIfCut } from '../lib/hint';
import MediaThumb from '../components/MediaThumb.vue';

type Sort = 'bump' | 'images' | 'replies' | 'new';

const SORT_KEY = '4image:sort';

const SORTS: [Sort, string][] = [
  ['bump', 'Bump order'],
  ['images', 'Most images'],
  ['replies', 'Replies'],
  ['new', 'Newest'],
];

const SKELETON = skeletonRatios(24).map((ar) => tile(ar, 1));
const MORE_PX = 800;
const CHAIN_MS = 500;
const REVEAL_MS = 200;
const QUEUE_LOW = 12;
const APPEAR_MS = 40;
const APPEAR_MAX = 24;
const SEARCH_MS = 400;
const SEARCH_MIN = 2;
const COUNTS_MS = 60000;

const route = useRoute();
const board = computed(() => route.params.board as string);
const archive = computed(() => !!route.meta.archive);
const base = computed(() => boardPath(board.value, archive.value));
const title = ref('');
const cards = ref<ThreadCard[]>([]);
const total = ref<number | null>(null);
const appear = new Map<number, number>();
const revealed = ref(0);
let pump = 0;
let countsTimer = 0;
let fetchedAt = 0;
const status = ref<LoadStatus>('loading');
const savedSort = stored.get(SORT_KEY);
const sort = ref<Sort>(SORTS.some(([id]) => id === savedSort) ? (savedSort as Sort) : 'bump');

const query = ref('');
const searched = ref('');
const page = ref(1);
const ended = ref(false);
const archiveTotal = computed(() => {
  if (total.value == null) return null;
  return ended.value ? cards.value.length : Math.max(total.value, cards.value.length);
});
const busy = ref(false);
const moreFailed = ref(false);
const sentinel = ref<HTMLElement | null>(null);
const grid = ref<HTMLElement | null>(null);
let live: Set<number> | null = null;
let run = 0;
let titled = '';

watch(sort, (s) => stored.set(SORT_KEY, s));

async function load(): Promise<void> {
  const id = ++run;
  const b = board.value;
  status.value = 'loading';
  cards.value = [];
  live = null;
  ended.value = false;
  moreFailed.value = false;
  appear.clear();
  total.value = null;
  if (b !== titled) title.value = '';
  try {
    const [boards, threads] = await Promise.all([loadBoards().catch(() => []), archive.value ? loadCatalog(b).catch(() => []) : loadCatalog(b)]);
    if (id !== run) return;
    title.value = boards.find((x) => x.board === b)?.title ?? '';
    titled = b;
    if (!route.params.thread) setTitle(b, title.value);
    if (!archive.value) {
      cards.value = stagger(threads.map((t) => toCard(b, t)));
      status.value = 'ready';
      return;
    }
    if (!archiveOf(b)) {
      status.value = 'missing';
      return;
    }
    live = new Set(threads.map((t) => t.no));
    restart();
  } catch (e) {
    if (id === run) status.value = failStatus(e);
  }
}

function restart(): void {
  if (!live) return;
  const liveCount = live.size;
  run++;
  const id = run;
  const b = board.value;
  cards.value = [];
  appear.clear();
  revealed.value = 0;
  total.value = null;
  if (!searched.value) {
    countArchive(b)
      .then((n) => {
        if (id === run && n != null) total.value = Math.max(n - liveCount, 0);
      })
      .catch(() => {});
  }
  page.value = 1;
  ended.value = false;
  moreFailed.value = false;
  busy.value = false;
  status.value = 'loading';
  loadMore();
}

async function loadMore(): Promise<void> {
  const active = live;
  if (!active || busy.value || ended.value) return;
  fetchedAt = Date.now();
  const id = run;
  const b = board.value;
  const q = searched.value;
  busy.value = true;
  moreFailed.value = false;
  let posts: Post[] = [];
  try {
    if (q) {
      const found = await searchArchive(b, q, page.value);
      posts = found.posts;
      if (id === run && found.total != null) total.value = found.total;
    } else posts = await loadArchivePage(b, page.value);
  } catch (e) {
    if (id !== run) return;
    busy.value = false;
    if (failStatus(e) === 'missing') {
      ended.value = true;
      status.value = 'ready';
    } else if (!cards.value.length) status.value = 'failed';
    else moreFailed.value = true;
    return;
  }
  if (id !== run) return;
  const seen = new Set(cards.value.map((c) => c.no));
  const fresh = posts.filter((p) => !active.has(p.no) && !seen.has(p.no)).map((p) => archiveCard(b, p));
  page.value++;
  ended.value = !posts.length;
  busy.value = false;
  if (fresh.length) cards.value = [...cards.value, ...fresh];
  if (ended.value && revealed.value >= cards.value.length) status.value = 'ready';
}

function tick(): void {
  if (!live) return;
  const waitingForRow = revealed.value < cards.value.length && !ended.value && !moreFailed.value && !rowClosed(revealed.value);
  if (revealed.value < cards.value.length && !waitingForRow) {
    revealed.value++;
    status.value = 'ready';
  }
  if (status.value !== 'loading' && status.value !== 'ready') return;
  if (busy.value || ended.value || moreFailed.value || Date.now() - fetchedAt < CHAIN_MS) return;
  const needMore = waitingForRow || cards.value.length - revealed.value < QUEUE_LOW;
  if (status.value === 'loading' || (needMore && nearEnd())) loadMore();
}

function rowClosed(i: number): boolean {
  const els = grid.value?.querySelectorAll<HTMLElement>('a.card');
  const el = els?.[i];
  const last = els?.[els.length - 1];
  return !!el && !!last && el.offsetTop < last.offsetTop;
}

async function refreshCounts(): Promise<void> {
  if (archive.value || status.value !== 'ready' || document.visibilityState !== 'visible') return;
  const id = run;
  const b = board.value;
  try {
    const threads = await loadCatalog(b);
    if (id !== run) return;
    const known = new Map(cards.value.map((c) => [c.no, c]));
    for (const t of threads) {
      const card = known.get(t.no);
      if (!card) continue;
      const { replies, images } = toCard(b, t);
      card.replies = replies;
      card.images = images;
    }
  } catch {}
}

function stagger(list: ThreadCard[]): ThreadCard[] {
  list.forEach((c, i) => appear.set(c.no, Math.min(i, APPEAR_MAX) * APPEAR_MS));
  return list;
}

function archiveCard(b: string, p: Post): ThreadCard {
  const c = toCard(b, p);
  return c.media ? { ...c, media: { ...c.media, src: c.media.thumb, video: false } } : c;
}

function nearEnd(): boolean {
  const edge = grid.value?.querySelector('.card--hidden') ?? sentinel.value;
  return !!edge && edge.getBoundingClientRect().top < window.innerHeight + MORE_PX;
}

let searchTimer = 0;

function onSearch(): void {
  clearTimeout(searchTimer);
  const q = query.value.trim();
  const next = q.length >= SEARCH_MIN ? q : '';
  if (next === searched.value) return;
  searched.value = next;
  restart();
}

watch(query, () => {
  clearTimeout(searchTimer);
  searchTimer = window.setTimeout(onSearch, SEARCH_MS);
});

onMounted(() => {
  pump = window.setInterval(tick, REVEAL_MS);
  countsTimer = window.setInterval(refreshCounts, COUNTS_MS);
});
onBeforeUnmount(() => {
  run++;
  clearInterval(pump);
  clearInterval(countsTimer);
  clearTimeout(searchTimer);
});

watch(
  [board, archive],
  () => {
    query.value = '';
    searched.value = '';
    load();
  },
  { immediate: true },
);
watch(
  () => route.params.thread,
  (thread) => {
    if (!thread && title.value) setTitle(board.value, title.value);
  },
);

const shown = computed(() => {
  const list = cards.value.slice();
  if (archive.value) return list;
  if (sort.value === 'images') list.sort((a, b) => (b.images ?? 0) - (a.images ?? 0));
  else if (sort.value === 'replies') list.sort((a, b) => (b.replies ?? 0) - (a.replies ?? 0));
  else if (sort.value === 'new') list.sort((a, b) => b.no - a.no);
  return list;
});
</script>

<template>
  <main class="wrap wrap--full page">
    <div class="catalog__head">
      <h1 class="catalog__title"><span class="mono accent">/{{ board }}/</span>{{ title }}</h1>
      <span v-if="archive && archiveTotal != null" class="mono muted small">{{ revealed.toLocaleString('en-US') }} / {{ archiveTotal.toLocaleString('en-US') }} threads</span>
      <span v-else-if="!archive && status === 'ready'" class="mono muted small">{{ cards.length }} threads</span>
      <span class="grow"></span>
      <form v-if="archive" class="search" role="search" @submit.prevent="onSearch">
        <Search class="ic" aria-hidden="true" />
        <input v-model="query" type="search" placeholder="Search archived threads" aria-label="Search archived threads" />
      </form>
      <div v-else class="seg" role="group" aria-label="Sort">
        <button
          v-for="[id, label] in SORTS"
          :key="id"
          type="button"
          :data-label="label"
          :aria-pressed="sort === id"
          @click="sort = id"
        >
          {{ label }}
        </button>
      </div>
    </div>

    <p v-if="status === 'missing'" class="empty">{{ archive ? 'No archive for this board.' : 'No such board.' }}</p>
    <p v-else-if="status === 'failed'" class="empty">{{ archive ? 'Could not load the archive.' : 'Could not load the catalog.' }}</p>
    <p v-else-if="status === 'ready' && ended && !cards.length" class="empty">No threads found.</p>

    <div v-if="status === 'loading'" class="justify catalog__grid" aria-hidden="true">
      <div v-for="(s, i) in SKELETON" :key="i" class="card" :style="{ flex: s.flex }">
        <div class="card__thumb sk" :style="{ aspectRatio: s.aspectRatio }"></div>
        <span class="sk sk-line" style="width: 60%"></span>
        <span class="sk sk-line" style="width: 90%"></span>
      </div>
      <div class="justify__end"></div>
    </div>
    <div ref="grid" class="justify catalog__grid">
      <RouterLink v-for="(c, i) in shown" :key="c.no" :to="`${base}/${c.no}`" class="card" :class="archive && i >= revealed ? 'card--hidden' : 'card--in'" :style="{ flex: c.style.flex, animationDelay: `${appear.get(c.no) ?? 0}ms` }">
        <div class="card__thumb" :class="{ nopic: !c.media }" :style="{ aspectRatio: c.style.aspectRatio }">
          <MediaThumb v-if="c.media" :m="c.media" />
        </div>
        <div class="clamp card__text" @mouseenter="hintIfCut($event, `${c.subject} ${c.text}`.trim())">
          <strong v-if="c.subject">{{ c.subject }}</strong>
          {{ c.text }}
        </div>
        <div v-if="c.images != null && c.replies != null" class="mono muted small">{{ stats(c.images, c.replies) }}</div>
      </RouterLink>
      <div class="justify__end" aria-hidden="true"></div>
    </div>
    <div ref="sentinel" aria-hidden="true"></div>
    <p v-if="moreFailed" class="empty">Could not load more threads.</p>

    <RouterView v-slot="{ Component }">
      <component :is="Component" :threads="shown" />
    </RouterView>
  </main>
</template>
