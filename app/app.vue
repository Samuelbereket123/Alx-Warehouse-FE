<script setup>
import { ref } from 'vue'

const isDragging = ref(false)
const files = ref([])
const fileInput = ref(null)

const onDragOver = (e) => {
  e.preventDefault()
  isDragging.value = true
}

const onDragLeave = () => {
  isDragging.value = false
}

const onDrop = (e) => {
  e.preventDefault()
  isDragging.value = false
  const droppedFiles = Array.from(e.dataTransfer.files)
  handleFiles(droppedFiles)
}

const triggerFileInput = () => {
  fileInput.value.click()
}

const onFileSelect = (e) => {
  const selectedFiles = Array.from(e.target.files)
  handleFiles(selectedFiles)
}

const handleFiles = (newFiles) => {
  newFiles.forEach(file => {
    // Basic file info to display
    const fileObj = {
      id: Math.random().toString(36).substr(2, 9),
      name: file.name,
      size: (file.size / 1024).toFixed(1) + ' KB',
      type: file.type
    }
    files.value.unshift(fileObj)
  })
}

const removeFile = (id) => {
  files.value = files.value.filter(f => f.id !== id)
}
</script>

<template>
  <div class="main-container">
    <div class="upload-card">
      <div 
        class="drop-zone" 
        :class="{ 'active': isDragging }"
        @dragover="onDragOver"
        @dragleave="onDragLeave"
        @drop="onDrop"
        @click="triggerFileInput"
      >
        <input 
          type="file" 
          ref="fileInput" 
          class="hidden" 
          multiple 
          @change="onFileSelect"
          style="display: none"
        />
        
        <div class="icon-wrapper">
          <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>
        </div>
        
        <h2 class="upload-title">Drop your files here</h2>
        <p class="upload-subtitle">Support for images, documents, and videos</p>
        
        <button class="browse-btn" @click.stop="triggerFileInput">
          Browse Files
        </button>
      </div>

      <div v-if="files.length > 0" class="file-list">
        <div v-for="file in files" :key="file.id" class="file-item">
          <div class="file-info">
            <div class="file-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M13 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9z"/><polyline points="13 2 13 9 20 9"/></svg>
            </div>
            <div>
              <div class="file-name">{{ file.name }}</div>
              <div style="font-size: 0.75rem; color: #94a3b8;">{{ file.size }}</div>
            </div>
          </div>
          <button class="remove-btn" @click="removeFile(file.id)">
            <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/></svg>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
