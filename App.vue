<script setup lang="ts">
import { onLaunch, onShow, onHide } from '@dcloudio/uni-app'

onLaunch(() => {
  console.log('App Launch')
  // 检查登录状态
  const isLoggedIn = uni.getStorageSync('isLoggedIn')
  if (!isLoggedIn) {
    uni.reLaunch({
      url: '/pages/login/login'
    })
  } else {
    uni.reLaunch({
      url: '/pages/home/home'
    })
  }
})

onShow(() => {
  console.log('App Show')
})

onHide(() => {
  console.log('App Hide')
})
</script>

<style>
/*每个页面公共css */
</style>
