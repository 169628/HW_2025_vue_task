<script setup>
import { inject } from 'vue'
// 接收來自父元件的值
const props = defineProps({
  data: { type: Array, required: true },
})
// 傳送資料到父元件
const emit = defineEmits(['emit-add'])
const addCart = (product) => {
  emit('emit-add', product)
  showToast(`"${product.title}" 已加入購物車`)
}
// 使用已註冊的方法
const showToast = inject('showToast')
</script>
<template>
  <div class="col-md-8">
    <h2 class="mb-3">商品列表</h2>
    <div class="row">
      <div class="col-md-4 mb-4" v-for="item in props.data" :key="item.id">
        <div class="card h-100">
          <img :src="item.img" class="card-img-top" />
          <div class="card-body d-flex flex-column">
            <h5 class="card-title">{{ item.title }}</h5>
            <p class="card-text">{{ item.content }}</p>
            <p class="fw-bold text-primary">$ {{ item.price }}</p>
            <button class="btn btn-success w-100 mt-auto" @click="addCart(item)">加入購物車</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
