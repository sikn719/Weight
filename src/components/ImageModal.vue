<template>
  <div class="modal" id="image-modal" @click.self="$emit('close')">
    <span class="close-modal" id="close-modal" @click="$emit('close')">&times;</span>
    <img class="modal-content" :src="imageUrl" id="modal-image">
  </div>
</template>

<script setup>
// 定义props
const props = defineProps({
  imageUrl: {
    type: String,
    required: true
  }
})

// 定义emit事件
const emit = defineEmits(['close'])
</script>

<style scoped>
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.9);
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal-content {
  max-width: 90%;
  max-height: 90%;
  border-radius: 10px;
  object-fit: contain;
}

.close-modal {
  position: absolute;
  top: 20px;
  right: 30px;
  color: white;
  font-size: 40px;
  cursor: pointer;
  transition: transform 0.3s ease;
  z-index: 1001;
}

.close-modal:hover {
  transform: scale(1.2);
}
</style>