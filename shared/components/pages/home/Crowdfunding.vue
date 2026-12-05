<i18n lang="yaml">
en:
  title: LG33 Crowdfunding
  campaign: Het Huis Met De Glimlach
  description: Help turn an inherited home into a shared living community for LGBTI+ young people.
  action: View the campaign
  raised: '{amount} raised'
  achieved: '{percentage}% of the minimum goal reached'
  loading: Loading campaign progress...
  unavailable: Campaign progress is unavailable. Visit the campaign page for the latest figures.
  video: Het Huis Met De Glimlach campaign video
nl:
  title: LG33 Crowdfunding
  campaign: Het Huis Met De Glimlach
  description: Help mee om een geërfde woning te verbouwen tot een woongemeenschap voor LHBTI-jongeren.
  action: Bekijk de crowdfunding
  raised: '{amount} opgehaald'
  achieved: '{percentage}% van het minimale doel behaald'
  loading: Voortgang van de campagne laden...
  unavailable: De voortgang is niet beschikbaar. Bekijk de campagnepagina voor de actuele stand.
  video: Campagnevideo Het Huis Met De Glimlach
</i18n>

<script setup>
import crowdfundingImage from '#shared/assets/images/crowdfunding.jpg'

defineProps({
  compact: { type: Boolean, default: false },
})

const { t, locale } = useT()
const progress = ref(null)
const progressError = ref(false)

onMounted(async () => {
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
  } catch (error) {
    console.error('Failed to load crowdfunding progress:', error)
    progressError.value = true
  }
})

const formattedAmount = computed(() =>
  new Intl.NumberFormat(locale.value, { style: 'currency', currency: 'EUR', maximumFractionDigits: 0 }).format(
    progress.value.progressInEuros
  )
)
const formattedPercentage = computed(() =>
  new Intl.NumberFormat(locale.value, { maximumFractionDigits: 2 }).format(progress.value.progressPercentage)
)
</script>

<template>
  <section class="bg-white">
    <ElementsContainer :class="compact ? '!px-0 pt-8 lg:pt-0' : 'py-12 md:py-16'">
      <div
        class="mx-auto grid max-w-5xl items-center gap-8 overflow-hidden rounded-xl bg-cover bg-center px-6 py-10 text-center text-white shadow-lg md:grid-cols-2 md:px-10"
        :class="compact && 'lg:grid-cols-1'"
        :style="{
          backgroundImage: `linear-gradient(rgb(0 0 0 / 75%), rgb(0 0 0 / 75%)), url(${crowdfundingImage})`,
        }"
      >
        <div>
          <h2 class="mb-4 text-3xl font-semibold" v-text="t('title')" />
          <h3 class="mb-3 text-xl font-semibold" v-text="t('campaign')" />
          <p class="text-lg" v-text="t('description')" />
          <div v-if="progress" class="mx-auto mt-6 max-w-md">
            <p class="text-2xl font-bold" v-text="t('raised', { amount: formattedAmount })" />
            <p class="mt-1" v-text="t('achieved', { percentage: formattedPercentage })" />
            <div
              class="mt-3 h-3 overflow-hidden rounded-full bg-gray-300"
              role="progressbar"
              :aria-label="t('campaign')"
              aria-valuemin="0"
              aria-valuemax="100"
              :aria-valuenow="Math.min(progress.progressPercentage, 100)"
              :aria-valuetext="t('achieved', { percentage: formattedPercentage })"
            >
              <div
                class="h-full rounded-full bg-brand-500"
                :style="{ width: `${Math.min(progress.progressPercentage, 100)}%` }"
              />
            </div>
          </div>
          <p v-else class="mt-6" role="status" v-text="t(progressError ? 'unavailable' : 'loading')" />
          <a
            href="https://crowdaboutnow.nl/campagnes/3057"
            target="_blank"
            rel="noopener noreferrer"
            class="mt-6 inline-block"
          >
            <ElementsPrimaryButton>{{ t('action') }}</ElementsPrimaryButton>
          </a>
        </div>
        <div class="aspect-video overflow-hidden rounded-lg bg-black shadow-lg">
          <iframe
            src="https://www.youtube-nocookie.com/embed/2e09R8FtWQQ"
            :title="t('video')"
            class="size-full"
            loading="lazy"
            referrerpolicy="strict-origin-when-cross-origin"
            allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen
          />
        </div>
      </div>
    </ElementsContainer>
  </section>
</template>
