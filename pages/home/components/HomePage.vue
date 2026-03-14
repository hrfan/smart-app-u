<template>
	<view class="page">
		<!-- 顶部搜索栏 -->
		<view class="home-header">
			<view class="search-box">
				<uni-icons type="search" size="18" color="#999"></uni-icons>
				<text class="search-text">搜索</text>
			</view>
		</view>

		<!-- 轮播图 -->
		<view class="banner">
			<swiper class="banner-swiper" :indicator-dots="true" :autoplay="true" :interval="3000" :circular="true">
				<swiper-item v-for="(item, index) in banners" :key="index">
					<view class="banner-item" :style="{background: item.color}">
						<text class="banner-text">{{ item.text }}</text>
					</view>
				</swiper-item>
			</swiper>
		</view>

		<!-- 功能菜单 -->
		<view class="menu-grid">
			<view class="menu-item" v-for="(item, index) in homeMenus" :key="index">
				<view class="menu-icon" :style="{background: item.color}">
					<uni-icons :type="item.icon" size="24" color="#fff"></uni-icons>
				</view>
				<text class="menu-title">{{ item.title }}</text>
			</view>
		</view>

		<!-- 快捷操作 -->
		<view class="section">
			<view class="section-header">
				<text class="section-title">快捷操作</text>
			</view>
			<view class="quick-actions">
				<view class="action-item" v-for="(item, index) in quickActions" :key="index">
					<view class="action-icon" :style="{background: item.color}">
						<uni-icons :type="item.icon" size="20" color="#fff"></uni-icons>
					</view>
					<text class="action-text">{{ item.title }}</text>
				</view>
			</view>
		</view>

		<!-- 任务列表 -->
		<view class="section">
			<view class="section-header">
				<text class="section-title">待办任务</text>
				<text class="section-more">更多 ></text>
			</view>
			<view class="task-list">
				<view class="task-item" v-for="(item, index) in tasks" :key="index">
					<view class="task-left">
						<view class="task-tag" :class="'tag-' + item.priority">{{ item.tag }}</view>
						<text class="task-title">{{ item.title }}</text>
					</view>
					<text class="task-time">{{ item.time }}</text>
				</view>
			</view>
		</view>
	</view>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface BannerItem {
	color: string
	text: string
}

interface MenuItem {
	icon: string
	title: string
	color: string
}

interface TaskItem {
	tag: string
	priority: string
	title: string
	time: string
}

const banners = ref<BannerItem[]>([
	{ color: '#1890ff', text: '欢迎使用企业管理系统' },
	{ color: '#52c41a', text: '高效办公 从这里开始' },
	{ color: '#faad14', text: '随时随地 轻松管理' }
])

const homeMenus = ref<MenuItem[]>([
	{ icon: 'folder', title: '文档', color: '#1890ff' },
	{ icon: 'calendar', title: '日程', color: '#52c41a' },
	{ icon: 'contact', title: '通讯录', color: '#faad14' },
	{ icon: 'paperplane', title: '任务', color: '#eb2f96' }
])

const quickActions = ref<MenuItem[]>([
	{ icon: 'plus', title: '发起审批', color: '#1890ff' },
	{ icon: 'flag', title: '发起任务', color: '#52c41a' },
	{ icon: 'chat', title: '发起会议', color: '#faad14' },
	{ icon: 'upload', title: '上传文件', color: '#722ed1' }
])

const tasks = ref<TaskItem[]>([
	{ tag: '紧急', priority: 'high', title: '完成季度工作报告', time: '今天 14:00' },
	{ tag: '重要', priority: 'medium', title: '部门例会PPT准备', time: '明天 10:00' },
	{ tag: '普通', priority: 'low', title: '更新客户资料', time: '本周五' }
])
</script>

<style lang="scss" scoped>
	.page {
		width: 100%;
		height: 100%;
		background-color: #f5f5f5;
	}

	.home-header {
		padding: 20rpx 30rpx;
		background: #fff;
	}

	.search-box {
		display: flex;
		align-items: center;
		background: #f5f5f5;
		border-radius: 30rpx;
		padding: 15rpx 24rpx;
	}

	.search-text {
		margin-left: 16rpx;
		color: #999;
		font-size: 28rpx;
	}

	.banner {
		padding: 20rpx 30rpx;
	}

	.banner-swiper {
		height: 200rpx;
		border-radius: 16rpx;
		overflow: hidden;
	}

	.banner-item {
		width: 100%;
		height: 200rpx;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.banner-text {
		color: #fff;
		font-size: 32rpx;
		font-weight: bold;
	}

	.menu-grid {
		display: flex;
		padding: 20rpx 30rpx;
		background: #fff;
		border-radius: 16rpx;
		margin: 0 30rpx 20rpx;
	}

	.menu-item {
		flex: 1;
		display: flex;
		flex-direction: column;
		align-items: center;
	}

	.menu-icon {
		width: 80rpx;
		height: 80rpx;
		border-radius: 20rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 12rpx;
	}

	.menu-title {
		font-size: 24rpx;
		color: #333;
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

	.quick-actions {
		display: flex;
	}

	.action-item {
		flex: 1;
		display: flex;
		flex-direction: column;
		align-items: center;
	}

	.action-icon {
		width: 64rpx;
		height: 64rpx;
		border-radius: 16rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 8rpx;
	}

	.action-text {
		font-size: 22rpx;
		color: #666;
	}

	.task-list {
		background: #fff;
	}

	.task-item {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 20rpx 0;
		border-bottom: 1rpx solid #f5f5f5;
	}

	.task-item:last-child {
		border-bottom: none;
	}

	.task-left {
		display: flex;
		align-items: center;
	}

	.task-tag {
		font-size: 20rpx;
		padding: 4rpx 12rpx;
		border-radius: 4rpx;
		margin-right: 12rpx;
	}

	.tag-high { background: #fff2f0; color: #ff4d4f; }
	.tag-medium { background: #fffbe6; color: #faad14; }
	.tag-low { background: #f0f5ff; color: #1890ff; }

	.task-title {
		font-size: 28rpx;
		color: #333;
	}

	.task-time {
		font-size: 24rpx;
		color: #999;
	}
</style>
