<script setup>
import { ref, provide, reactive } from 'vue'
import Product from './components/Product.vue'
import Cart from './components/Cart.vue'
import Toast from './components/Toast.vue'
const pageTitle = '卡片標題'
const data = ref([
  {
    id: 1,
    title: '耳罩式藍牙耳機',
    content: '舒適配戴，支援降噪技術',
    price: 2490,
    img: 'https://images.unsplash.com/photo-1546435770-a3e426bf472b?q=80&amp;w=2065&amp;auto=format&amp;fit=crop&amp;ixlib=rb-4.1.0&amp;ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
  },
  {
    id: 2,
    title: '真無線藍牙耳機',
    content: '輕巧便攜，充電盒可額外提供20小時電力',
    price: 1890,
    img: 'https://images.unsplash.com/photo-1608148118722-56da485f9e84?w=900&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NHx8JUU3JTg0JUExJUU3JUI3JTlBJUU4JTk3JThEJUU3JTg5JTk5JUU4JTgwJUIzJUU2JUE5JTlGfGVufDB8fDB8fHww',
  },
  {
    id: 3,
    title: '智慧手環',
    content: '全天候心率監測，支援睡眠分析與運動模式',
    price: 1290,
    img: 'https://plus.unsplash.com/premium_photo-1681433383783-661b519b154a?w=900&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NXx8c21hcnQlMjBicmFjZWxldHxlbnwwfHwwfHx8MA%3D%3D',
  },
  {
    id: 4,
    title: '藍牙喇叭',
    content: '防水設計，低音渾厚，續航可達12小時',
    price: 1590,
    img: 'https://images.unsplash.com/photo-1547052178-7f2c5a20c332?w=900&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTV8fGJsdWV0b290aCUyMHNwZWFrZXJ8ZW58MHx8MHx8fDA%3D',
  },
  {
    id: 5,
    title: '行動電源 10000mAh',
    content: '雙輸出介面，支援快充與多重保護機制',
    price: 990,
    img: 'https://images.unsplash.com/photo-1706275400998-7fc21c8cd8ed?w=900&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTF8fHBvd2VyJTIwYmFua3xlbnwwfHwwfHx8MA%3D%3D',
  },
])
const cart = ref([])
// 接收自 Product 子元件的值
const addCart = (product) => {
  const index = cart.value.findIndex((item) => item.id == product.id)
  if (index != -1) {
    cart.value[index].num++
  } else {
    cart.value.push({
      ...product,
      num: 1,
    })
  }
}
// 接收自 Cart 子元件的值
const removeCart = (product) => {
  cart.value = cart.value.filter((item) => item.id != product.id)
}
// 註冊
// reactive 一定是 object
const toast = reactive({
  message: '',
  isShow: false,
})
const showToast = (message) => {
  toast.message = message
  toast.isShow = true
  setTimeout(() => {
    toast.message = ''
    toast.isShow = false
  }, 2000)
}
provide('toast', toast)
provide('showToast', showToast)
</script>

<template>
  <div id="app" class="container py-4">
    <div class="row">
      <!-- 商品列表區 -->
      <Product :data="data" @emit-add="addCart" />
      <!-- 購物車區 -->
      <Cart :cart="cart" @emit-remove="removeCart" />
    </div>

    <!-- 通知元件 -->
    <Toast />
  </div>
</template>
