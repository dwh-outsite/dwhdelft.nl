<script setup>
const { locale } = useT()

const { data: pages } = await useAsyncData(() => queryContent('pages').find())
const findPage = (language) =>
  pages.value.find((page) => page._stem === `pages/index.${language}` || page._stem === `pages/index/index.${language}`)

const localePage = findPage(locale.value)
const content = localePage || findPage('nl')

if (!content) {
  throw createError({ statusCode: 404, statusMessage: 'Page Not Found' })
}
</script>

<template>
  <div>
    <LayoutSmallHeader>{{ content.title }}</LayoutSmallHeader>

    <LanguageWarning v-if="!localePage" />

    <PagesHomeCrowdfunding />

    <LayoutPageIntroText>
      <Markdown :content="content" />
    </LayoutPageIntroText>
  </div>
</template>
