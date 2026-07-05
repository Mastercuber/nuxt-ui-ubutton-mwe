<template>
  <div class="space-y-4">
    <div class="grid grid-cols-2 gap-4 items-start">
      <div ref="buttonToElement">
        <UButton to="/" rel="noindex nofollow">
          Home
        </UButton>
      </div>

      <pre><code>{{ renderedHtml.to }}</code></pre>
    </div>

    <div class="grid grid-cols-2 gap-4 items-start">
      <div ref="buttonHrefAsElement">
        <UButton href="/" rel="noindex nofollow" as="a">
          Home (as, href)
        </UButton>
      </div>

      <pre><code>{{ renderedHtml.hrefAs }}</code></pre>
    </div>

    <div class="grid grid-cols-2 gap-4 items-start">
      <div ref="buttonToExternalElement">
        <UButton to="/" external rel="noindex nofollow">
          Home (to, external)
        </UButton>
      </div>

      <pre><code>{{ renderedHtml.toExternal }}</code></pre>
    </div>
  </div>
</template>

<script setup lang="ts">
const buttonToElement = ref<HTMLElement | null>(null)
const buttonHrefAsElement = ref<HTMLElement | null>(null)
const buttonToExternalElement = ref<HTMLElement | null>(null)

const renderedHtml = reactive({
  to: '',
  hrefAs: '',
  toExternal: ''
})

function getRenderedHtml(element: HTMLElement | null): string {
  return element?.firstElementChild?.outerHTML ?? ''
}

onMounted(async () => {
  await nextTick()

  renderedHtml.to = getRenderedHtml(buttonToElement.value)
  renderedHtml.hrefAs = getRenderedHtml(buttonHrefAsElement.value)
  renderedHtml.toExternal = getRenderedHtml(buttonToExternalElement.value)
})
</script>
