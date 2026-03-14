<template>
	<view class="page">
		<view class="work-header">
			<text class="page-title">工作台</text>
			<text class="work-date">{{ currentDate }}</text>
		</view>

		<!-- 考勤打卡 -->
		<view class="attendance-card">
			<view class="attendance-info">
				<text class="attendance-title">考勤打卡</text>
				<text class="attendance-status">已打卡</text>
			</view>
			<view class="attendance-time">
				<text class="time-label">上班时间</text>
				<text class="time-value">09:00</text>
			</view>
			<view class="attendance-btn">
				<text class="btn-text">打卡</text>
			</view>
		</view>

		<!-- 工作统计 -->
		<view class="work-stats">
			<view class="stat-item" v-for="(item, index) in workStats" :key="index">
				<text class="stat-value">{{ item.value }}</text>
				<text class="stat-label">{{ item.label }}</text>
			</view>
		</view>

		<!-- 常用应用 -->
		<view class="section">
			<view class="section-header">
				<text class="section-title">常用应用</text>
			</view>
			<view class="app-grid">
				<view class="app-item" v-for="(item, index) in workApps" :key="index">
					<view class="app-icon" :style="{background: item.color}">
						<uni-icons :type="item.icon" size="22" color="#fff"></uni-icons>
					</view>
					<text class="app-title">{{ item.title }}</text>
				</view>
			</view>
		</view>

		<!-- 审批流程 -->
		<view class="section">
			<view class="section-header">
				<text class="section-title">审批流程</text>
				<text class="section-more">全部 ></text>
			</view>
			<view class="approve-list">
				<view class="approve-item" v-for="(item, index) in approvals" :key="index">
					<view class="approve-icon" :style="{background: item.color}">
						<uni-icons :type="item.icon" size="18" color="#fff"></uni-icons>
					</view>
					<view class="approve-content">
						<text class="approve-title">{{ item.title }}</text>
						<text class="approve-desc">{{ item.desc }}</text>
					</view>
					<view class="approve-badge" v-if="item.count > 0">{{ item.count }}</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const currentDate = ref('')

interface WorkStat {
	value: string
	label: string
}

interface WorkApp {
	icon: string
	title: string
	color: string
}

interface Approval {
	icon: string
	title: string
	desc: string
	color: string
	count: number
}

const workStats = ref<WorkStat[]>([
	{ value: '12', label: '待审批' },
	{ value: '5', label: '待处理' },
	{ value: '8', label: '已完成' },
	{ value: '3', label: '进行中' }
])

const workApps = ref<WorkApp[]>([
	{ icon: 'calendar', title: '日历', color: '#1890ff' },
	{ icon: 'paper', title: '审批', color: '#52c41a' },
	{ icon: 'folder', title: '云盘', color: '#faad14' },
	{ icon: 'chat', title: '会议', color: '#eb2f96' },
	{ icon: 'flag', title: '任务', color: '#722ed1' },
	{ icon: 'contact', title: '考勤', color: '#13c2c2' }
])

const approvals = ref<Approval[]>([
	{ icon: 'flag', title: '请假审批', desc: '2条待审批', color: '#1890ff', count: 2 },
	{ icon: 'wallet', title: '报销审批', desc: '1条待审批', color: '#52c41a', count: 1 },
	{ icon: 'shop', title: '采购审批', desc: '暂无', color: '#faad14', count: 0 },
	{ icon: 'paper', title: '其他审批', desc: '暂无', color: '#722ed1', count: 0 }
])

onMounted(() => {
	getCurrentDate()
})

const getCurrentDate = () => {
	const date = new Date()
	const weekDays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六']
	currentDate.value = `${date.getMonth() + 1}月${date.getDate()}日 ${weekDays[date.getDay()]}`
}
</script>

<style lang="scss" scoped>
	.page {
		width: 100%;
		height: 100%;
		background-color: #f5f5f5;
	}

	.work-header {
		padding: 30rpx;
		background: linear-gradient(135deg, #1890ff 0%, #36a3f5 100%);
	}

	.page-title {
		font-size: 40rpx;
		font-weight: bold;
		color: #fff;
	}

	.work-date {
		display: block;
		font-size: 26rpx;
		color: rgba(255,255,255,0.8);
		margin-top: 8rpx;
	}

	.attendance-card {
		margin: -60rpx 30rpx 20rpx;
		background: #fff;
		border-radius: 16rpx;
		padding: 30rpx;
		box-shadow: 0 4rpx 20rpx rgba(0,0,0,0.08);
		display: flex;
		align-items: center;
		justify-content: space-between;
	}

	.attendance-title {
		font-size: 30rpx;
		font-weight: bold;
		color: #333;
	}

	.attendance-status {
		font-size: 24rpx;
		color: #52c41a;
		margin-top: 8rpx;
	}

	.attendance-time {
		text-align: center;
	}

	.time-label {
		font-size: 24rpx;
		color: #999;
		display: block;
	}

	.time-value {
		font-size: 32rpx;
		font-weight: bold;
		color: #333;
	}

	.attendance-btn {
		background: #1890ff;
		padding: 16rpx 32rpx;
		border-radius: 30rpx;
	}

	.btn-text {
		color: #fff;
		font-size: 26rpx;
	}

	.work-stats {
		display: flex;
		background: #fff;
		margin: 0 30rpx 20rpx;
		border-radius: 16rpx;
		padding: 30rpx 0;
	}

	.stat-item {
		flex: 1;
		text-align: center;
		border-right: 1rpx solid #f5f5f5;
	}

	.stat-item:last-child {
		border-right: none;
	}

	.stat-value {
		font-size: 40rpx;
		font-weight: bold;
		color: #1890ff;
		display: block;
	}

	.stat-label {
		font-size: 24rpx;
		color: #999;
		margin-top: 8rpx;
	}

	.section {
		background: #fff;
		margin: 0 30rpx 20rpx;
		border-radius: 16rpx;
		padding: 24rpx;
	}

	.section-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 20rpx;
	}

	.section-title {
		font-size: 30rpx;
		font-weight: bold;
		color: #333;
	}

	.section-more {
		font-size: 24rpx;
		color: #999;
	}

	.app-grid {
		display: flex;
		flex-wrap: wrap;
	}

	.app-item {
		width: 25%;
		display: flex;
		flex-direction: column;
		align-items: center;
		margin-bottom: 20rpx;
	}

	.app-icon {
		width: 72rpx;
		height: 72rpx;
		border-radius: 16rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 8rpx;
	}

	.app-title {
		font-size: 24rpx;
		color: #666;
	}

	.approve-list {
		background: #fff;
		border-radius: 16rpx;
		overflow: hidden;
	}

	.approve-item {
		display: flex;
		align-items: center;
		padding: 24rpx;
		border-bottom: 1rpx solid #f5f5f5;
	}

	.approve-item:last-child {
		border-bottom: none;
	}

	.approve-icon {
		width: 64rpx;
		height: 64rpx;
		border-radius: 12rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-right: 20rpx;
	}

	.approve-content {
		flex: 1;
	}

	.approve-title {
		font-size: 28rpx;
		color: #333;
		display: block;
	}

	.approve-desc {
		font-size: 24rpx;
		color: #999;
		margin-top: 4rpx;
	}

	.approve-badge {
		background: #ff4d4f;
		color: #fff;
		font-size: 20rpx;
		padding: 4rpx 12rpx;
		border-radius: 20rpx;
	}
</style>
