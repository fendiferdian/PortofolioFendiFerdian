<script setup>
import { ref, watch, onMounted, onUnmounted, computed, nextTick } from 'vue'
import Icon from './components/Icon.vue'
import Badges from './components/Badges.vue'
import ProjectArt from './components/ProjectArt.vue'

/* ====== DATA: ganti dengan datamu ====== */
const nama = 'Fendi Ferdian'
const inisial = 'FF'
const email = 'fendiferdian46@gmail.com'
const lokasi = 'Bekasi, Indonesia'
const base = import.meta.env.BASE_URL

const nav = [
  ['beranda', 'Beranda'],
  ['tentang', 'Tentang'],
  ['proyek', 'Proyek'],
  ['kontak', 'Kontak'],
]
const skills = ['PHP', 'Node.js', 'SQL/MySQL', 'HTML', 'CSS', 'JavaScript', 'Vue.js', 'VS Code', 'Git']
const socials = [
  { name: 'GitHub', icon: 'github', href: 'https://github.com/fendiferdian' },
  { name: 'LinkedIn', icon: 'linkedin', href: 'https://www.linkedin.com/in/fendi-ferdian-271466276?utm_source=share_via&utm_content=profile&utm_medium=member_android' },
]
const contacts = [
  { label: 'Email', icon: 'mail', detail: email, href: `mailto:${email}` },
  { label: 'GitHub', icon: 'github', detail: 'github.com/fendiferdian', href: 'https://github.com/fendiferdian' },
  { label: 'LinkedIn', icon: 'linkedin', detail: 'linkedin.com/in/Fendi Ferdian', href: 'https://www.linkedin.com/in/fendi-ferdian-271466276?utm_source=share_via&utm_content=profile&utm_medium=member_android' },
]
const projects = [
  {
    title: 'Sistem Informasi Bank Sampah',
    image: 'banksampah.png',
    description: 'Aplikasi web untuk mencatat setoran sampah, mengelola data nasabah, dan memantau saldo tabungan.',
    detail: 'Sistem ini menyatukan tugas harian pengelola bank sampah dalam satu dashboard. Petugas dapat mencatat berat setoran per jenis sampah dan melihat riwayat transaksi serta saldo setiap nasabah.',
    tags: ['PHP', 'MySQL', 'CSS'],
  },
  {
    title: 'Website Kontak Tala',
    image: 'kontaktala.png',
    description: 'Aplikasi web untuk mencatat data pelanggan, data lead, transaksi, pengiriman, complain dan quatation',
    detail: 'Sistem ini membantu untuk pendataan yang dilakukan oleh admin sales dan sales dalam satu dashboard agar data lebih rapih',
    tags: ['HTML', 'CSS', 'JavaScript'],
  },
  
]

/* ====== Kelas Tailwind yang dipakai ulang ====== */
const wrap = 'mx-auto w-full max-w-[1200px] px-5 sm:px-9 lg:px-12'
const btn = 'inline-flex min-h-12 items-center justify-center gap-2.5 rounded-[10px] px-[18px] text-sm font-semibold transition-colors'
const primary = `${btn} bg-[#304def] text-white hover:bg-[#213bd0]`
const secondary = `${btn} border border-line bg-panel text-ink hover:border-brand hover:text-brand`
const sectionTitle = 'text-[clamp(2rem,5vw,3.35rem)] leading-[1.06] font-bold tracking-[-0.055em]'
const sectionMotion = 'motion-safe:supports-[animation-timeline:view()]:animate-[reveal_linear_both] motion-safe:supports-[animation-timeline:view()]:[animation-timeline:view()] motion-safe:supports-[animation-timeline:view()]:[animation-range:entry_0%_entry_32%]'

/* ====== State ====== */
const readMode = () => {
  try { return localStorage.getItem('portfolio-mode') === 'gelap' } catch { return false }
}
const dark = ref(readMode())
const active = ref('beranda')
const photoFailed = ref(false)
const selected = ref(null)
const dialog = ref(null)
let opener = null
const year = new Date().getFullYear()
const project = computed(() => (selected.value === null ? null : projects[selected.value]))

/* Mode gelap/terang */
watch(dark, (value) => {
  document.documentElement.dataset.mode = value ? 'gelap' : 'terang'
  try { localStorage.setItem('portfolio-mode', value ? 'gelap' : 'terang') } catch { /* abaikan */ }
}, { immediate: true })

/* Menu aktif mengikuti posisi scroll */
function syncSection() {
  const current = [...nav].reverse().find(([id]) => (document.getElementById(id)?.getBoundingClientRect().top ?? Infinity) <= 154)
  active.value = current ? current[0] : 'beranda'
}
onMounted(() => {
  syncSection()
  window.addEventListener('scroll', syncSection, { passive: true })
  window.addEventListener('resize', syncSection)
})
onUnmounted(() => {
  window.removeEventListener('scroll', syncSection)
  window.removeEventListener('resize', syncSection)
})

/* Modal detail proyek */
async function openProject(index, event) {
  opener = event.currentTarget
  selected.value = index
  await nextTick()
  if (!dialog.value?.open) dialog.value?.showModal()
}
function onDialogClose() {
  selected.value = null
  opener?.focus()
}

</script>

<template>
  <div class="min-h-screen bg-paper font-sans text-ink">
    <!-- NAVBAR -->
    <header class="sticky top-0 z-20 border-b border-line bg-paper/90 backdrop-blur-lg">
      <div :class="[wrap, 'grid min-h-[100px] grid-cols-[1fr_auto] items-center gap-x-4 sm:min-h-[68px] sm:grid-cols-[1fr_auto_auto] sm:gap-x-8']">
        <a href="#beranda" :aria-label="`${nama} — Beranda`" class="inline-flex min-h-11 w-fit items-center gap-2.5 text-[15px] font-bold tracking-tight">
          <span class="grid size-9 place-items-center rounded-lg bg-[#304def] text-xs font-bold tracking-normal text-white">{{ inisial }}</span>
          <span>{{ nama }}</span>
        </a>
        <nav aria-label="Navigasi utama" class="col-span-2 row-start-2 flex justify-between gap-1 sm:col-span-1 sm:col-start-2 sm:row-start-1 sm:gap-6">
          <a
            v-for="[id, label] in nav"
            :key="id"
            :href="`#${id}`"
            :aria-current="active === id ? 'location' : undefined"
            class="relative flex min-h-11 items-center px-1.5 text-sm font-medium transition-colors hover:text-brand sm:min-h-[68px]"
            :class="active === id ? 'text-brand after:absolute after:inset-x-1.5 after:bottom-0 after:h-0.5 after:bg-brand' : 'text-muted'"
          >{{ label }}</a>
        </nav>
        <button
          type="button"
          aria-label="Mode gelap"
          :aria-pressed="dark"
          :title="dark ? 'Ganti ke mode terang' : 'Ganti ke mode gelap'"
          class="col-start-2 row-start-1 grid size-11 cursor-pointer place-items-center rounded-[10px] border border-line bg-panel text-ink transition-colors hover:border-brand hover:text-brand sm:col-start-3"
          @click="dark = !dark"
        >
          <Icon :name="dark ? 'sun' : 'moon'" />
        </button>
      </div>
    </header>

    <main>
      <!-- BERANDA -->
      <section id="beranda" class="relative isolate scroll-mt-28 overflow-hidden border-b border-line sm:scroll-mt-[68px]">
        <div aria-hidden="true" class="pointer-events-none absolute inset-0 -z-10 bg-[linear-gradient(to_right,var(--line)_1px,transparent_1px),linear-gradient(to_bottom,var(--line)_1px,transparent_1px)] bg-size-[44px_44px] [mask-image:radial-gradient(ellipse_at_80%_42%,black,transparent_74%)] opacity-55" />
        <div :class="[wrap, 'grid items-center gap-12 pt-[68px] pb-[62px] md:grid-cols-[1.25fr_0.92fr] md:gap-10 lg:gap-16 lg:pt-[100px] lg:pb-[92px]']">
          <div class="motion-safe:animate-[reveal_550ms_ease-out_both]">
            <h1 class="text-[clamp(2.7rem,7vw,5.4rem)] leading-[0.99] font-extrabold tracking-[-0.075em]">
              Halo, saya<br /><span class="text-brand">{{ nama }}.</span>
            </h1>
            <p class="mt-6 text-base leading-relaxed font-semibold sm:text-[17px]">
              Junior Full-Stack Web Developer <span class="mx-1 text-brand">|</span> Mahasiswa Teknik Informatika
            </p>
            <p class="mt-3 max-w-[460px] text-base leading-[1.75] text-muted">
              Mahasiswa Informatika dengan minat pada pengembangan web, basis data, dan rekayasa perangkat lunak.
            </p>
            <div class="mt-7 flex flex-wrap gap-3">
              <a href="#proyek" :class="primary">Lihat Proyek <Icon name="arrow" /></a>
              <a :href="`${base}cv-fendi-ferdian.pdf`" download :class="secondary"><Icon name="download" /> Unduh CV</a>
            </div>
            <div class="mt-6 flex items-center gap-1.5">
              <span aria-hidden="true" class="mr-2 h-px w-7 bg-line" />
              <a
                v-for="s in socials"
                :key="s.name"
                :href="s.href"
                target="_blank"
                rel="noreferrer"
                :aria-label="s.name"
                :title="s.name"
                class="grid size-11 place-items-center rounded-lg text-muted transition-colors hover:bg-wash hover:text-brand"
              ><Icon :name="s.icon" size="size-5" /></a>
            </div>
          </div>

          <figure class="relative w-full max-w-[397px] justify-self-center md:justify-self-end">
            <span aria-hidden="true" class="absolute -top-5 -right-2 font-mono text-lg text-brand sm:-right-4">+</span>
            <div class="relative rounded-[15px] border border-line bg-panel p-2.5 shadow-[0_14px_44px_-21px_#12193144]">
              <div class="relative aspect-[1.105] overflow-hidden rounded-[9px] bg-wash">
                <div v-if="photoFailed" class="grid h-full place-content-center justify-items-center gap-2 text-sm text-muted">
                  <Icon name="image" size="size-7" />Foto tidak tersedia
                </div>
                <img v-else :src="`${base}foto-profil.jpeg`" :alt="`Foto ${nama}`" width="850" height="850" class="size-full object-cover object-[50%_44%]" @error="photoFailed = true" />
              </div>
              <figcaption class="flex flex-wrap items-center justify-between gap-x-2 gap-y-1 px-1 pt-3 pb-1 font-mono text-xs font-medium tracking-[0.045em] text-muted">
                <span class="inline-flex items-center gap-1.5"><Icon name="pin" size="size-3.5 text-brand" /> {{ lokasi }}</span>
                <span>FIG. 01 / PROFIL</span>
              </figcaption>
            </div>
            <span aria-hidden="true" class="absolute -bottom-4 -left-2 font-mono text-lg text-brand sm:-left-4">+</span>
          </figure>
        </div>
      </section>

      <!-- TENTANG -->
      <section id="tentang" class="scroll-mt-28 border-b border-line sm:scroll-mt-[68px]">
        <div :class="[wrap, sectionMotion, 'py-16 lg:py-[76px]']">
          <div class="mb-7 flex items-center gap-3 font-mono text-sm font-medium tracking-[0.12em] uppercase">
            <span class="text-brand">01</span><span class="h-px w-6 bg-line" /><span class="text-muted">Tentang</span>
          </div>
          <div class="grid items-start gap-7 md:grid-cols-[1.25fr_0.92fr] lg:gap-16">
            <div>
              <h2 :class="sectionTitle">Sedikit tentang saya<span class="text-brand">.</span></h2>
              <p class="mt-5 max-w-[600px] text-base leading-[1.8] text-muted">
                Saya mahasiswa Teknik Informatika di <strong class="font-semibold text-ink">Universitas Paramadina</strong>. Saya tertarik pada pemrograman, desain web, dan perkembangan teknologi. Lewat proyek kecil, saya belajar menghubungkan antarmuka yang intuitif dengan logika dan pengelolaan data di baliknya.
              </p>
            </div>
            <div class="flex items-center gap-4 rounded-xl border border-line bg-panel p-5 md:mt-1">
              <span class="grid size-14 shrink-0 place-items-center overflow-hidden rounded-lg bg-wash text-brand">
                <Icon v-if="photoFailed" name="school" size="size-6" />
                <img v-else :src="`${base}foto-profil.jpeg`" :alt="nama" width="56" height="56" loading="lazy" class="size-full object-cover" @error="photoFailed = true" />
              </span>
              <div>
                <p class="font-mono text-xs font-medium tracking-wider text-brand uppercase">Pendidikan</p>
                <p class="mt-1.5 font-bold">Universitas Paramadina</p>
                <p class="mt-1 text-sm text-muted">S1 Teknik Informatika · Mahasiswa aktif</p>
              </div>
            </div>
          </div>
          <div class="mt-8">
            <h3 class="mb-3.5 text-sm font-semibold">Keahlian &amp; alat</h3>
            <Badges :items="skills" />
          </div>
        </div>
      </section>

      <!-- PROYEK -->
      <section id="proyek" class="scroll-mt-28 border-b border-line sm:scroll-mt-[68px]">
        <div :class="[wrap, sectionMotion, 'py-16 lg:py-[76px]']">
          <div class="mb-7 flex items-center gap-3 font-mono text-sm font-medium tracking-[0.12em] uppercase">
            <span class="text-brand">02</span><span class="h-px w-6 bg-line" /><span class="text-muted">Proyek</span>
          </div>
          <h2 :class="sectionTitle">Proyek pilihan<span class="text-brand">.</span></h2>
          <p class="mt-4 text-base leading-relaxed text-muted">Tiga contoh proyek dari proses belajar saya, mulai dari aplikasi web hingga pengolahan data.</p>
          <div class="mt-8 grid gap-5 sm:grid-cols-2 lg:grid-cols-3">
            <article
              v-for="(item, i) in projects"
              :key="item.title"
              class="group flex min-w-0 flex-col overflow-hidden rounded-[14px] border border-line bg-panel transition-[transform,border-color,box-shadow] hover:-translate-y-1 hover:border-brand/50 hover:shadow-[0_12px_28px_-18px_#304def65]"
            >
              <div class="relative aspect-[1.84] overflow-hidden border-b border-line">
                <img v-if="item.image" :src="`${base}${item.image}`" :alt="`Tampilan ${item.title}`" loading="lazy" class="size-full object-cover object-top" />
                  <ProjectArt v-else :index="i" />
                <span class="absolute top-3 left-3 rounded border border-[#d5dcef] bg-white px-2 py-1 font-mono text-xs text-[#394467]">0{{ i + 1 }}</span>
              </div>
              <div class="flex flex-1 flex-col p-5">
                <h3 class="text-lg leading-tight font-bold tracking-tight">{{ item.title }}</h3>
                <p class="mt-2.5 mb-4 text-sm leading-relaxed text-muted">{{ item.description }}</p>
                <div class="mt-auto"><Badges :items="item.tags" compact /></div>
                <button
                  type="button"
                  aria-haspopup="dialog"
                  class="mt-3 inline-flex min-h-11 w-fit cursor-pointer items-center gap-2 text-sm font-semibold text-brand hover:underline"
                  @click="openProject(i, $event)"
                >Lihat Detail <Icon name="external" size="size-4" /></button>
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- KONTAK -->
      <section id="kontak" class="scroll-mt-28 sm:scroll-mt-[68px]">
        <div :class="[wrap, sectionMotion, 'py-16 lg:py-[76px]']">
          <div class="mb-7 flex items-center gap-3 font-mono text-sm font-medium tracking-[0.12em] uppercase">
            <span class="text-brand">03</span><span class="h-px w-6 bg-line" /><span class="text-muted">Kontak</span>
          </div>
          <h2 :class="sectionTitle">Kontak<span class="text-brand">.</span></h2>
          <ul class="mt-8 grid gap-4 sm:grid-cols-3">
            <li v-for="c in contacts" :key="c.label">
              <a
                :href="c.href"
                :target="c.icon === 'mail' ? undefined : '_blank'"
                :rel="c.icon === 'mail' ? undefined : 'noreferrer'"
                class="group flex h-full items-center gap-4 rounded-[14px] border border-line bg-panel p-5 transition-[transform,border-color,box-shadow] hover:-translate-y-1 hover:border-brand/50 hover:shadow-[0_12px_28px_-18px_#304def65]"
              >
                <span class="grid size-11 shrink-0 place-items-center rounded-lg bg-wash text-brand"><Icon :name="c.icon" size="size-5" /></span>
                <span class="min-w-0">
                  <span class="block font-mono text-xs font-medium tracking-wider text-brand uppercase">{{ c.label }}</span>
                  <span class="mt-1 block break-all text-sm font-medium text-muted group-hover:text-brand">{{ c.detail }}</span>
                </span>
                <Icon name="external" size="size-4 ml-auto shrink-0 text-muted group-hover:text-brand" />
              </a>
            </li>
          </ul>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="border-t border-line">
      <div :class="[wrap, 'flex min-h-[72px] flex-wrap items-center justify-between gap-x-4 gap-y-1 py-2']">
        <p class="text-sm text-muted">© {{ year }} {{ nama }}.</p>
        <a href="#beranda" class="inline-flex min-h-11 items-center gap-2 text-sm font-medium text-muted hover:text-brand">Kembali ke atas <Icon name="up" size="size-4" /></a>
      </div>
    </footer>

    <!-- MODAL DETAIL PROYEK -->
    <dialog
      ref="dialog"
      aria-labelledby="project-title"
      class="fixed inset-0 m-auto max-h-[90vh] w-[calc(100%-2rem)] max-w-[530px] overflow-auto rounded-2xl border border-line bg-panel p-0 text-ink shadow-xl backdrop:bg-[#0a1020]/65"
      @close="onDialogClose"
    >
      <template v-if="project">
        <div class="relative aspect-[1.84] border-b border-line">
          <img v-if="project.image" :src="`${base}${project.image}`" :alt="`Tampilan ${project.title}`" class="size-full object-cover object-top" />
            <ProjectArt v-else :index="selected" />
          <button
            type="button"
            aria-label="Tutup detail proyek"
            class="absolute top-3 right-3 grid size-11 cursor-pointer place-items-center rounded-lg border border-line bg-panel text-ink hover:text-brand"
            @click="dialog.close()"
          ><Icon name="close" /></button>
        </div>
        <div class="p-6">
          <p class="mb-2 font-mono text-sm text-brand">PROYEK / 0{{ selected + 1 }}</p>
          <h2 id="project-title" class="text-2xl leading-tight font-bold tracking-tight">{{ project.title }}</h2>
          <p class="my-4 text-base leading-relaxed text-muted">{{ project.detail }}</p>
          <Badges :items="project.tags" />
        </div>
      </template>
    </dialog>
  </div>
</template>