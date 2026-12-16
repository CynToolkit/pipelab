<template>
  <div class="layout">
    <div class="header">
      <div class="bold title">{{ headerSentence }}</div>
      <div class="button">
        <Button link class="list-item" @click="toggleAccountMenu">
          <i class="icon mdi mdi-account fs-24"></i>
        </Button>
        <Menu ref="$menu" :model="accountMenuItems" :popup="true" />
      </div>
    </div>
    <div class="content">
      <slot></slot>
    </div>
    <div class="footer">
      <div></div>

      <div class="footer-info">
        <div class="update-status">{{ updateStatusText }}</div>
        <div class="version-text">{{ appVersion }}</div>
      </div>
    </div>

    <Dialog
      v-model:visible="isSettingsModalVisible"
      modal
      :style="{ width: '75vw', height: '80%' }"
      :breakpoints="{ '575px': '90vw' }"
    >
      <template #header>
        <div class="flex flex-column w-full">
          <p class="text-xl text-center">Settings</p>
        </div>
      </template>

      <Settings></Settings>
    </Dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { MenuItem } from 'primevue/menuitem'
import Settings from '@renderer/components/Settings.vue'
import Menu from 'primevue/menu'
import Button from 'primevue/button'
import Dialog from 'primevue/dialog'
import { UpdateStatus } from '@main/api'
import posthog from 'posthog-js'
import { handle } from '@renderer/composables/handlers'
import { useRoute } from 'vue-router'

const route = useRoute()

const $menu = ref()

const headerSentence = computed(() => {
  return route.meta?.title as string
})

const updateStatus = ref<UpdateStatus>('update-not-available')

const appVersion = ref(window.version)
posthog.register({
  'app-version': appVersion.value
})

const updateStatusText = computed(() => {
  switch (updateStatus.value) {
    case 'update-not-available':
      return ''
    case 'update-available':
      return 'Update available, downloading...'
    case 'update-downloaded':
      return 'Update downloaded'
    case 'checking-for-update':
      return 'Checking for update...'
    case 'error':
      return 'Error'
    default:
      return ''
  }
})

const toggleAccountMenu = (event: MouseEvent) => {
  $menu.value.toggle(event)
}

const isSettingsModalVisible = ref(false)

const accountMenuItems = computed(() => {
  const result = [
    {
      label: 'Settings',
      icon: 'mdi mdi-cog',
      disabled: false,
      command: () => {
        console.log('Settings')
        isSettingsModalVisible.value = true
      }
    },
    {
      separator: true
    },
    {
      label: appVersion.value,
      icon: 'mdi mdi-information'
    }
  ] satisfies MenuItem

  return result
})

handle('update:set-status', async (event, { value }) => {
  console.log('event', event)
  console.log('value', value)

  updateStatus.value = value.status
})
</script>

<style lang="scss" scoped>
.layout {
  height: 100%;
  display: flex;
  flex-direction: column;
  width: 100%;
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;

  .header {
    padding: 4px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: var(--surface-card);
    border-bottom: 1px solid var(--surface-border);

    .title {
      font-size: 1.5rem;
      line-height: 2rem;
      margin-left: 12px;
    }

    .navigation {
      display: flex;
      align-items: center;

      .nav-button {
        display: flex;
        align-items: center;
        gap: 8px;
        padding: 8px 16px;
        font-size: 1rem;
        color: var(--text-color);
        text-decoration: none;
        border-radius: 6px;
        transition: all 0.2s ease;
        cursor: pointer;

        .icon {
          opacity: 0.8;
        }

        .nav-text {
          font-weight: 500;
        }

        &:hover {
          background-color: var(--surface-hover);
          color: var(--primary-color);

          .icon {
            opacity: 1;
          }
        }

        &.active {
          background-color: var(--primary-color);
          color: var(--primary-color-text);

          .icon {
            opacity: 1;
          }
        }

        &.scenario-filtered {
          .nav-text {
            font-weight: 600;
          }

          .scenario-indicator {
            opacity: 0.8;
            margin-left: 4px;
          }
        }

        @media (max-width: 768px) {
          padding: 6px 12px;

          .nav-text {
            display: none;
          }

          .icon {
            margin-right: 0;
          }
        }
      }
    }

    .button {
      display: flex;
      gap: 8px;
      align-items: center;
    }

    @media (max-width: 768px) {
      .navigation {
        order: 2;
      }

      .button {
        order: 3;
      }

      .title {
        order: 1;
        flex: 1;
        margin-left: 0;
        margin-right: 0;
        text-align: center;
      }
    }
  }

  .footer {
    height: 24px;
    background-color: #eee;
    border-top: 1px solid #ddd;
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    font-size: 12px;
    padding: 0 8px;

    .footer-info {
      display: flex;
      flex-direction: row;
      align-items: center;
      gap: 8px;
      white-space: nowrap;
    }
  }

  .content {
    flex: 1;
    overflow: auto;
  }
}
</style>
