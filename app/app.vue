<template>
  <div>
    <div ref="renderedElement">
      <UButton to="/" rel="noindex nofollow">
        Home
      </UButton>
    </div>

    <pre><code>{{ renderedHtml }}</code></pre>
  </div>
</template>

<script setup lang="ts">
const renderedElement = ref<HTMLElement | null>(null)
const renderedHtml = ref('')

onMounted(async () => {
  await nextTick()

  renderedHtml.value = renderedElement.value?.firstElementChild?.outerHTML ?? ''
})
</script>
