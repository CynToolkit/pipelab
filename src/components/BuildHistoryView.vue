<template>
  <div class="build-history-view">
    <div class="header">
      <div class="header-left">
        <button class="back-button" @click="$emit('update:visible', false)">
          <i class="pi pi-times"></i>
          <span>Close</span>
        </button>
        <div class="header-titles">
          <h2>Build History</h2>
        </div>
      </div>
    </div>

    <!-- Build History Content -->
    <div class="build-history-content">
      <!-- Loading State -->
      <div v-if="isLoading" class="loading">
        <p>Loading build history...</p>
      </div>

      <!-- Error State -->
      <div v-else-if="error" class="error">
        <p>{{ error }}</p>
        <button class="retry-btn" @click="retryLoad">Retry</button>
      </div>

      <!-- Build History List -->
      <div v-else class="history-list">
        <div v-if="hasEntries" class="entries">
          <div v-for="entry in entries" :key="entry.id" class="entry" :class="entry.status">
            <div class="entry-header">
              <h4>{{ entry.projectName }}</h4>
              <span class="status-badge" :class="entry.status">
                {{ entry.status }}
              </span>
            </div>
            <div class="entry-details">
              <p>Started: {{ formatDate(entry.startTime) }}</p>
              <p v-if="entry.duration">Duration: {{ formatDuration(entry.duration) }}</p>
              <p>Steps: {{ entry.completedSteps }}/{{ entry.totalSteps }}</p>
            </div>
          </div>
        </div>

        <!-- Empty State -->
        <div v-else class="empty-state">
          <p>No build history entries found.</p>
          <p>Start a build to see your history here!</p>
        </div>
      </div>

      <!-- Storage Info -->
      <div v-if="storageInfo" class="storage-info">
        <p>Total Entries: {{ storageInfo.totalEntries }}</p>
        <p>Total Size: {{ formatSize(storageInfo.totalSize) }}</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useBuildHistory } from '../renderer/store/build-history'
import { storeToRefs } from 'pinia'

// Composables
const buildHistoryStore = useBuildHistory()

// Computed properties from build history store
const { entries, isLoading, error, storageInfo, hasEntries } = storeToRefs(buildHistoryStore)

// Methods
const formatDate = (timestamp: number): string => {
  return new Date(timestamp).toLocaleString()
}

const formatDuration = (duration: number): string => {
  const seconds = Math.floor(duration / 1000)
  const minutes = Math.floor(seconds / 60)
  const hours = Math.floor(minutes / 60)

  if (hours > 0) {
    return `${hours}h ${minutes % 60}m`
  } else if (minutes > 0) {
    return `${minutes}m ${seconds % 60}s`
  } else {
    return `${seconds}s`
  }
}

const formatSize = (bytes: number): string => {
  const units = ['B', 'KB', 'MB', 'GB']
  let size = bytes
  let unitIndex = 0

  while (size >= 1024 && unitIndex < units.length - 1) {
    size /= 1024
    unitIndex++
  }

  return `${size.toFixed(1)} ${units[unitIndex]}`
}

const retryLoad = async (): Promise<void> => {
  try {
    await buildHistoryStore.loadEntries()
  } catch (error) {
    console.error('Failed to retry loading build history:', error)
  }
}

defineEmits<{
  'update:visible': [value: boolean]
}>()
</script>

<style scoped>
.build-history-view {
  padding: 20px;
  max-width: 800px;
  margin: 0 auto;
}

.header {
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 1px solid #eee;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 20px;
}

.back-button {
  display: flex;
  align-items: center;
  gap: 8px;
  background: none;
  border: 1px solid #ddd;
  padding: 8px 12px;
  border-radius: 6px;
  color: #666;
  cursor: pointer;
  font-size: 0.9em;
  transition: all 0.2s ease;
}

.back-button:hover {
  background-color: #f8f9fa;
  border-color: #007bff;
  color: #007bff;
}

.header-titles {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.build-history-content {
  min-height: 200px;
}

.loading {
  text-align: center;
  padding: 40px;
  color: #666;
}

.error {
  text-align: center;
  padding: 40px;
  color: #dc3545;
}

.retry-btn {
  background-color: #6c757d;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  margin-top: 10px;
}

.retry-btn:hover {
  background-color: #545b62;
}

.history-list {
  margin-top: 20px;
}

.entries {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.entry {
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: white;
}

.entry-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.entry-header h4 {
  margin: 0;
  color: #333;
}

.status-badge {
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 0.8em;
  text-transform: uppercase;
}

.status-badge.completed {
  background-color: #d4edda;
  color: #155724;
}

.status-badge.failed {
  background-color: #f8d7da;
  color: #721c24;
}

.status-badge.running {
  background-color: #cce7ff;
  color: #0066cc;
}

.status-badge.cancelled {
  background-color: #e2e3e5;
  color: #383d41;
}

.entry-details p {
  margin: 5px 0;
  color: #666;
  font-size: 0.9em;
}

.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: #666;
}

.empty-state p {
  margin: 10px 0;
}

.storage-info {
  margin-top: 30px;
  padding: 15px;
  background-color: #f8f9fa;
  border-radius: 8px;
  font-size: 0.9em;
  color: #666;
}

.storage-info p {
  margin: 5px 0;
}
</style>
