<!--
  Macaron « Wer ist wer 2026 » — bouton rond avec la couverture, lien vers /vote.
  Affiché jusqu'au 20 décembre 2026 (fin du vote), puis disparaît tout seul.
-->
<template>
  <a v-if="show" href="/vote" class="vb" :aria-label="`${$t('riviera.voteBadge')} — Wer ist wer in Schaffhausen 2026`">
    <svg class="vb-ring" viewBox="0 0 200 200" aria-hidden="true">
      <defs><path id="vb-path" d="M100,100 m-80,0 a80,80 0 1,1 160,0 a80,80 0 1,1 -160,0"/></defs>
      <text><textPath href="#vb-path" startOffset="0">{{ ringText }}</textPath></text>
    </svg>
    <img class="vb-img" src="/wer-ist-wer/couverture-sn.jpg" alt="">
  </a>
</template>

<script setup>
const { t } = useI18n()
const show = ref(false)
const ringText = computed(() => `${t('riviera.voteBadge').toUpperCase()} · WER IST WER 2026 · ${t('riviera.voteBadge').toUpperCase()} · `)
onMounted(() => { show.value = new Date() < new Date('2026-12-21T00:00:00+01:00') })
</script>

<style>
.vb{position:fixed;left:16px;bottom:16px;z-index:50;width:108px;height:108px;display:block;text-decoration:none;
  filter:drop-shadow(0 6px 16px rgba(0,0,0,.28));transition:transform .2s;}
.vb:hover{transform:scale(1.06);}
.vb-ring{position:absolute;inset:0;width:100%;height:100%;border-radius:50%;background:#E5484D;animation:vb-spin 22s linear infinite;}
.vb-ring text{font-family:'Sora',sans-serif;font-weight:800;font-size:15.5px;letter-spacing:.06em;fill:#fff;}
.vb-img{position:absolute;left:21%;top:21%;width:58%;height:58%;border-radius:50%;object-fit:cover;object-position:50% 50%;
  border:3px solid #fff;box-shadow:0 0 0 2px #E5484D;}
@keyframes vb-spin{to{transform:rotate(360deg);}}
@media (prefers-reduced-motion:reduce){.vb-ring{animation:none;}}
@media (max-width:640px){.vb{width:92px;height:92px;left:12px;bottom:12px;}}
</style>
