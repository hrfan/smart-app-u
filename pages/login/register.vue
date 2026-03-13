<template>
	<view class="login-container">
		<!-- 顶部返回 -->
		<view class="back-btn" @click="goBack">
			<uni-icons type="back" size="24" color="#fff"></uni-icons>
		</view>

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
						/>
					</view>
				</view>

				<!-- 手机号输入框 -->
				<view class="input-item">
					<view class="input-wrapper">
						<uni-icons class="input-icon" type="phone" size="20" color="#8c8c8c"></uni-icons>
						<input
							class="input-field"
							type="number"
							v-model="phone"
							placeholder="请输入手机号"
							placeholder-class="input-placeholder"
							maxlength="11"
						/>
					</view>
				</view>

				<!-- 验证码输入框 + 验证码按钮 -->
				<view class="input-item code-row">
					<view class="input-wrapper code-input-wrapper">
						<uni-icons class="input-icon" type="chat" size="20" color="#8c8c8c"></uni-icons>
						<input
							class="input-field"
							type="number"
							v-model="code"
							placeholder="请输入验证码"
							placeholder-class="input-placeholder"
							maxlength="6"
						/>
					</view>
					<view
						class="code-btn"
						:class="{ disabled: countdown > 0 }"
						@click="sendCode"
					>
						<text class="code-btn-text">{{ countdown > 0 ? `${countdown}s` : '获取验证码' }}</text>
					</view>
				</view>

				<!-- 密码输入框 -->
				<view class="input-item">
					<view class="input-wrapper">
						<uni-icons class="input-icon" type="locked" size="20" color="#8c8c8c"></uni-icons>
						<input
							class="input-field"
							:type="showPassword ? 'text' : 'password'"
							v-model="password"
							placeholder="请设置登录密码"
							placeholder-class="input-placeholder"
						/>
						<view class="password-eye" @click="showPassword = !showPassword">
							<uni-icons :type="showPassword ? 'eye' : 'eye-filled'" size="20" color="#8c8c8c"></uni-icons>
						</view>
					</view>
				</view>

				<!-- 确认密码输入框 -->
				<view class="input-item">
					<view class="input-wrapper">
						<uni-icons class="input-icon" type="locked" size="20" color="#8c8c8c"></uni-icons>
						<input
							class="input-field"
							:type="showConfirmPassword ? 'text' : 'password'"
							v-model="confirmPassword"
							placeholder="请再次输入密码"
							placeholder-class="input-placeholder"
						/>
						<view class="password-eye" @click="showConfirmPassword = !showConfirmPassword">
							<uni-icons :type="showConfirmPassword ? 'eye' : 'eye-filled'" size="20" color="#8c8c8c"></uni-icons>
						</view>
					</view>
				</view>

				<!-- 用户协议 -->
				<view class="agreement-wrap" @click="agreeAgreement = !agreeAgreement">
					<view class="checkbox" :class="{ checked: agreeAgreement }">
						<uni-icons v-if="agreeAgreement" type="checkmark" size="12" color="#fff"></uni-icons>
					</view>
					<text class="agreement-text">我已阅读并同意</text>
					<text class="agreement-link">《用户协议》</text>
					<text class="agreement-text">和</text>
					<text class="agreement-link">《隐私政策》</text>
				</view>

				<!-- 注册按钮 -->
				<button class="login-btn" @click="handleRegister">注 册</button>

				<!-- 已有账号 -->
				<view class="switch-login">
					<text class="switch-text">已有账号？</text>
					<text class="switch-link" @click="goToLogin">立即登录</text>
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
				phone: '',
				code: '',
				password: '',
				confirmPassword: '',
				showPassword: false,
				showConfirmPassword: false,
				agreeAgreement: false,
				countdown: 0,
				timer: null
			}
		},
		onUnload() {
			this.clearTimer();
		},
		methods: {
			goBack() {
				uni.navigateBack();
			},
			sendCode() {
				if (this.countdown > 0) return;

				if (!this.phone || this.phone.length !== 11) {
					uni.showToast({ title: '请输入正确的手机号', icon: 'none' });
					return;
				}

				// 开始倒计时
				this.countdown = 60;
				this.timer = setInterval(() => {
					this.countdown--;
					if (this.countdown <= 0) {
						this.clearTimer();
					}
				}, 1000);

				uni.showToast({ title: '验证码已发送', icon: 'success' });
			},
			clearTimer() {
				if (this.timer) {
					clearInterval(this.timer);
					this.timer = null;
				}
			},
			handleRegister() {
				if (!this.username) {
					uni.showToast({ title: '请输入用户名', icon: 'none' });
					return;
				}
				if (!this.phone || this.phone.length !== 11) {
					uni.showToast({ title: '请输入手机号', icon: 'none' });
					return;
				}
				if (!this.code || this.code.length < 4) {
					uni.showToast({ title: '请输入验证码', icon: 'none' });
					return;
				}
				if (!this.password || this.password.length < 6) {
					uni.showToast({ title: '请设置至少6位密码', icon: 'none' });
					return;
				}
				if (this.password !== this.confirmPassword) {
					uni.showToast({ title: '两次密码输入不一致', icon: 'none' });
					return;
				}
				if (!this.agreeAgreement) {
					uni.showToast({ title: '请阅读并同意用户协议', icon: 'none' });
					return;
				}

				uni.showLoading({ title: '注册中...', mask: true });

				setTimeout(() => {
					uni.hideLoading();
					uni.showToast({ title: '注册成功', icon: 'success' });
					setTimeout(() => {
						uni.redirectTo({
							url: '/pages/login/login'
						});
					}, 1500);
				}, 1500);
			},
			goToLogin() {
				uni.redirectTo({
					url: '/pages/login/login'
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

	/* 返回按钮 */
	.back-btn {
		position: absolute;
		top: var(--status-bar-height);
		left: 24rpx;
		width: 64rpx;
		height: 64rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 100;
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

	/* 登录卡片 */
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
		margin-bottom: 24rpx;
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

	/* 页面头部 */
	.page-header {
		text-align: center;
		margin-bottom: 36rpx;
	}

	.page-title {
		display: block;
		font-size: 40rpx;
		font-weight: 600;
		color: #1a1a1a;
		margin-bottom: 12rpx;
	}

	.page-subtitle {
		display: block;
		font-size: 24rpx;
		color: #8c8c8c;
	}

	/* 登录表单 */
	.login-form {
		width: 100%;
	}

	/* 输入框项 */
	.input-item {
		margin-bottom: 24rpx;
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

	/* 验证码按钮 */
	.code-row {
		display: flex;
		align-items: center;
		justify-content: space-between;
	}

	.code-input-wrapper {
		flex: 1;
		margin-right: 20rpx;
	}

	.code-btn {
		flex-shrink: 0;
		width: 200rpx;
		height: 68rpx;
		background: #1890ff;
		border-radius: 8rpx;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.code-btn:active {
		opacity: 0.8;
	}

	.code-btn.disabled {
		background: #d9d9d9;
	}

	.code-btn-text {
		font-size: 24rpx;
		color: #ffffff;
		white-space: nowrap;
	}

	.code-btn.disabled .code-btn-text {
		color: #fff;
	}

	/* 密码眼睛 */
	.password-eye {
		flex-shrink: 0;
		padding: 8rpx;
	}

	/* 用户协议 */
	.agreement-wrap {
		display: flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 24rpx;
		flex-wrap: wrap;
	}

	.checkbox {
		width: 28rpx;
		height: 28rpx;
		border: 2rpx solid #d9d9d9;
		border-radius: 4rpx;
		margin-right: 8rpx;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.checkbox.checked {
		background: #1890ff;
		border-color: #1890ff;
	}

	.agreement-text {
		font-size: 22rpx;
		color: #8c8c8c;
	}

	.agreement-link {
		font-size: 22rpx;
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

	/* 切换登录方式 */
	.switch-login {
		display: flex;
		justify-content: center;
		align-items: center;
		margin-top: 32rpx;
	}

	.switch-text {
		font-size: 26rpx;
		color: #8c8c8c;
	}

	.switch-link {
		font-size: 26rpx;
		color: #1890ff;
		margin-left: 8rpx;
	}
</style>
