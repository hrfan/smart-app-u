<template>
	<view class="page">
		<view class="message-header">
			<text class="page-title">消息</text>
			<view class="header-actions">
				<uni-icons type="redo" size="20" color="#666"></uni-icons>
				<uni-icons type="chatbubble" size="20" color="#666" style="margin-left: 20rpx;"></uni-icons>
			</view>
		</view>

		<!-- 消息分类 -->
		<view class="msg-categories">
			<view class="category-item" v-for="(item, index) in msgCategories" :key="index">
				<view class="category-icon" :style="{background: item.color}">
					<uni-icons :type="item.icon" size="20" color="#fff"></uni-icons>
					<view class="badge" v-if="item.count > 0">{{ item.count }}</view>
				</view>
				<text class="category-title">{{ item.title }}</text>
			</view>
		</view>

		<!-- 消息列表 -->
		<view class="message-list">
			<view class="message-item" v-for="(item, index) in messages" :key="index">
				<image class="msg-avatar" :src="item.avatar" mode="aspectFill"></image>
				<view class="msg-content">
					<view class="msg-header">
						<text class="msg-name">{{ item.name }}</text>
						<text class="msg-time">{{ item.time }}</text>
					</view>
					<text class="msg-text">{{ item.content }}</text>
				</view>
			</view>
		</view>
	</view>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface MsgCategory {
	icon: string
	title: string
	color: string
	count: number
}

interface Message {
	name: string
	time: string
	content: string
	avatar: string
}

const msgCategories = ref<MsgCategory[]>([
	{ icon: 'chat', title: '系统通知', color: '#1890ff', count: 3 },
	{ icon: 'staff', title: '@我的', color: '#52c41a', count: 5 },
	{ icon: 'chatbubble', title: '私聊', color: '#faad14', count: 0 },
	{ icon: 'groups', title: '群聊', color: '#eb2f96', count: 2 }
])

const messages = ref<Message[]>([
	{ name: '系统管理员', time: '10:30', content: '请于今天下午3点参加部门会议', avatar: '/static/logo.png' },
	{ name: '张三', time: '09:45', content: '文件已经审批通过了', avatar: '/static/logo.png' },
	{ name: '李四', time: '昨天', content: '周末一起吃饭吗？', avatar: '/static/logo.png' },
	{ name: '王五', time: '昨天', content: '项目进度报告已提交', avatar: '/static/logo.png' }
])
</script>

<style lang="scss" scoped>
	.page {
		width: 100%;
		height: 100%;
		background-color: #f5f5f5;
	}

	.message-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 30rpx;
		background: #fff;
	}

	.page-title {
		font-size: 40rpx;
		font-weight: bold;
		color: #333;
	}

	.header-actions {
		display: flex;
	}

	.msg-categories {
		display: flex;
		padding: 30rpx;
		background: #fff;
		margin-bottom: 20rpx;
	}

	.category-item {
		flex: 1;
		display: flex;
		flex-direction: column;
		align-items: center;
	}

	.category-icon {
		width: 80rpx;
		height: 80rpx;
		border-radius: 20rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 12rpx;
		position: relative;
	}

	.badge {
		position: absolute;
		top: -8rpx;
		right: -8rpx;
		background: #ff4d4f;
		color: #fff;
		font-size: 20rpx;
		padding: 4rpx 10rpx;
		border-radius: 20rpx;
	}

	.category-title {
		font-size: 24rpx;
		color: #666;
	}

	.message-list {
		background: #fff;
		margin: 0 30rpx;
		border-radius: 16rpx;
	}

	.message-item {
		display: flex;
		padding: 24rpx;
		border-bottom: 1rpx solid #f5f5f5;
	}

	.message-item:last-child {
		border-bottom: none;
	}

	.msg-avatar {
		width: 80rpx;
		height: 80rpx;
		border-radius: 12rpx;
		margin-right: 20rpx;
	}

	.msg-content {
		flex: 1;
	}

	.msg-header {
		display: flex;
		justify-content: space-between;
		margin-bottom: 8rpx;
	}

	.msg-name {
		font-size: 28rpx;
		font-weight: bold;
		color: #333;
	}

	.msg-time {
		font-size: 24rpx;
		color: #999;
	}

	.msg-text {
		font-size: 26rpx;
		color: #666;
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}
</style>
