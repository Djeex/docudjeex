<script setup lang="ts">
const appConfig = useAppConfig()
const { buildVersion, buildVersionUrl } = useRuntimeConfig().public
const { forced: forcedColorMode } = useDocusColorMode()

interface FooterLink {
  'icon': string
  'to': string
  'target': '_blank'
  'aria-label': string
}

// Override of Docus's AppFooterRight: it builds `i-simple-icons-<key>` from
// `socials`, which would show the Gitea logo for git.djeex.fr. Keys listed
// here use our own icon instead.
const socialIcons: Record<string, string> = {
  gitea: 'i-brand-giteex',
}

const links = computed<FooterLink[]>(() => {
  const socialLinks = Object.entries(appConfig.socials || {}).flatMap(([key, url]) => {
    if (typeof url !== 'string' || !url) {
      return []
    }

    return [{
      'icon': socialIcons[key] ?? `i-simple-icons-${key}`,
      'to': url,
      'target': '_blank' as const,
      'aria-label': `${key} social link`,
    }]
  })

  const githubLink = appConfig.github && appConfig.github.url
    ? [{
        'icon': 'i-simple-icons-github',
        'to': appConfig.github.url,
        'target': '_blank' as const,
        'aria-label': 'GitHub repository',
      }]
    : []

  return [...socialLinks, ...githubLink]
})
</script>

<template>
  <template v-if="buildVersion">
    <a
      v-if="buildVersionUrl"
      :href="buildVersionUrl"
      target="_blank"
      rel="noopener"
      class="text-xs text-muted tabular-nums hover:text-default"
      title="Build version, see the change behind it"
    >v{{ buildVersion }}</a>
    <span
      v-else
      class="text-xs text-muted tabular-nums"
      title="Build version"
    >v{{ buildVersion }}</span>
  </template>
  <template v-if="links.length">
    <UButton
      v-for="(link, index) of links"
      :key="index"
      size="sm"
      v-bind="{ color: 'neutral', variant: 'ghost', ...link }"
    />
  </template>
  <UColorModeButton v-if="!forcedColorMode" />
</template>
