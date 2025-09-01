<script setup>
import { inject } from 'vue'

// 接收來自父元件的值
const props = defineProps({
  cart: { type: Array, required: true },
})
// 傳送資料到父元件
const emit = defineEmits(['emit-remove'])
const removeCart = (product) => {
  emit('emit-remove', product)
  showToast(`成功移除 "${product.title}"`)
}
// 使用已註冊的方法
const showToast = inject('showToast')
</script>
<template>
  <div class="col-md-4">
    <h2 class="mb-3">購物車</h2>
    <p v-if="props.cart.length == 0">購物車內沒有東西</p>
    <ul class="list-group mb-3">
      <li
        v-for="item in props.cart"
        :key="item.id"
        class="list-group-item d-flex justify-content-between align-items-center"
      >
        <div>
          <h6 class="my-0">{{ item.title }}</h6>
          <small class="text-muted">數量：{{ item.num }}</small>
        </div>
        <div>
          <span class="text-muted">${{ item.num * item.price }}</span>
          <button class="btn btn-sm btn-outline-danger ms-2" @click="removeCart(item)">移除</button>
        </div>
      </li>
    </ul>
  </div>
</template>
