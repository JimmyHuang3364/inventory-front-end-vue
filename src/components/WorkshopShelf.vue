<template>
  <!-- 倉庫貨架：放著公司五種加工做出來的東西 -->
  <svg class="workshop-shelf" viewBox="0 0 640 500" role="img" aria-label="貨架上放著沖床、模具、車床、電腦車床和鉚接的加工件">
    <!-- 上層，層板頂面 y=190 -->
    <!-- 沖床：沖壓片 -->
    <g class="item">
      <path class="steel-dark" d="M118 58 H198 L218 78 V170 L198 190 H118 L98 170 V78 Z" />
      <path class="steel-light" fill-rule="evenodd" d="M110 58 H190 L210 78 V170 L190 190 H110 L90 170 V78 Z M150 101 a23 23 0 1 0 0 46 a23 23 0 1 0 0 -46 Z M126 74 a6 6 0 0 0 0 12 H174 a6 6 0 0 0 0 -12 Z M126 162 a6 6 0 0 0 0 12 H174 a6 6 0 0 0 0 -12 Z" />
    </g>

    <!-- 模具：上下模座、導柱與沖頭 -->
    <g class="item">
      <rect class="steel-dark" x="466" y="26" width="28" height="26" rx="3" />
      <rect class="steel-light" x="392" y="78" width="16" height="84" />
      <rect class="steel-light" x="552" y="78" width="16" height="84" />
      <rect class="steel" x="370" y="50" width="220" height="32" rx="4" />
      <rect class="primary" x="440" y="82" width="80" height="18" />
      <path class="steel-dark" d="M456 100 H504 V126 H456 Z" />
      <rect class="primary" x="430" y="140" width="100" height="20" />
      <rect class="steel" x="370" y="158" width="220" height="32" rx="4" />
    </g>

    <!-- 下層，層板頂面 y=420 -->
    <!-- 車床：階梯軸 -->
    <g class="item">
      <path class="steel-light" d="M92 288 L98 282 H122 L128 288 V320 H142 V372 H156 V420 H64 V372 H78 V320 H92 Z" />
      <path class="steel" d="M114 282 H122 L128 288 V320 H142 V372 H156 V420 H124 V372 H118 V320 H114 Z" />
      <path class="line" d="M92 320 H128 M78 372 H142" />
    </g>

    <!-- 電腦車床：黃銅接頭，曲面、溝槽與螺牙 -->
    <g class="item">
      <path class="brass" d="M292 274 H348 V322 H338 V332 C338 350 372 350 372 376 V390 H386 V420 H254 V390 H268 V376 C268 350 302 350 302 332 V322 H292 Z" />
      <path class="brass-dark" d="M328 274 H348 V322 H338 V332 C338 350 372 350 372 376 V390 H386 V420 H346 V390 H342 V376 C342 350 324 350 324 332 V322 H328 Z" />
      <path class="thread" d="M292 286 L348 281 M292 297 L348 292 M292 308 L348 303 M292 319 L348 314" />
    </g>

    <!-- 鉚接：兩片鋼板以鉚釘接合 -->
    <g class="item">
      <rect class="steel" x="482" y="300" width="58" height="120" rx="4" />
      <path class="steel-light" d="M500 330 H586 a4 4 0 0 1 4 4 V416 a4 4 0 0 1 -4 4 H500 a4 4 0 0 1 -4 -4 V334 a4 4 0 0 1 4 -4 Z" />
      <circle class="brass-dark" cx="519" cy="356" r="12" />
      <circle class="brass" cx="517" cy="354" r="10" />
      <circle class="brass-dark" cx="519" cy="396" r="12" />
      <circle class="brass" cx="517" cy="394" r="10" />
      <circle class="hole" cx="564" cy="375" r="10" />
    </g>

    <!-- 層板往兩側延伸到色塊邊緣 -->
    <rect class="primary" x="-1000" y="190" width="2640" height="16" />
    <rect class="primary" x="-1000" y="420" width="2640" height="16" />

    <!-- 層板標示牌 -->
    <g v-for="tag in tags" :key="tag.label" :transform="`translate(${tag.x} ${tag.y})`">
      <rect class="tag" :x="-tag.width / 2" y="0" :width="tag.width" height="38" rx="5" />
      <text y="27" text-anchor="middle">{{ tag.label }}</text>
    </g>
  </svg>
</template>

<script setup lang="ts">
const tags = [
  { label: '沖床', x: 150, y: 198, width: 72 },
  { label: '模具', x: 480, y: 198, width: 72 },
  { label: '車床', x: 110, y: 428, width: 72 },
  { label: '電腦車床', x: 320, y: 428, width: 120 },
  { label: '鉚接', x: 536, y: 428, width: 72 },
]
</script>

<style scoped>
.workshop-shelf {
  display: block;
  width: 100%;
  overflow: visible;
}

.primary { fill: var(--ms-primary); }
.steel-light { fill: var(--ms-steel-light); }
.steel { fill: var(--ms-steel); }
.steel-dark { fill: var(--ms-steel-dark); }
.brass { fill: var(--ms-brass); }
.brass-dark { fill: var(--ms-brass-dark); }
.hole { fill: var(--ms-panel); }
.tag { fill: var(--ms-tag); }

.line,
.thread {
  fill: none;
  stroke: var(--ms-steel-dark);
  stroke-width: 2;
}

.thread {
  stroke: var(--ms-field);
}

text {
  fill: var(--ms-tag-ink);
  font-family: var(--ms-font);
  font-size: 23px;
  font-weight: 500;
}

/* 載入時依序把東西放上貨架，只播放一次 */
@media (prefers-reduced-motion: no-preference) {
  .item {
    animation: place 0.4s cubic-bezier(0.3, 0, 0.3, 1) both;
  }

  .item:nth-of-type(2) { animation-delay: 0.12s; }
  .item:nth-of-type(3) { animation-delay: 0.24s; }
  .item:nth-of-type(4) { animation-delay: 0.36s; }
  .item:nth-of-type(5) { animation-delay: 0.48s; }
}

@keyframes place {
  from { transform: translateY(-36px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}
</style>
