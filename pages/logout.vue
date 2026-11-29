<script setup lang="ts">
definePageMeta({
  layout: false,
  public: true,
})

const { t } = useI18n()
const isLoggedIn = useIsLoggedIn()
const settings = await useSettings()

onMounted(async () => {
  await useApi('/logout')
  // Even if the call failed with 401 (already logged out), leave a clean state
  isLoggedIn.value = false
  await navigateTo(settings.value.public ? '/' : '/login')
})
</script>

<template>
  <div role="status">{{ t('logging_out') }}</div>
</template>
