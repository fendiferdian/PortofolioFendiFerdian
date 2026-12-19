<script setup>
defineProps({ index: { type: Number, required: true } })
const bg = ['#e7ebfa', '#edf0f5', '#e5eafa']
</script>

<template>
  <svg viewBox="0 0 360 195" class="block h-full w-full" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
    <defs>
      <pattern :id="`grid-${index}`" width="18" height="18" patternUnits="userSpaceOnUse">
        <path d="M18 0H0V18" fill="none" stroke="#7182c8" stroke-opacity=".17" />
      </pattern>
    </defs>
    <rect width="360" height="195" :fill="bg[index]" />
    <rect width="360" height="195" :fill="`url(#grid-${index})`" />

    <!-- 1. Dasbor Bank Sampah -->
    <g v-if="index === 0">
      <rect x="46" y="31" width="268" height="161" rx="8" fill="#9ba9df" opacity=".25" transform="translate(4 5)" />
      <rect x="46" y="31" width="268" height="161" rx="8" fill="#fff" stroke="#bec8e6" />
      <path d="M46 53h268M106 53v139" stroke="#e0e5f2" />
      <circle cx="58" cy="42" r="2" fill="#304def" /><circle cx="66" cy="42" r="2" fill="#acb8e4" /><circle cx="74" cy="42" r="2" fill="#acb8e4" />
      <text x="119" y="73" fill="#202747" font-size="11" font-family="Inter, sans-serif" font-weight="700">Dasbor Bank Sampah</text>
      <rect v-for="(y, i) in [92, 112, 132, 152]" :key="y" x="57" :y="y" :width="i === 0 ? 39 : 28" height="5" rx="2" :fill="i === 0 ? '#4b65ef' : '#d5dcef'" />
      <g v-for="(x, i) in [119, 181, 243]" :key="x">
        <rect :x="x" y="84" width="53" height="31" rx="4" fill="#edf0ff" />
        <path :d="`M${x + 7} 94h20`" stroke="#8d9ad0" stroke-width="3" />
        <text :x="x + 7" y="107" font-size="9" fill="#304def" font-family="monospace">{{ ['128', '560 kg', '24'][i] }}</text>
      </g>
      <path d="M119 172h178m-178-17h178m-178-17h178" stroke="#e0e5f2" />
      <path d="m125 166 27-10 21 4 26-17 26 4 21-13 19 4 28-15" fill="none" stroke="#3b5bff" stroke-width="2.5" stroke-linejoin="round" />
    </g>

    <!-- 2. Website Jualan Sepeda -->
    <g v-else-if="index === 1">
      <rect x="47" y="29" width="266" height="166" rx="8" fill="#a2acbb" opacity=".23" transform="translate(4 5)" />
      <rect x="47" y="29" width="266" height="166" rx="8" fill="#fff" stroke="#c9cfdb" />
      <path d="M47 55h266" stroke="#e1e5ec" />
      <text x="60" y="46" fill="#1b2130" font-size="9" font-family="Inter, sans-serif" font-weight="800" letter-spacing="1">RODA.</text>
      <path d="M248 43h18m7 0h13m8 0h7" stroke="#9ca8bb" stroke-width="2" />
      <rect x="59" y="64" width="242" height="113" rx="4" fill="#e6ebf2" />
      <text x="70" y="93" fill="#232939" font-size="12" font-family="Inter, sans-serif" font-weight="800"><tspan x="70">Temukan</tspan><tspan x="70" dy="14">sepeda Anda.</tspan></text>
      <rect x="70" y="121" width="52" height="11" rx="2" fill="#304def" />
      <g fill="none" stroke="#343e52" stroke-width="2.8" stroke-linecap="round" stroke-linejoin="round">
        <circle cx="177" cy="137" r="24" /><circle cx="262" cy="137" r="24" />
        <path d="m177 137 20-37 26 37h-46l15-30h51l-20 30m39 0-18-43 4-8h12m-71 13h17" /><circle cx="223" cy="137" r="5" />
      </g>
    </g>

    <!-- 3. Web Crawling Node.js -->
    <g v-else>
      <rect x="50" y="32" width="260" height="139" rx="9" fill="#7686bb" opacity=".25" transform="translate(4 5)" />
      <rect x="50" y="32" width="260" height="139" rx="9" fill="#151b31" />
      <path d="M50 55h260" stroke="#414b6d" />
      <circle cx="63" cy="44" r="2" fill="#a6b5ff" /><circle cx="71" cy="44" r="2" fill="#7285dc" /><circle cx="79" cy="44" r="2" fill="#4a587e" />
      <text x="180" y="47" text-anchor="middle" fill="#bec7e7" font-size="8" font-family="monospace">terminal — crawler</text>
      <text x="66" y="76" fill="#f4f5ff" font-size="10" font-family="monospace">
        <tspan fill="#9badff">$ </tspan>node crawler.js
        <tspan x="66" dy="19" fill="#aab7e6">→ Memuat halaman publik...</tspan>
        <tspan x="66" dy="15" fill="#aab7e6">→ Mengekstrak data...</tspan>
        <tspan x="66" dy="15" fill="#aab7e6">→ Menyimpan hasil ke data.json</tspan>
        <tspan x="66" dy="19" fill="#d6dfff">✓ Proses selesai</tspan>
      </text>
    </g>
  </svg>
</template>
