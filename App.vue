<script>
	export default {
		onLaunch: function() {
			console.log('App Launch')
			// 检查登录状态
			const isLoggedIn = uni.getStorageSync('isLoggedIn');
			if (!isLoggedIn) {
				uni.reLaunch({
					url: '/pages/login/login'
				});
			} else {
				uni.reLaunch({
					url: '/pages/home/home'
				});
			}
		},
		onShow: function() {
			console.log('App Show')
		},
		onHide: function() {
			console.log('App Hide')
		}
	}
</script>

<style>
	/*每个页面公共css */
</style>
