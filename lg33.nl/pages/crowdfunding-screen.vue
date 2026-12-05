<i18n lang="yaml">
en:
  eyebrow: Crowdfunding
  campaign: Het Huis Met De Glimlach
  description: Help turn an inherited home into a shared living community for LGBTI+ young people.
  raised: raised
  achieved: '{percentage}% of the minimum goal reached'
  unavailable: Visit lg33.nl/glimlach for the latest figures.
  support: Support us at
nl:
  eyebrow: Crowdfunding
  campaign: Het Huis Met De Glimlach
  description: Help mee om een geërfde woning te verbouwen tot een woongemeenschap voor LHBTI-jongeren.
  raised: opgehaald
  achieved: '{percentage}% van het minimale doel behaald'
  unavailable: Kijk op lg33.nl/glimlach voor de actuele stand.
  support: Steun ons via
</i18n>

<script setup>
import crowdfundingImage from '#shared/assets/images/crowdfunding.jpg'

useHead({
  title: 'Crowdfunding – Stichting LG33',
  meta: [{ name: 'robots', content: 'noindex' }],
})

const WIDTH = 1920
const HEIGHT = 1080
const REFRESH_INTERVAL = 5 * 60 * 1000

const { t, locale } = useT()
const progress = ref(null)
const progressError = ref(false)
const scale = ref(1)

const updateScale = () => {
  scale.value = Math.min(window.innerWidth / WIDTH, window.innerHeight / HEIGHT)
}

const loadProgress = async () => {
  try {
    const campaign = await $fetch('https://api.crowdaboutnow.nl/campaigns/3057', { timeout: 10000 })
    if (
      !Number.isFinite(campaign?.progressInEuros) ||
      campaign.progressInEuros < 0 ||
      !Number.isFinite(campaign?.progressPercentage) ||
      campaign.progressPercentage < 0
    ) {
      throw new Error('Invalid crowdfunding progress data')
    }
    progress.value = campaign
    progressError.value = false
  } catch (error) {
    console.error('Failed to load crowdfunding progress:', error)
    if (!progress.value) progressError.value = true
  }
}

let refreshTimer
onMounted(() => {
  updateScale()
  window.addEventListener('resize', updateScale)
  loadProgress()
  refreshTimer = setInterval(loadProgress, REFRESH_INTERVAL)
})
onBeforeUnmount(() => {
  window.removeEventListener('resize', updateScale)
  clearInterval(refreshTimer)
})

const formattedAmount = computed(() =>
  new Intl.NumberFormat(locale.value, { style: 'currency', currency: 'EUR', maximumFractionDigits: 0 }).format(
    progress.value.progressInEuros
  )
)
const formattedPercentage = computed(() =>
  new Intl.NumberFormat(locale.value, { maximumFractionDigits: 0 }).format(progress.value.progressPercentage)
)
const barWidth = computed(() => Math.min(progress.value?.progressPercentage ?? 0, 100))
</script>

<template>
  <div class="fixed inset-0 flex items-center justify-center overflow-hidden bg-black">
    <div
      class="relative shrink-0 overflow-hidden bg-gray-950 text-white"
      :style="{ width: `${WIDTH}px`, height: `${HEIGHT}px`, transform: `scale(${scale})` }"
    >
      <div
        class="absolute inset-0 scale-110 bg-cover bg-center opacity-40 blur-sm"
        :style="{ backgroundImage: `url(${crowdfundingImage})` }"
      />
      <div class="absolute inset-0 bg-gradient-to-br from-brand-900/95 via-black/80 to-brand-700/70" />
      <div class="absolute -left-40 -top-40 size-[700px] rounded-full bg-brand-500/30 blur-3xl" />
      <div class="absolute -bottom-60 right-0 size-[800px] rounded-full bg-pink-500/20 blur-3xl" />

      <div class="relative grid h-full grid-cols-[1fr_820px] gap-28 p-20">
        <div class="flex flex-col">
          <div class="flex items-center gap-6">
            <div class="text-6xl font-bold tracking-[0.3em]">LG33</div>
            <div class="h-12 w-px bg-white/40" />
            <div class="text-5xl font-semibold uppercase tracking-wide text-brand-300" v-text="t('eyebrow')" />
          </div>

          <h1 class="mt-12 text-balance text-[104px] font-bold leading-[0.95] tracking-tight" v-text="t('campaign')" />
          <p class="mt-8 text-balance text-[44px] leading-snug text-white/90" v-text="t('description')" />

          <div class="mt-auto pt-12">
            <template v-if="progress">
              <div class="flex items-end gap-6">
                <span
                  class="bg-gradient-to-r from-white to-brand-200 bg-clip-text text-[150px] font-bold tabular-nums leading-none text-transparent"
                  v-text="formattedAmount"
                />
                <span class="pb-4 text-6xl text-white/90" v-text="t('raised')" />
              </div>
              <div class="mt-10 h-10 overflow-hidden rounded-full bg-white/15 ring-1 ring-white/20">
                <div class="h-full rounded-full bg-brand-400" :style="{ width: `${barWidth}%` }" />
              </div>
              <p
                class="mt-6 text-[52px] leading-tight text-white/90"
                v-text="t('achieved', { percentage: formattedPercentage })"
              />
            </template>
            <p v-else-if="progressError" class="text-[52px] leading-tight text-white/90" v-text="t('unavailable')" />
          </div>
        </div>

        <div class="flex min-h-0 flex-col gap-12">
          <img
            :src="crowdfundingImage"
            alt=""
            class="min-h-0 w-full flex-1 rounded-3xl object-cover shadow-2xl ring-1 ring-white/20"
          />

          <div class="rounded-3xl bg-white p-10 text-center text-gray-900 shadow-2xl">
            <div class="text-5xl font-semibold uppercase tracking-wide text-brand-700" v-text="t('support')" />
            <div class="mt-4 text-[108px] font-bold leading-none tracking-tight">
              lg33.nl<span class="text-brand-600">/</span>glimlach
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
