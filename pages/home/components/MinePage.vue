<template>
	<view class="page">
		<!-- 顶部背景 -->
		<view class="header">
			<view class="header-bg"></view>

			<!-- 员工信息与公司 -->
			<view class="user-section">
				<view class="user-left">
					<image class="avatar" src="/static/logo.png" mode="aspectFill"></image>
					<view class="user-info">
						<text class="name">{{ username }}</text>
						<view class="tags">
							<text class="tag">技术部</text>
							<text class="tag">员工</text>
						</view>
					</view>
				</view>
				<view class="company-info">
					<text class="company-name">某某科技有限公司</text>
					<text class="company-slogan">让办公更高效</text>
				</view>
			</view>
		</view>

		<!-- 统计 -->
		<view class="stats-card">
			<view class="stat-item" v-for="(item, index) in stats" :key="index">
				<text class="stat-num">{{ item.value }}</text>
				<text class="stat-label">{{ item.label }}</text>
			</view>
		</view>

		<!-- 服务 -->
		<view class="section">
			<view class="section-title">我的服务</view>
			<view class="service-list">
				<view class="service-item" v-for="(item, index) in services" :key="index" @click="handleClick(item)">
					<view class="service-icon" :style="{background: item.color}">
						<uni-icons :type="item.icon" size="18" color="#fff"></uni-icons>
					</view>
					<text class="service-name">{{ item.title }}</text>
				</view>
			</view>
		</view>

		<!-- 功能 -->
		<view class="section">
			<view class="list">
				<view class="list-item" v-for="(item, index) in list1" :key="index" @click="handleClick(item)">
					<view class="list-left">
						<view class="list-icon" :style="{background: item.color}">
							<uni-icons :type="item.icon" size="14" color="#fff"></uni-icons>
						</view>
						<text class="list-text">{{ item.title }}</text>
					</view>
					<uni-icons type="right" size="12" color="#C4C7CC"></uni-icons>
				</view>
			</view>
		</view>

		<!-- 设置 -->
		<view class="section">
			<view class="list">
				<view class="list-item" v-for="(item, index) in list2" :key="index" @click="handleClick(item)">
					<view class="list-left">
						<view class="list-icon" :style="{background: item.color}">
							<uni-icons :type="item.icon" size="14" color="#fff"></uni-icons>
						</view>
						<text class="list-text">{{ item.title }}</text>
					</view>
					<uni-icons type="right" size="12" color="#C4C7CC"></uni-icons>
				</view>
			</view>
		</view>

		<!-- 退出 -->
		<view class="logout" @click="handleLogout">
			<text>退出登录</text>
		</view>

		<!-- 版本 -->
		<view class="version">v1.0.0</view>
	</view>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface ServiceItem {
	icon: string
	title: string
	color: string
}

interface ListItem {
	icon: string
	title: string
	color: string
}

const username = ref('')

const stats = ref([
	{ value: '28', label: '待办任务' },
	{ value: '156', label: '审批' },
	{ value: '42', label: '日志' }
])

const services = ref<ServiceItem[]>([
	{ icon: 'flag', title: '任务', color: '#1890FF' },
	{ icon: 'paper', title: '审批', color: '#52C41A' },
	{ icon: 'calendar', title: '考勤', color: '#FAAD14' },
	{ icon: 'wallet', title: '报销', color: '#EB2F96' },
	{ icon: 'folder', title: '云盘', color: '#722ED1' },
	{ icon: 'chat', title: '会议', color: '#13C2C2' }
])

const list1 = ref<ListItem[]>([
	{ icon: 'contact', title: '个人资料', color: '#1890FF' },
	{ icon: 'bell', title: '通知设置', color: '#52C41A' },
	{ icon: 'lock', title: '账号安全', color: '#FAAD14' }
])

const list2 = ref<ListItem[]>([
	{ icon: 'help', title: '帮助与反馈', color: '#722ED1' },
	{ icon: 'info', title: '关于系统', color: '#13C2C2' }
])

onMounted(() => {
	username.value = uni.getStorageSync('loggedUsername') || '用户'
})

const handleClick = (item: ListItem) => {
	// 考勤打卡跳转到打卡页面
	if (item.title === '考勤') {
		uni.navigateTo({ url: '/pages/clockin/clockin' })
		return
	}
	uni.showToast({ title: item.title, icon: 'none' })
}

const handleLogout = () => {
	uni.showModal({
		title: '提示',
		content: '确定要退出登录吗？',
		success: (res) => {
			if (res.confirm) {
				uni.removeStorageSync('isLoggedIn')
				uni.reLaunch({ url: '/pages/login/login' })
			}
		}
	})
}
</script>

<style lang="scss" scoped>
	.page {
		width: 100%;
		background: #F5F7FA;
		padding-bottom: 40rpx;
	}

	/* 顶部 */
	.header {
		position: relative;
		height: 160rpx;
	}

	.header-bg {
		position: absolute;
		left: 0;
		right: 0;
		top: 0;
		bottom: 0;
		background: linear-gradient(135deg, #1890FF 0%, #36A3F5 100%);
	}

	/* 员工与公司信息 */
	.user-section {
		position: relative;
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 20rpx 32rpx;
	}

	.user-left {
		display: flex;
		align-items: center;
	}

	.avatar {
		width: 110rpx;
		height: 110rpx;
		border-radius: 50%;
		border: 2rpx solid rgba(255,255,255,0.5);
	}

	.user-info {
		margin-left: 16rpx;
	}

	.name {
		display: block;
		font-size: 40rpx;
		font-weight: 600;
		color: #fff;
	}

	.tags {
		display: flex;
		margin-top: 6rpx;
	}

	.tag {
		font-size: 22rpx;
		color: #1890FF;
		background: #fff;
		padding: 4rpx 14rpx;
		border-radius: 16rpx;
		margin-right: 12rpx;
	}

	/* 公司信息 */
	.company-info {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: flex-end;
	}

	.company-name {
		display: block;
		font-size: 28rpx;
		color: rgba(255,255,255,0.85);
	}

	.company-slogan {
		display: block;
		font-size: 22rpx;
		color: rgba(255,255,255,0.6);
		margin-top: 6rpx;
	}

	/* 统计卡片 */
	.stats-card {
		display: flex;
		margin-top: 24rpx;
		background: #fff;
		padding: 28rpx 0;
	}

	.stat-item {
		flex: 1;
		text-align: center;
		border-right: 1rpx solid #EBEEF5;
	}

	.stat-item:last-child {
		border-right: none;
	}

	.stat-num {
		display: block;
		font-size: 40rpx;
		font-weight: 600;
		color: #1890FF;
	}

	.stat-label {
		display: block;
		font-size: 22rpx;
		color: #909399;
		margin-top: 4rpx;
	}

	/* 区块 */
	.section {
		margin-top: 16rpx;
	}

	.section-title {
		font-size: 28rpx;
		font-weight: 600;
		color: #303133;
		padding: 20rpx 32rpx;
		background: #fff;
	}

	/* 服务网格 */
	.service-list {
		display: flex;
		flex-wrap: wrap;
		background: #fff;
		padding: 12rpx 0 20rpx;
	}

	.service-item {
		width: 25%;
		display: flex;
		flex-direction: column;
		align-items: center;
		padding: 16rpx 0;
	}

	.service-icon {
		width: 60rpx;
		height: 60rpx;
		border-radius: 12rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 8rpx;
	}

	.service-name {
		font-size: 22rpx;
		color: #606266;
	}

	/* 列表 */
	.list {
		background: #fff;
	}

	.list-item {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 24rpx 32rpx;
		border-bottom: 1rpx solid #F2F4F7;
	}

	.list-item:last-child {
		border-bottom: none;
	}

	.list-left {
		display: flex;
		align-items: center;
	}

	.list-icon {
		width: 44rpx;
		height: 44rpx;
		border-radius: 10rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-right: 18rpx;
	}

	.list-text {
		font-size: 28rpx;
		color: #303133;
	}

	/* 退出 */
	.logout {
		margin-top: 24rpx;
		background: #fff;
		padding: 24rpx;
		text-align: center;
	}

	.logout text {
		font-size: 28rpx;
		color: #F56C6C;
	}

	/* 版本 */
	.version {
		text-align: center;
		font-size: 22rpx;
		color: #C0C4CC;
		margin-top: 30rpx;
	}
</style>
