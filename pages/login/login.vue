<template>
	<view class="login-container">
		<!-- 波浪背景 -->
		<view class="wave-container">
			<view class="wave-layer wave1"></view>
			<view class="wave-layer wave2"></view>
			<view class="wave-layer wave3"></view>
		</view>

		<!-- 登录卡片 -->
		<view class="login-card">
			<!-- Logo/标题区域 -->
			<view class="login-header">
				<view class="logo-wrapper">
					<image class="logo-img" src="/static/logo.png" mode="aspectFit"></image>
				</view>
				<text class="app-title">企业管理系统</text>
				<text class="app-subtitle">Enterprise Management System</text>
			</view>

			<!-- 表单区域 -->
			<view class="login-form">
				<!-- 用户名输入框 -->
				<view class="input-item">
					<view class="input-wrapper">
						<uni-icons class="input-icon" type="person" size="20" color="#8c8c8c"></uni-icons>
						<input
							class="input-field"
							type="text"
							v-model="username"
							placeholder="请输入用户名"
							placeholder-class="input-placeholder"
							confirm-type="next"
						/>
					</view>
				</view>

				<!-- 密码输入框 -->
				<view class="input-item">
					<view class="input-wrapper">
						<uni-icons class="input-icon" type="locked" size="20" color="#8c8c8c"></uni-icons>
						<input
							class="input-field"
							type="password"
							v-model="password"
							placeholder="请输入密码"
							placeholder-class="input-placeholder"
							confirm-type="done"
							@confirm="handleLogin"
						/>
					</view>
				</view>

				<!-- 记住密码 / 验证码登录 -->
				<view class="form-options">
					<view class="remember-wrap" @click="rememberPwd = !rememberPwd">
						<view class="checkbox" :class="{ checked: rememberPwd }">
							<text v-if="rememberPwd" class="check-mark">✓</text>
						</view>
						<text class="remember-text">记住密码</text>
					</view>
					<view class="captcha-link" @click="goToSmsLogin">
						<text class="link-text">验证码登录</text>
					</view>
				</view>

				<!-- 登录按钮 -->
				<button class="login-btn" @click="handleLogin">登 录</button>

				<!-- 分割线 -->
				<view class="divider">
					<view class="divider-line"></view>
					<view class="third-login">
						<view class="third-item">
							<uni-icons type="weixin" size="28" color="#07c160"></uni-icons>
							<text class="third-text">微信登录</text>
						</view>
					</view>
					<view class="divider-line"></view>
				</view>

				<!-- 底部辅助信息 -->
				<view class="footer-links">
					<view class="link" @click="goToForgotPwd">
						<text class="link-text">忘记密码？</text>
					</view>
					<text class="link-divider">|</text>
					<view class="link" @click="goToRegister">
						<text class="link-text">立即注册</text>
					</view>
				</view>

				<!-- 版本信息 -->
				<view class="version-info">
					<text class="version-text">v1.0.0</text>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				username: '',
				password: '',
				rememberPwd: false
			}
		},
		onLoad() {
			const savedUser = uni.getStorageSync('savedUsername');
			const savedPwd = uni.getStorageSync('savedPassword');
			if (savedUser && savedPwd) {
				this.username = savedUser;
				this.password = savedPwd;
				this.rememberPwd = true;
			}
		},
		methods: {
			handleLogin() {
				if (!this.username) {
					uni.showToast({ title: '请输入用户名', icon: 'none' });
					return;
				}
				if (!this.password) {
					uni.showToast({ title: '请输入密码', icon: 'none' });
					return;
				}

				// 验证用户名和密码
				if (this.username !== '123' || this.password !== '123') {
					uni.showToast({ title: '用户名或密码错误', icon: 'none' });
					return;
				}

				if (this.rememberPwd) {
					uni.setStorageSync('savedUsername', this.username);
					uni.setStorageSync('savedPassword', this.password);
				} else {
					uni.removeStorageSync('savedUsername');
					uni.removeStorageSync('savedPassword');
				}

				uni.showLoading({ title: '登录中...', mask: true });

				setTimeout(() => {
					uni.hideLoading();
					uni.setStorageSync('loggedUsername', this.username);
					uni.setStorageSync('isLoggedIn', true);
					uni.reLaunch({
						url: '/pages/home/home'
					});
				}, 1000);
			},
			goToSmsLogin() {
				uni.navigateTo({
					url: '/pages/login/sms-login'
				});
			},
			goToForgotPwd() {
				uni.navigateTo({
					url: '/pages/login/forgot-pwd'
				});
			},
			goToRegister() {
				uni.navigateTo({
					url: '/pages/login/register'
				});
			}
		}
	}
</script>

<style lang="scss">
	/* 全屏容器 */
	.login-container {
		position: relative;
		width: 100vw;
		height: 100vh;
		overflow: hidden;
		background-color: #1890ff;
		background-image:
			radial-gradient(circle at 25% 25%, rgba(255,255,255,0.08) 2rpx, transparent 2rpx),
			radial-gradient(circle at 75% 75%, rgba(255,255,255,0.06) 3rpx, transparent 3rpx);
		background-size: 60rpx 60rpx;
		display: flex;
		justify-content: center;
		align-items: center;
	}

	/* 波浪容器 */
	.wave-container {
		position: absolute;
		bottom: 0;
		left: 0;
		width: 100%;
		height: 280rpx;
		overflow: hidden;
		pointer-events: none;
	}

	/* 波浪层 */
	.wave-layer {
		position: absolute;
		left: 0;
		width: 200%;
		height: 240rpx;
		bottom: 0;
		background-repeat: repeat-x;
	}

	/* 第一层波浪 */
	.wave1 {
		background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 120" preserveAspectRatio="none"><path d="M0,60 C150,120 350,0 600,60 C850,120 1050,0 1200,60 L1200,120 L0,120 Z" fill="rgba(255,255,255,0.06)" /></svg>') repeat-x;
		background-size: 50% 100%;
		animation: wave-scroll 20s linear infinite;
		bottom: 0;
	}

	/* 第二层波浪 */
	.wave2 {
		background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 120" preserveAspectRatio="none"><path d="M0,60 C200,0 400,120 600,60 C800,0 1000,120 1200,60 L1200,120 L0,120 Z" fill="rgba(255,255,255,0.08)" /></svg>') repeat-x;
		background-size: 50% 100%;
		animation: wave-scroll 16s linear infinite reverse;
		bottom: 0;
	}

	/* 第三层波浪 */
	.wave3 {
		background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 120" preserveAspectRatio="none"><path d="M0,60 C180,100 380,20 600,60 C820,100 1020,20 1200,60 L1200,120 L0,120 Z" fill="rgba(255,255,255,0.1)" /></svg>') repeat-x;
		background-size: 50% 100%;
		animation: wave-scroll 12s linear infinite;
		bottom: 0;
	}

	@keyframes wave-scroll {
		0% { transform: translateX(0); }
		100% { transform: translateX(-50%); }
	}

	/* 登录卡片 - 居中显示 */
	.login-card {
		position: relative;
		z-index: 10;
		width: 580rpx;
		margin-top: auto;
		margin-bottom: auto;
		background: #ffffff;
		border-radius: 16rpx;
		box-shadow: 0 16rpx 48rpx rgba(0, 37, 85, 0.15);
		padding: 48rpx 48rpx 44rpx;
	}

	/* 登录头部 */
	.login-header {
		text-align: center;
		margin-bottom: 36rpx;
	}

	.logo-wrapper {
		width: 88rpx;
		height: 88rpx;
		margin: 0 auto 24rpx;
		border-radius: 18rpx;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.logo-img {
		width: 52rpx;
		height: 52rpx;
	}

	.app-title {
		display: block;
		font-size: 38rpx;
		font-weight: 600;
		color: #1a1a1a;
		margin-bottom: 10rpx;
		letter-spacing: 2rpx;
	}

	.app-subtitle {
		display: block;
		font-size: 22rpx;
		color: #8c8c8c;
		letter-spacing: 3rpx;
	}

	/* 登录表单 */
	.login-form {
		width: 100%;
	}

	/* 输入框项 */
	.input-item {
		margin-bottom: 28rpx;
	}

	.input-wrapper {
		display: flex;
		align-items: center;
		background: #f7f9fc;
		border: 2rpx solid #e8e8e8;
		border-radius: 8rpx;
		padding: 0 24rpx;
		transition: all 0.2s;
	}

	.input-wrapper:focus-within {
		background: #ffffff;
		border-color: #1890ff;
		box-shadow: 0 0 0 4rpx rgba(24, 144, 255, 0.1);
	}

	.input-icon {
		flex-shrink: 0;
		margin-right: 12rpx;
	}

	.input-field {
		flex: 1;
		height: 68rpx;
		font-size: 28rpx;
		color: #262626;
	}

	.input-placeholder {
		color: #bfbfbf;
		font-size: 28rpx;
	}

	/* 表单选项 */
	.form-options {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 32rpx;
	}

	.remember-wrap {
		display: flex;
		align-items: center;
		cursor: pointer;
	}

	.checkbox {
		width: 32rpx;
		height: 32rpx;
		border: 2rpx solid #d9d9d9;
		border-radius: 4rpx;
		margin-right: 10rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		transition: all 0.2s;
		background: #fff;
	}

	.checkbox.checked {
		background: #1890ff;
		border-color: #1890ff;
	}

	.check-mark {
		color: #fff;
		font-size: 20rpx;
		font-weight: bold;
	}

	.remember-text {
		font-size: 24rpx;
		color: #595959;
	}

	.captcha-link {
		font-size: 24rpx;
	}

	.link-text {
		font-size: 24rpx;
		color: #1890ff;
	}

	/* 登录按钮 */
	.login-btn {
		width: 100%;
		height: 80rpx;
		background: linear-gradient(90deg, #1890ff 0%, #36a3f5 100%);
		border-radius: 8rpx;
		color: #ffffff;
		font-size: 30rpx;
		font-weight: 400;
		border: none;
		line-height: 80rpx;
		letter-spacing: 6rpx;
		box-shadow: 0 6rpx 20rpx rgba(24, 144, 255, 0.3);
	}

	.login-btn:active {
		opacity: 0.9;
		transform: scale(0.99);
	}

	/* 分割线 */
	.divider {
		display: flex;
		align-items: center;
		margin: 28rpx 0;
	}

	.divider-line {
		flex: 1;
		height: 1rpx;
		background: #e8e8e8;
	}

	/* 第三方登录 */
	.third-login {
		display: flex;
		justify-content: center;
		padding: 0 24rpx;
	}

	.third-item {
		display: flex;
		align-items: center;
		gap: 12rpx;
	}

	.third-text {
		font-size: 24rpx;
		color: #595959;
	}

	/* 底部链接 */
	.footer-links {
		display: flex;
		justify-content: center;
		align-items: center;
		margin-top: 24rpx;
	}

	.link {
		font-size: 24rpx;
	}

	.link-divider {
		color: #d9d9d9;
		margin: 0 20rpx;
		font-size: 22rpx;
	}

	/* 版本信息 */
	.version-info {
		text-align: center;
		margin-top: 20rpx;
	}

	.version-text {
		font-size: 20rpx;
		color: #bfbfbf;
	}
</style>
